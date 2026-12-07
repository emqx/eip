# Flat Per-Connection Limiter State

## Changelog

* 2026-12-06: @zmstone Initial draft
* 2026-12-07: @zmstone Clarify channel and session quotas and revise the limiter interfaces

## Abstract

Each MQTT connection keeps two quotas. The channel quota covers incoming
publishes (`messages`, `bytes`) and subscriptions (`subscribes`). The session
quota covers outgoing deliveries (`delivery_messages`, `delivery_bytes`).
Today the connection process keeps the state of these limits in a tree of maps
and lists on its own heap: a container, composite clients, limiter ids and
per-client bucket maps. With limits on, this tree is 94 to 247 words per
connection.

This EIP replaces the tree with fixed limiter names and a fixed check order.
Each quota keeps a small term on the connection heap and allocates its own
off-heap `atomics` array on first use of a finite per-client limit. A
connection can therefore have zero, one or two such arrays.

A prototype on `dev-63` saves 150 to 1170 bytes per connection with limits
configured, and makes the publish, subscribe and delivery checks faster. It
adds no `persistent_term` key and no `persistent_term` write. It does not
change any configuration or any limit behavior.

## Motivation

### Current state

A connection has two limiter fields: `#channel.quota` for `messages`, `bytes`
and `subscribes`, and `#session.quota` for `delivery_messages` and
`delivery_bytes`. Each field holds an `emqx_limiter_client_container`: a map
from the limiter name to a limiter client.

A limiter client is one of:

* an `emqx_limiter_shared` client: the limiter id `{Group, Name}`. The bucket
  is in a shared `atomics` array, found through `persistent_term`.
* an `emqx_limiter_exclusive` client: the limiter id and a bucket map with
  `tokens`, `burst_tokens`, `last_time` and `last_burst_time`.
* an `emqx_limiter_composite` client: a list of the above, checked in order.
* `{lazy, Specs}`: the ids to connect to when a finite limit appears.

Each client is wrapped in a `#{module => ..., state => ...}` map. A
multi-tenant client also has `not_found_mode => close` in each wrapper.

The groups that can apply to a connection are:

| Group | Kind | Names |
|---|---|---|
| `{zone, Zone}` | shared | `messages`, `bytes` |
| `{channel, ListenerId}` | exclusive (per client) | all five names |
| `{mt_tenant, Ns}` | shared | `messages`, `bytes` |
| `{mt_client, Ns}` | exclusive (per client) | all five names |

The multi-tenant client group replaces the listener group for a name. So a
connection has at most **one** per-client bucket per name: 3 in the channel
and 2 in the session.

For example, with a zone limit and listener limits on `messages`, `bytes` and
`subscribes`, `#channel.quota` on `dev-63` is:

```erlang
#{messages =>
      #{module => emqx_limiter_composite,
        state =>
            [#{module => emqx_limiter_shared,
               state => {{zone,default},messages}},
             #{module => emqx_limiter_exclusive,
               state =>
                   #{tokens => 999998,burst_tokens => 0,
                     last_burst_time => -576460748849,
                     limiter_id => {{channel,'tcp:default'},messages},
                     last_time => -576460748849}}]},
  bytes => ...,      %% the same shape
  subscribes =>
      #{module => emqx_limiter_exclusive,
        state => #{tokens => 999999, ...,
                   limiter_id => {{channel,'tcp:default'},subscribes}}}}
```

### What it costs

Most of these words describe the structure, not the bucket state. The ids,
the wrapper maps and the composite lists are the same for every connection
on the same listener. Only the 4 integers of each per-client bucket belong to
the connection.

Some of the state also does no work. With one finite zone limit on
`messages`, the composite also holds an exclusive client for the
**unlimited** listener `messages` limit: 28 words for a bucket that never
limits.

The bucket integers never hold a float. An exclusive bucket refills only after
a full interval, so a refill always sets the integer capacity.

The table below shows where the words go on `dev-63`. The counts are
`erts_debug:flat_size/1`, measured on a hibernated connection (see
[Measurements](#measurements) for the cases).

| Case, field (dev-63 @ c019e2d389) | Container map (words) | Lazy specs (words) | Ids (words) | Client wrapper maps (words) | Composite lists (words) | Exclusive bucket maps (words) | Total (words) |
|---|---|---|---|---|---|---|---|
| c2 `#channel.quota` | 10 | 12 | 30 | 24 | 4 | 14 | 94 |
| c3 `#channel.quota` | 10 | 0 | 30 | 56 | 8 | 42 | 146 |
| c4 `#channel.quota` | 10 | 14 | 57 | 72 | 12 | 28 | 193 |
| c4 `#session.quota` | 8 | 28 | 18 | 0 | 0 | 0 | 54 |
| c5 `#session.quota` | 8 | 0 | 12 | 16 | 0 | 28 | 64 |

`flat_size` counts literal map keys and repeated binaries more than once, so
these counts are higher than the real heap use. The hibernated heap size in
[Measurements](#measurements) is the real figure.

## Design

### Limiter interfaces

The `emqx_limiter` behaviour keeps the group callbacks `create_group/2`,
`update_group/2` and `delete_group/1`. They manage state for the whole group,
including shared buckets where needed. Remove the `connect` callback and the
generic client API. Each implementation takes the arguments its buckets need.

* A shared bucket already exists when its group has been created. Call
  `emqx_limiter_shared:consume(LimiterId, Amount)` or
  `emqx_limiter_shared:put_back(LimiterId, Amount)` directly. The id
  identifies the bucket for every caller. There is no per-client setup.
* An exclusive bucket belongs to one connection. `emqx_limiter_conn` owns the
  array and selects the offset for each name. The proposed
  `emqx_limiter_exclusive_atomic` module initializes the bucket at that offset
  and implements refill, burst, consume and put-back. For example, after
  `initialize(LimiterId, Ref, Offset)`, the connection can call
  `consume(LimiterId, Ref, Offset, Amount)` on that module. Later consumes
  reuse the same slots.

### Fixed names and a fixed check order

A new module, `emqx_limiter_conn`, owns the limits of one connection. For each
name in a consume, it checks, in this order:

1. the shared zone limiter `{zone, Zone}` (`messages` and `bytes` only);
2. for a multi-tenant client with a tenant limiter, the shared tenant limiter
   `{mt_tenant, Ns}` (`messages` and `bytes` only);
3. the per-client limiter: `{mt_client, Ns}` for a multi-tenant client with a
   client limiter, otherwise `{channel, ListenerId}`.

This is the same order that the composite uses today. The zone, the listener
and the namespace come from the client info that the channel already holds.
So the connection stores no limiter id.

The options come from `emqx_limiter_registry` and the shared buckets from
`emqx_limiter_bucket_registry`. Both are existing `persistent_term` keys. The
number of `persistent_term` reads per consume does not change.

A consume takes all of its needs or none. When one need is refused, the tokens
already taken for the others are put back. A small bit mask per need records
which buckets gave tokens, so no list of clients is needed.

### The connection term

`#channel.quota` and `#session.quota` hold one of these terms:

| Term | Heap (words) | Meaning |
|---|---|---|
| `undefined`, `{lazy, ListenerId}` | 0, 3 | No finite limit yet. Unchanged from today. |
| `active` | 0 | A finite limit applies. No per-client bucket has been used. |
| an `atomics` reference | 3 | The per-client buckets of this quota. |
| `{mt, Flags, Ref \| undefined}` | 4 + 3 | A multi-tenant client. |

For a multi-tenant client, `Flags` records whether the namespace had a tenant
limiter and a client limiter when the client connected. The
`channel.limiter_adjustment` and `session.limiter_adjustment` hooks decide it,
as they decide the limiter specs today. A limiter recorded in `Flags` that is
gone later denies the consume, because the namespace is being deleted. Any
other missing limiter allows the consume and logs the error. This keeps the
current `not_found_mode` behavior.

### Per-client buckets in `atomics`

The connection process owns both quota arrays. It allocates the channel array
on the first consume from a finite per-client publish or subscribe limit.
It allocates the session array on the first consume from a finite per-client
delivery limit. A connection with only shared limits allocates neither.

| Quota | Names, in slot order | Slots per array | Memory per array (bytes, `atomics:info/1`) |
|---|---|---|---|
| channel | `messages` (1–4), `bytes` (5–8), `subscribes` (9–12) | 12 | 136 |
| session | `delivery_messages` (1–4), `delivery_bytes` (5–8) | 8 | 104 |

Each name has 4 signed slots:

| Offset | Field | Unit | Initial value |
|---|---|---|---|
| +1 | `tokens` | tokens | 0 |
| +2 | `burst_tokens` | tokens | 0 |
| +3 | `last_time` | monotonic ms | now − 2^50, so the first consume refills |
| +4 | `last_burst_time` | monotonic ms | now − 2^50 |

The bucket algorithm is the one in `emqx_limiter_exclusive`, unchanged: a
refill sets `tokens` to the capacity when a whole interval has passed, burst
tokens are granted once per burst interval, and a consume takes burst tokens
first.

Only the owner process writes the array, so no compare-and-swap is needed.
When the limit has no burst, a consume is one `atomics:sub_get/3` while tokens
last. If the result is negative, the tokens are added back and the full path
runs.

The shared buckets of zone, listener and tenant groups do not change. They
stay in one `atomics` array per group, with 4 slots per name (`mini_tokens`,
`last_time`, `last_burst_time`, `burst_tokens`) and a microsecond clock.

The same connection as in the example above now holds:

```erlang
#channel.quota = #Ref<0.874454970.2410545153.173211>
%% off heap, 12 slots:
%% [999998, 0, LastTime, FarPast,      %% messages
%%  1073741696, 0, LastTime, FarPast,  %% bytes
%%  999999, 0, LastTime, FarPast]      %% subscribes
```

### What does not change

* Configuration, limit semantics, refill, burst and put-back.
* The `persistent_term` keys and the number of `persistent_term` writes per
  configuration update. No new key is added.
* Session takeover. The session quota is not exported today: the new session
  sets `quota = false` on import and rebuilds it. The legacy takeover formats
  also send `quota = false`. So an `atomics` reference never crosses nodes.

### Code changes

* `emqx_channel` and `emqx_session_mem` call `emqx_limiter_conn` and pass the
  client info.
* `emqx_mt_limiter` returns `emqx_limiter_conn:new_mt/2` from the hooks,
  instead of a container with lazy specs.
* `emqx_limiter:create_channel_client_container/2` and
  `create_session_client_container/1` are removed.
* The retainer, the Prometheus API and Kinesis health checks consume directly
  from their shared limiter ids. Listener acceptors check the shared zone
  bucket first and the shared listener bucket second. If the second refuses,
  they return the tokens taken from the first.
* Once callers and type specs are migrated, remove
  `emqx_limiter_client_container`, `emqx_limiter_composite` and
  `emqx_limiter_client`, including its consume and put-back behaviour.
* Compare the map-based `emqx_limiter_exclusive` with
  `emqx_limiter_exclusive_atomic` under the same workload. Retire the map
  implementation if the atomic implementation performs better and no caller
  still needs it. The measurements below compare complete connection paths.

## Measurements

### Setup

* Host: AMD Ryzen 9 9950X, 16 cores, 32 logical CPUs. The broker is pinned to
  4 logical CPUs. OTP 28 (ERTS 16.3). A fresh boot for each run.
* One MQTT v5 client inside the broker node subscribes to its own topic at
  QoS 1, then publishes two QoS 1 messages 1.1 s apart. Each message is
  delivered back. The probe then waits until the connection process
  hibernates.
* The limits are finite but never refuse: `1000000/s` for messages and
  subscribes, `1GB/s` for bytes.

| Case | Configuration |
|---|---|
| c1 | default |
| c2 | zone `messages_rate` |
| c3 | zone `messages_rate`, `bytes_rate`; listener `messages_rate`, `bytes_rate`, `subscribes_rate` |
| c4 | a managed namespace with tenant and client limits on `messages` (1000000/1s, burst 40/1m) and `bytes` (1GB/1s, burst 200MB/1m) |
| c5 | listener `delivery_messages_rate`, `delivery_bytes_rate` |
| c6 | c3 + c5 |

### Memory per connection

Two boots per build and case. The word counts are deterministic.

| Case | Build | `#channel.quota` (words) | `#session.quota` (words) | Off-heap atomics (bytes/conn) | Hibernated heap, boot 1 / boot 2 (words) | Process memory, boot 1 / boot 2 (bytes/conn) |
|---|---|---|---|---|---|---|
| c1 | dev-63 @ c019e2d389 | 0 | 3 | 0 | 378 / 380 | 4136 / 4152 |
| c1 | prototype @ 1c2f56d3a1 | 0 | 3 | 0 | 367 / 369 | 4048 / 4064 |
| c2 | dev-63 @ c019e2d389 | 94 | 3 | 0 | 440 / 444 | 4632 / 4664 |
| c2 | prototype @ 1c2f56d3a1 | 0 | 3 | 0 | 382 / 365 | 4168 / 4032 |
| c3 | dev-63 @ c019e2d389 | 146 | 3 | 0 | 487 / 474 | 5008 / 4904 |
| c3 | prototype @ 1c2f56d3a1 | 3 | 3 | 136 | 370 / 372 | 4072 / 4088 |
| c4 | dev-63 @ c019e2d389 | 193 | 54 | 0 | 548 / 556 | 5568 / 5632 |
| c4 | prototype @ 1c2f56d3a1 | 7 | 4 | 136 | 383 / 394 | 4248 / 4336 |
| c5 | dev-63 @ c019e2d389 | 0 | 64 | 0 | 414 / 408 | 4424 / 4376 |
| c5 | prototype @ 1c2f56d3a1 | 0 | 3 | 104 | 380 / 378 | 4152 / 4136 |
| c6 | dev-63 @ c019e2d389 | 146 | 64 | 0 | 515 / 532 | 5232 / 5368 |
| c6 | prototype @ 1c2f56d3a1 | 3 | 3 | 240 | 376 / 379 | 4120 / 4144 |

Process memory does not include the off-heap `atomics` array. After adding
it, the saving per connection (mean of the two boots, higher is better) is:

| Case | Saving vs dev-63 @ c019e2d389 (bytes/conn) |
|---|---|
| c1 | within one heap step (88) |
| c2 | 550 |
| c3 | 740 |
| c4 | 1170 |
| c5 | 150 |
| c6 | 930 |

With c6 limits on 1 million connections, this is about 0.9 GB (an estimate
from the per-connection figure).

### CPU per consume

A compiled benchmark module, loaded into the broker, calls the consume path
directly. 200,000 calls per round, 20 rounds per cell across 2 boots. All
limits of c6 and c4 are configured; every call succeeds. Lower is better.

| Call (limits checked) | dev-63 @ c019e2d389, median (min–max) (ns/call) | prototype @ 1c2f56d3a1, median (min–max) (ns/call) | dev-63 @ c019e2d389 garbage (words/call) | prototype @ 1c2f56d3a1 garbage (words/call) |
|---|---|---|---|---|
| publish: zone shared + listener per-client, `messages` + `bytes` | 509 (494–534) | 417 (403–432) | 139 | 95 |
| subscribe: listener per-client, `subscribes` | 99 (77–112) | 78 (75–99) | 39 | 30 |
| deliver: listener per-client, `delivery_messages` + `delivery_bytes` | 221 (186–256) | 146 (136–180) | 73 | 57 |
| multi-tenant publish: zone + tenant shared + namespace per-client, with burst | 871 (809–931) | 901 (871–967) | 178 | 130 |

The multi-tenant case has a burst limit, so it does not take the one-call path.
Its time is within the spread of the baseline. A later change can read the
burst slot first and use the one-call path when it is 0.

## Configuration Changes

None.

## Backwards Compatibility

* Plugins that call the generic `emqx_limiter:connect` or
  `emqx_limiter_client` APIs must migrate to the corresponding bucket
  implementation. A custom limiter can keep its group callbacks and expose
  its own client interface.
* The accumulator of the `channel.limiter_adjustment` and
  `session.limiter_adjustment` hooks changes from a limiter container to an
  `emqx_limiter_conn` term. In this repository only `emqx_mt` implements these
  hooks. An external plugin that implements them must change.
* A hook can no longer make a connection use the limits of another listener.
  The per-client group is always the connection's own listener or namespace.
  No code in this repository does this.
* Hot code loading over live connections is not supported. A connection that
  holds the old container crashes on its next consume from a finite
  per-client limit after the code change. The change must ship in a release.
* A rolling upgrade of a cluster works. No limiter state is sent between nodes.
* The existing behavior when a namespace limiter is disabled does not change:
  connected clients of that namespace are denied until they reconnect, because
  the limiter they connected with is gone. This EIP keeps that behavior. A
  separate fix should deny only when the namespace is being deleted.

## Document Changes

None. Users see no change in configuration or behavior.

## Testing Suggestions

* Run the exclusive bucket cases against `emqx_limiter_exclusive_atomic`.
  Cover refill, burst, a long burst interval, put-back, option changes and
  independence of buckets at different offsets in the same array.
* Exercise the channel and session quotas independently. Check lazy
  allocation, array size and rollback across names and groups. Verify that a
  client uses its namespace bucket when configured and its listener bucket
  otherwise. Check that a missing namespace limiter recorded at connect time
  denies the consume and that a missing zone or listener limiter allows it.
* Exercise the migrated shared callers. In particular, refuse a listener
  accept after the zone check succeeds and verify the zone tokens are
  restored.
* Run the limiter suites, `emqx_channel_SUITE`, `emqx_session_mem_SUITE`,
  `emqx_ws_connection_SUITE`, `emqx_mt_SUITE` and `emqx_mt_api_SUITE`
  against the final implementation.
* Repeat the memory and CPU measurements above on the final code.

## Prototype

Branch `261202-limiter-flat-state-r63` in `zmstone/emqx`, based on `dev-63`:
https://github.com/emqx/emqx/compare/dev-63...zmstone:emqx:261202-limiter-flat-state-r63

The prototype keeps the exclusive bucket operations inside `emqx_limiter_conn`
and retains the generic client API for other callers. Its limiter, channel,
in-memory session, WebSocket and multi-tenant suites passed, as did
`make static_checks`. The proposed interface changes still need validation.

The measurements above were taken on `1c2f56d3a1`, before a rebase onto a
newer `dev-63`. The rebase did not change the limiter code.

## Declined Alternatives

### A precomputed `persistent_term` entry per scope

One entry per (zone, listener) pair or per namespace could hold the resolved
ids and options. It would add `persistent_term` writes on every listener and
namespace change. Replacing or erasing a `persistent_term` key triggers a
global scan of all processes. The consume path is already faster without it.

### Limiter slots in the connection statistics array

The connection already has an `atomics` array for statistics. Adding the
limiter slots there makes every connection pay for them, including the
connections with no limits, which is the default.

### The reference in the process dictionary

It saves nothing over a record field and hides the state.

### One array per listener with a slot per connection

It needs a slot allocator on connect and disconnect. Connections on different
schedulers would share cache lines.

### A tuple of integers on the heap

For the channel it is about 13 words, close to the `atomics` array in total
bytes. But each consume allocates a new tuple, while `atomics` update in place.

### A fixed-point format for fractional tokens

It is not needed. The bucket never holds a fraction.
