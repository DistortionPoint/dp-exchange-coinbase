# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Status: EXPERIMENTAL

Stated here rather than only per-release, because a reader arriving at a specific version
needs it as much as one reading the top.

This package has not run in production. While it is `0.x` the API may change without a
major version. Coverage is uneven by design: fakes and live public endpoints are well
covered, order placement and authenticated flows are not.

**Whenever an endpoint moves to `:proven`, the entry that does it states the evidence** —
what was run against the live venue, and when. "Marked proven" with no evidence is not an
acceptable changelog line.

## [Unreleased]

## [0.3.150] - 2026-12-04

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.149] - 2026-11-11

### Changed

- Requires `dp_exchange_core` 0.3.123 or later, the release that adds the required
  `start_options/0` and `call_options/1` callbacks and conformance group 55.

### Added

- **`start_options/0` and `call_options/1`: the option keys the facade accepts, declared**
  (DistortionPoint/dp-exchange-core#43). `start_options/0` is exactly the list the start-time
  check refuses against (`OptionKeys.check_start/1`), and `call_options(name)` answers
  `{:ok, keys}` for a public facade function (exactly the keys that call accepts without
  `{:unknown_option, _}`, read from the same lists the call-site checks use), `{:ok, []}` for
  one that takes none, `{:error, :not_supported}` for an endpoint `capabilities/0` declares
  unsupported, and `{:error, {:unknown_function, name}}` for anything else. `Fake` answers both
  for itself and accepts every key the facade lists. A consumer passes
  `Keyword.take(opts, keys)` instead of guessing.

## [0.3.148] - 2026-11-11

### Fixed

- **`list_instruments/1` reported delisted products as `:unknown`** (issue #7). The venue
  marks a delisted product with both `status: "delisted"` and `trading_disabled: true`, and
  the not-trading flags from issue #5 were checked first. On 2026-11-03 and 2026-11-11 (a
  public SPOT listing read each day) all eight flagged products, DAI, EOS, MKR and RNDR
  against USD and USDC, were that case. A `delisted`, `closed` or `offline` status is now
  `:delisted` whatever the flags say, and the flags still make a live product `:unknown`.

### Documentation

- `list_instruments/1` documents how each status is decided, and that a product the venue
  stops listing is absent rather than `:delisted`, so a consumer counts its own misses.

## [0.3.147] - 2026-10-31

### Added

- **`get_market_overview/1` rows carry `:approximate_quote_volume_24h`** (issue #6): the
  venue's `approximate_quote_24h_volume`, in the quote currency, passed through as sent.
  It is the base volume at the current price, not the notional the day traded, and is
  named for that. A field that is absent, unreadable or below zero is `nil`; it is never
  computed from `:volume_24h` and `:price`. The `Fake` carries the same field.

### Documentation

- **`:volume_24h` is stated to be in the base currency** (issue #6). Nothing said so, and a
  consumer reading it as dollars filtered out 35 of 36 USDC pairs under a $100,000 floor.
  The vendor spec gives no unit, so the doc records the measurement: one public
  `GET /market/products/BTC-USD` on 2026-10-31 answered `volume_24h` 5489.17574471 at price
  77442.7, with `approximate_quote_24h_volume` 425096590.44 (their product to the cent).
  Every overview field now has its unit documented.

## [0.3.146] - 2026-10-21

### Fixed

- **A `has_next` that was not a boolean read as "no more pages".** The account walk
  (`get_balances/2`, `get_accounts/2`), the order walk (`get_orders/2`) and the product
  catalogue walk (`get_symbols/1`, `get_market_overview/1`, `list_instruments/1`,
  `get_alias_map/1`) stopped on `"true"` or `1` and returned the first page as the whole
  list, the truncation these walks exist to refuse. A value that is neither a boolean nor
  `null` is now `{:error, :unexpected_response_shape}`.
- **An order row whose status contradicted its own fill figures was built into an `Order`
  that Core's `Order.new/1` now raises on.** `get_order/3`, `get_orders/2` and the edit
  read-back refuse such a row as `{:error, :unexpected_response_shape}`: `FILLED` with nothing
  or only part filled, and `PENDING`, `OPEN`, `QUEUED`, `CANCEL_QUEUED` or `EDIT_QUEUED` with the
  whole `base_size` filled (a fill landing under a queued cancel reads as a refused, retryable
  read, not as still working). Quote-sized orders, an absent `filled_size`, and `CANCELLED`,
  `EXPIRED` and `FAILED` are not judged. Every order the `Fake` answers is tested to rebuild
  through `Order.new/1`.
- **`Fake.replace_order/4` and its preview edited an order that was no longer working.** A
  cancelled or filled order was answered `{:ok, order}`, so a consumer's test passed an edit
  the venue refuses. They now answer `{:refused, {:edit_rejected,
  "ONLY_OPEN_ORDERS_CAN_BE_EDITED"}}` and `{:refused, {:edit_preview_rejected, [reason]}}`,
  and the order is left as it was.
- `Fake.preview_replace/4` priced an edit of a cancelled or filled order when the change named
  both fields (only the one-field form read the order). It now refuses that too.
- Four catalogue reads (`Rest.get_symbols/1`, `get_market_overview/1`, `list_instruments/1`,
  `get_alias_map/1`) had a `@spec` without `{:refused, term()}`.
- **`capabilities/0` declared `supports_margin: false` while the package sent `leverage` and
  `margin_type` on orders and read a margined CFM account.** It is now `supports_margin: true`
  with `max_leverage: :per_account` (Core refuses `true` with no ceiling, and the venue
  publishes no single one, so none is invented). Read from the spec, never probed, and
  `measured_against` says so. `supported_instrument_types` still excludes `:perp`.

### Documented

- `{:ok, :cancelled}` from `cancel_order/3` means the venue accepted the cancel request, not
  that the order is gone (`CANCEL_QUEUED` reads as `:open`); read the order back.
- `usage-rules.md`: the whole `OrderExecutionStatus` mapping (nothing defaults; unknown words
  are `nil`), the fee sign and absent fee currency, and the order refusals that had no doc
  line (`:invalid_stop_direction`, `:invalid_post_only`, `:invalid_client_order_id`,
  `:close_rejected`, `:missing_venue_timestamp`). The Core floor line said `0.3.114` (it is
  `0.3.119`), and it said the `user` channel needs a credential on `Feed`; `Feed` never
  subscribes `user`, so no order or fill stream exists.
- Stale doc and comment references corrected: `Feed` named `attempt_channel_reconcile/6` and
  `/7` (it is `/8`), a 6-tuple message that is a 7-tuple, and `transient_subscribe_failure?/1`
  (it is `transient_frame_failure?/1`); the `resubscribe_interval_ms` comment called the
  attempt-counting question still open, which probe 1 of the level2 measurements closed. The
  vendored WebSockex moduledoc said "four marked changes" and described a two-clause fix; it
  has seven. `Supervisor` said "both children" of three. `endpoint-inventory.md` counted 88
  callbacks and 49 experimental (89 and 50), and `reconciliation.md` listed three items as
  still to reconcile that were done.
- `capabilities/0`: a comment says `supports_short_selling: false` is the spot answer
  (futures can hold `:short`; never probed).

### Tests

- The Ed25519 signature of a minted JWT is now verified against the public key.
- The vendor `Order` example is decoded field by field (status, side, type, time in force,
  fills, average price, fee, time).
- New cases: cancelled order keeps its fills, a filled order's negative fee, a zero fill,
  refused edit of a non-working order (real path and Fake), non-boolean `has_next` on all
  three walks, README endpoint counts against `capabilities/0`.
- `capabilities/0` is pinned to `supports_margin: true`, `max_leverage: :per_account`, and
  `measured_against` naming it as read from the spec, not probed.
- `SymbolFormat` totality asserts the returned value, and a skipped `level2` event with a
  non-text product asserts nothing was delivered.

### Dependencies

- `dp_exchange_core` floor raised to `~> 0.3.120` (tick AR: conformance group 54 rebuilds
  every Order and Fill the Fake answers through `new/1`, and `Order.new/1` refuses a status
  that contradicts its filled quantity; groups 33, 35 and 37 no longer pass having examined
  nothing).

## [0.3.145] - 2026-10-21

### Fixed

- **A number was bounded by its exponent only.** `Rest`, `Socket` and `Prime` each refused a
  venue or caller number whose exponent passed 64 places and none refused a wide one, so a
  string or `Decimal` of a million digits parsed and was sent or compared whole. The rule is
  now one module, `DpExchange.Coinbase.VenueNumber`: at most 34 significant digits and 64
  places either side of the point; NaN and the infinities are not numbers. A venue field past
  it is `{:invalid_decimal, field, value}` (or `nil` where the field is optional), an order
  amount `{:invalid_quantity | :invalid_price | ...}`, a staking amount `{:invalid_amount, _}`.
  A bare integer in a venue field is held to it too. The bound is this package's judgement, not
  a venue measurement.
- **`quantization/1` carried a zero or negative increment, and a non-text status.** An
  increment or a maximum at or below zero is `nil` ("the venue did not say"), as an
  unparseable one already was; a minimum below zero is `nil`; a `status` that is not a string
  is `nil`. A caller rounding to a zero increment divided by zero. Orders are not rounded to
  an increment anywhere: the price and size are sent as given, in plain notation, and the
  venue's refusal of an off-increment value is returned (pinned by a test).
- **A blank asset (`"  "`) was accepted** by `transfer_internal/4` and by the Prime staking
  writes, which document a non-blank one. Both are `{:error, {:invalid_asset, v}}` now, the
  `Fake` included.
- **Amounts the decoders carried unchecked.** A closing order's size below zero, a futures
  position's `average_cost` or `mark_price` at or below zero, and a conversion's `from_amount`
  or `to_amount` below zero are `nil` ("the venue did not say"), as an order read back already
  was.
- **The vendored socket trusted a frame header's length.** websockex 0.5.1 held every chunk
  until the announced last byte arrived, so a header announcing 2^63 bytes held whatever
  followed without bound, and continuation frames were joined without limit. A frame, or a
  fragmented message, past `:max_frame_bytes` (default 32 MiB, a `Socket.start_link/1` option)
  is closed with status 1009: an ordinary `:link_down` and reconnect, held chunks released. A
  backlog of many small whole frames is not mistaken for one large frame (vendored fix 7).
- **`Socket` kept every product it had delivered for, for the life of the connection.** The
  set names the symbols of a `:sequence_gap` notice and grew with whatever product ids the venue
  sent. It is bounded at 1,024 products; past it a product is still delivered, not remembered,
  and one `:data_quality` notice (`details.reason: :delivering_set_full`) says so.
- **`Feed` recorded every unsubscribed name the venue delivered, with no bound.** With the
  alias catalogue not loaded a frame for a product outside `wanted` is delivered under the
  venue's id and was recorded as coverage for good (only `update_symbols/2` or an unsubscribe
  of that exact name removed it). A name you subscribed is always recorded; past 1,024 you did
  not, a frame is delivered but not recorded, and one `:data_quality` notice
  (`details.reason: :unwanted_delivery_unrecorded`) says so. `update_symbols/2` and
  `unsubscribe/2` narrow the record and arm the notice again.
- **A refusal's words, an order id and a venue text were sub-binaries of the whole response**
  and kept it alive for as long as a caller held the error or the struct. They are copied
  (`Rest`, `Prime`).

### Changed

- **A start option the tree does not read is refused at start.** `Supervisor.start_link/1`
  (and so `DpExchange.Coinbase.start_link/1`) answers `{:error, {:unknown_option, key}}` for a
  key outside `OptionKeys.check_start/1`'s table, and `{:error, {:invalid_options, opts}}` for
  options that are not a keyword list (credentials redacted). A misspelt `shard_spacing:` was
  dropped and the tree ran with the default.
- **`Feed` refuses a start value that cannot work.** `:url` must be a string or a `%URI{}`,
  `:alias_map_source` a function of no arguments and `:socket` a pid, each an `ArgumentError`
  at start that names the option and never echoes the value; a bad one used to surface at the
  first shard open or catalogue fetch.

### Security

- `VenueText.bound/1` decodes its copy with `:erlang.binary_to_term(bytes, [:safe])`. The
  bytes were always its own (a copy of an already-decoded term), so nothing changes in
  behaviour; Core conformance group 53 now requires `[:safe]` on every `binary_to_term`.

### Dependencies

- `dp_exchange_core` floor raised to `~> 0.3.119` (tick AQ: value types refuse non-positive
  prices and negative sizes, conformance groups 52 and 53, group 26 requires coverage to
  empty after the last unsubscribe).


## [0.3.144] - 2026-10-20

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.116`** (was `~> 0.3.114`). Its conformance groups
  now have teeth this package passes: group 39 counts a success only if it holds something to
  inspect, group 37 judges a bar's timeframe label, group 42 requires the sent
  `client_order_id` on `:order_unconfirmed`, and group 19 checks all 37 secret names.

### Fixed

- **A JWT minted on a host clock a few seconds ahead of the venue's was "not yet valid".**
  `Auth.jwt/2` set `nbf` to the wall-clock second it was minted. `nbf` is now back-dated 5
  seconds and `exp` is `nbf + 120`, so the window stays the documented two minutes and a clock
  up to 5 seconds ahead still signs a usable token. The 5 seconds is this package's margin,
  not a venue figure, and is not probed against a live key. `Auth.jwt/2` takes a `:now`
  (unix seconds) option as its clock seam.
- `usage-rules.md` no longer says a host clock "more than about two minutes" off produces a
  `401`: the tolerated skew is asymmetric (about +5 s / -115 s), now stated as such.

- **`get_historical_prices/4`: the 350-candle bound counts buckets by ceiling division.** The
  span of the whole seconds sent was divided with `div/2` (floor), so a window of
  `350 * width + (width - 1)` seconds passed the local check and was sent for the venue to
  refuse (measured 2026-08-28: over 350 is refused, not truncated). It is now
  `{:error, {:range_too_wide, requested: 351, max: 350}}` locally. Whether the venue counts a
  non-aligned span the same way is unmeasured; the refusal fails closed.
- **`get_trades/2`: `:since` is inclusive exactly.** It is sent as floored whole seconds, so
  the venue could return a print up to a second before a sub-second `since`, which was
  returned. It is filtered client-side now, as `:end` is and as the Fake already did.
- **A GTD order's text `end_time` must be RFC3339 with a zone or offset.** Any non-blank text
  (`"tomorrow"`, a zoneless time) was sent as given on a live order; it is now
  `{:error, {:invalid_end_time, value}}` before anything is sent.
- `get_server_time/1`'s docs (here and on the facade) state the asymmetric clock tolerance
  instead of "more than two minutes".
- `usage-rules.md`: the candle bucket rounding, the `end_time` rule, and that every
  authenticated subscribe mints its own JWT.

### Tests

- `test_helper.exs` sets `assert_receive_timeout: 5_000` and `refute_receive_timeout: 500`:
  every bare `assert_receive` had ExUnit's 100 ms window (a flake under `--cover` for a
  message that is coming) and two bare `refute_receive :request_was_sent` guarded a negative
  for 100 ms.
- `rest_test.exs`: a candle window of `350 * width + (width - 1)` seconds (1m, 1h, 1d) and
  `350 * 60 + 1` are refused with `requested: 351`; exactly `350 * 60` passes.
- `order_book_test.exs`: a print before a sub-second `since` is dropped.
- `place_order_test.exs`: a text `end_time` that is not RFC3339 with a zone is refused.
- `jwt_freshness_test.exs`: every subscribe frame (`level2`, `user`) carries a token minted for
  it (two subscribes never share one), valid when minted; `ticker` carries none.

## [0.3.143] - 2026-10-20

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.114`** (was `~> 0.3.111`). The conformance suite now runs
  group 51 against this package: its supervisor, feed, ledger and socket are started with
  canary credentials (`test/support/process_probe.ex`) and `:sys.get_status/2` of each must
  not print one. 0.3.114 also refuses an improper-list `opts` instead of raising.

### Changed

- **A tree is now `FeedLedger`, rate limiter, `Feed` under `:rest_for_one`** (was the limiter
  and the feed under `:one_for_one`). A new child, `DpExchange.Coinbase.FeedLedger`, holds
  what consumers asked the feed for; see the first "Fixed" entry.
- **A non-default atom `name:` derives the feed, limiter and ledger names**
  (`Module.concat(name, Feed | RateLimiter | FeedLedger)`) when `:feed`, `:limiter` and
  `:ledger` are not given, so two trees started with only distinct names no longer collide.
  The default tree keeps `DpExchange.Coinbase.Feed` and `DpExchange.Coinbase.RateLimiter`; an
  explicit option wins. The facade resolves the same names: `name:` is now an accepted key on
  `subscribe/2`, `unsubscribe/2`, `update_symbols/2`, `subscribe_notices/1`, `coverage/1`,
  `wanted/1`, `coverage_by_kind/1` and on every call that sends a request (metered in that
  tree's limiter), `create_account/1` excepted, where `:name` is the portfolio's name.

### Fixed

- **A crashed `Feed` no longer loses every subscription silently.** A restart used the
  start options, which never carried the symbols and subscribers added afterwards, so a
  consumer that had called `subscribe/2` once stopped receiving data and was told nothing.
  `Feed` now writes its wanted symbols, data subscribers and notice subscribers to the ledger
  after every accepted change, and a restarted feed reads them back in `handle_continue/2`
  (so `init/1` never blocks the supervisor on a socket connect), monitors the subscribers
  still alive, subscribes the symbols again, and sends every subscriber a `:coverage_change`
  notice, `details.reason: :feed_restarted`, with `details.symbols` and `details.symbol_count`.
  Subscribers that died meanwhile, and symbols nobody is left to receive, are not restored. The
  ledger holds no credentials. Tests: kill the feed, assert the same wanted set, the shard
  subscribed again, the notice, and a delivery reaching the subscriber.
- **Venue text quoted into an error is bounded.** `{:preview_rejected, errs}`,
  `{:edit_preview_rejected, errors}`, `{:invalid_decimal, field, value}`,
  `{:non_positive_price | :non_positive_quantity, ...}`, `{:unparseable_venue_timestamp, _}`,
  the unknown side, position side, position quantity and conversion status errors, the
  preview's `warning` and `preview_id`, and Prime's `{:wallet_asset_mismatch, _, held}` carried
  whatever the venue sent, a sub-binary of the whole response. New `DpExchange.Coinbase.VenueText`
  cuts text at 1,024 bytes with an `"… (N bytes)"` mark (as `Core.HttpClient` marks a cut
  body), renders a large term as a bounded, marked string, and copies everything out of the
  document. Short values are unchanged.
- **`Socket.wait_to_reconnect/2` is a plain sleep.** It waited for an `{:EXIT, parent, _}` message
  on the belief that `WebSockex` traps exits; nothing does, the message is never delivered and
  the branch could not run. What ends a socket in its backoff is the exit signal itself,
  which kills it mid-sleep. The dead branch, the `:parent` state key and the false comment are
  gone, and `socket_backoff_parent_exit_test.exs` now asserts what happens: a `:shutdown`
  signal ends the waiting process with that reason, and it does not trap exits.

- **The JWT of an authenticated subscribe no longer reaches `[:websockex, :frame, :sent]`
  telemetry handlers.** The vendored websockex put the whole sent frame in that event's
  metadata, and the `level2`/`user` subscribe frame carries a signed bearer token (valid two
  minutes), so any handler attached to the event, a catch-all logger included, received it.
  The event now carries `{:text, "[redacted: N bytes]"}`: type and size, not payload.
- **A socket that stops answers the sends still queued for it.** A queued `$websockex_send`
  message is the frame itself, JWT included, and a crashing special process prints its mailbox
  in the crash report; the sender was also left to its monitor. The vendored fork now replies
  `{:error, %WebSockex.NotConnectedError{connection_state: :closing}}` to each on the way out.
- **A feed that stops stops its sockets, and closes their links on the metrics channel.**
  Shard sockets are linked children of `Feed` that do not trap exits, so a supervisor's
  `:shutdown` ended them but `GenServer.stop/1` (reason `:normal`, which a link ignores) did
  not: they stayed connected to the venue, reconnecting on every drop, delivering to a feed
  that no longer existed. And none ran a disconnect callback, so a link gauge built on
  `[:dp_exchange, :link, :up | :down]` read "up" for a venue whose feed was gone. `Feed` now
  has `terminate/2`: each socket is stopped, and each not already reported down is closed once
  with `[:dp_exchange, :link, :down]` (`reason` the bounded stop reason). No notice follows.
- **Credentials that are not a map no longer leak through a `FunctionClauseError`.**
  `Credentials.wrap("the-secret")` (or a keyword list, a tuple) had no clause, and OTP prints
  the failed call's arguments: the init crash report of `Feed` and the `{:error, _}` its
  `start_link/1` returned carried the value. It raises `ArgumentError` naming only the kind.
- **A URL the socket cannot parse is not echoed.** `WebSockex.URLError` carries the URL whole,
  userinfo and query included, and a failed open's reason goes into a log line and a notice to
  every subscriber. `Socket.start_link/1` answers `{:error, {:invalid_url, :coinbase}}`.
- **A streamed trade's `id` no longer keeps its frame alive.** `Jason.decode/1` returns the id
  as a sub-binary of the whole frame, and the trade goes on to every subscriber; one that kept
  it (a de-duplication set, a window of recent prints) kept the frame. The id is copied.

### Documentation

- `usage-rules.md`: the fork's two new changes (sent-frame telemetry, queued sends on stop),
  `{:invalid_url, :coinbase}`, the `ArgumentError` for non-map credentials, and what stopping
  the feed does to its sockets and links.
- Audit record (tick AO, `level2` cost): the socket holds **no book**. A `level2` `update`
  costs one pass over its own rows (two `Decimal.parse/1` per row, a `MapSet` of the frame's
  distinct `event_time` strings parsed once each) and is passed on as an
  `OrderBookDelta`; only a `snapshot` sorts, once, as it arrives. `Feed` holds only symbol
  keys and timestamps, never a frame, and every venue string it keeps is a copy. Nothing in
  `lib/` creates an atom from venue or caller text.

## [0.3.142] - 2026-10-19

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.111`** (was `~> 0.3.109`). That release refuses a GET with a body
  before sending (Req 0.7.0-0.7.2, which the Core floor admits, sent it as a retried POST) and
  refuses URL userinfo over plain http.

### Fixed

- **`preview_order/3` and `preview_replace/4` refuse a `200` that is not a preview.** The
  venue's schemas require `errs` (order preview) and `errors` (edit preview) on the response. A
  `200` object without that list (`{}`, another service's reply, or `null` in its place) came
  back `{:ok, %{order_total: nil, ...}}`, a preview of nothing that reads as "the venue priced
  my order". It is now `{:error, :unexpected_response_shape}`; an empty list is still a
  preview, a non-empty one is still `{:refused, {:preview_rejected, errs}}` /
  `{:refused, {:edit_preview_rejected, errors}}`.
- **Dependency floor.** Audited every `Decimal`, `Jason`, `Req`, `:telemetry` and standard
  library call in `lib/` and `test/` against decimal 2.0.0, jason 1.4.0, req 0.7.0 and Elixir
  1.18. The only call missing at a floor was `Decimal.lte?/2` (decimal 2.2), already replaced
  in `consistent_bar/4`; no other call is.

### Documentation

- `usage-rules.md`: new "The REST token is minted per attempt, for one method and path"
  section (the JWT's `uri` claim is `METHOD host/path` without the query, is signed again for
  every attempt, and a `401` is a one-attempt `{:refused, {:venue_error, 401, _}}`, with host
  clock skew as the first thing to rule out). The refusal list names the two-element
  `{:refused, {:venue_error, status}}` (a refusal with no text) and `{:refused, :not_found}`.
  The missing-limiter answer is `{:error, {:exchange_error, :coinbase, "Rate limiter
  unavailable"}}` (it was written as the bare string, untagged since transport failures kept
  Core's tag). The Core floor is `~> 0.3.109`, not `0.3.101`. The preview shape refusal above is
  listed.
- `docs/design/README.md` names this package (it said `dp_exchange_core`) and no longer lists a
  `closed/README.md` that does not exist; the code-samples template configures
  `:dp_exchange_coinbase`.

### Tests

- `test/dp_exchange/coinbase/jwt_binding_test.exs` pins the JWT's `uri` claim for a GET (no
  query string), POST, PUT and DELETE, a percent-encoded path segment, a fresh token per
  attempt of a retried read, and a `401` answered after exactly one attempt.

## [0.3.141] - 2026-10-19

### Changed (BREAKING)

- **`replace_order/4` and `preview_replace/4` answer the family tag for a change that is not a
  change (Core conformance group 50).** A non-map was `{:error, {:invalid_order_changes, v}}`
  and an empty map (or one whose `:price` and `:quantity` are both `nil`) was
  `{:error, :no_order_changes}`; both are now `{:error, {:invalid_order_request, v}}`, `v`
  the value as given (`%{}`, `nil`, `"price"`, `[price: "1"]`). Real path and `Fake` alike.
- **The rest of `Core.Venue.replace_order/4`'s change-map rules are conformed (same two calls).**
  The first key other than `:price` and `:quantity` is `{:error, {:unsupported_order_field,
  key}}` (was `{:unsupported_order_edit, keys}`, the whole list). Each field present is judged
  by `place_order/3`'s rule and tag, and a present `nil` is `{:invalid_price, nil}` /
  `{:invalid_quantity, nil}` rather than "not given". **A change may name only one field**
  (`:missing_required_edit_field` is gone): `EditOrderRequest` requires `price` and `size`, so
  the unchanged one is read from the order with `get_order/3` and sent beside the new one. The
  read and the edit are two requests, so an order that fills or is cancelled between them is
  edited with a stale value (the venue's refusal is the backstop); a field the order does not
  state (a market or quote-sized order has no limit price) is
  `{:error, {:order_field_unavailable, field}}`, and a failed read is returned as it came with
  nothing sent. The `Fake` keeps the order's own field and refuses an unknown id for a partial
  change as `{:refused, :not_found}`.
- `preview_order/3` already answers a request `place_order/3` refuses with the identical tuple
  (both run `Rest.order_plan/2`); a test now pins all five of Core's `order_request_cases/1`.

### Fixed

- **A `level2` sequence gap now actually repairs the book (tick AM).** The repair re-sent the
  shard's subscribe on the belief that the venue answers a subscribe with a full snapshot.
  By DpCryptoManagement's probe 1 (`docs/reference/coinbase/level2-session-limit.md`: the same
  30 products re-sent fourteen times returned `books=30`, then `books=0` every time) the venue
  replays nothing for a product the session already carries, so the book the gap had made
  unreliable stayed so until the next reconnect, while the notice said it was being
  re-issued. The gap now unsubscribes the shard's symbols and subscribes them again, in that
  order on the same connection (probe 3's pattern, and the order that keeps the shard inside
  its own symbol count). A failed unsubscribe is stranded and repaired by the next resubscribe
  tick, which releases then re-subscribes the shard. A reconnect, which is a new session, still
  re-issues with a plain subscribe. Not measured against the live venue by this repo.
- **`:link_down` closes a `:link_up`, once (tick AM).** `websockex` calls `handle_disconnect/2`
  for the drop of a live session and again for every reconnect attempt that then fails; each
  call sent a `:link_down` notice, a `[:dp_exchange, :link, :down]` event and a `Feed` link
  report with no `:link_up` between them, one per backoff turn for the whole outage. Only the
  drop of a session that ran is reported now (`link_reconnect_attempt` still reports every
  attempt). And a shard socket that crashes while its link is already down no longer sends a
  second `:link_down` notice (it was already withheld from telemetry); it is logged.
- **An unusable `ticker` or `level2` event is reported, not dropped in silence (tick AM).** An
  event with no `tickers` list, no usable `product_id` or `updates`, an unknown `type`, or that
  is not an object at all produced no notice, so a venue changing the shape of those events
  read as a quiet market (`market_trades` already reported it). It is a `:data_quality` notice
  with `details.reason: :unexpected_event`, `details.channel` `:ticker` or `:level2`,
  `details.payload` the event's shape (type and key names, never values) and `details.event`
  the bounded event, once per shape and connection. The frame's other events still decode.
- **`Fake.get_order_book/2`, `get_trades/2` and `get_historical_prices/4` refuse a credential the
  real read refuses (tick AM).** Each real read signs when given `opts[:credentials]` and
  answers `{:error, {:missing_credentials | :invalid_credentials, :coinbase}}` for one that
  cannot sign, after its local option checks and ahead of the venue's word on the symbol. The
  fake ignored the option, so a consumer's test with a mistyped key passed against it and was
  refused in production (`get_price/2` and the catalogue reads already agreed).

- **A retired shard's link is closed on the metrics channel (tick AM).** A shard socket stopped
  because its symbols were unsubscribed runs no `handle_disconnect/2`, so its
  `[:dp_exchange, :link, :up]` was never closed and a consumer tracking open links saw it up
  forever. Retiring it now emits `[:dp_exchange, :link, :down]` with reason `":retired"` (not
  when the socket had already reported its drop). No `:link_down` notice is sent: that kind
  means the route was lost, and a retire is the consumer's own request.
- **`resubscribe_interval_ms` is validated at start like the other delays (tick AM).** A value
  that is not a non-negative integer is an `ArgumentError` from `Feed.start_link/1`
  (`"resubscribe_interval_ms must be a non-negative integer, got: ..."`); `nil` still takes the
  default.

### Documentation

- `docs/reference/coinbase/level2-session-limit.md` records what probes 1 and 3 imply for gap
  repair, and what is not known about a `level2` subscription's life against its JWT's
  two-minute expiry: the token is built per frame sent (first subscribe, retries, the
  60-second re-issue, reconnects, gap refresh), never cached, but whether the venue enforces
  expiry on a live subscription is neither documented nor probed (tier 3). `usage-rules.md`
  states the gap repair and the once-per-outage `:link_down`.

## [0.3.140] - 2026-10-18

### Changed (BREAKING)

- The calls that are always sent exactly once no longer accept `:retry_attempts` or
  `:retry_delay` (tick AL): `cancel_order`, `replace_order`, `transfer_internal`,
  `create_account`, `delete_portfolio`, `commit_conversion`, `schedule_futures_sweep` and
  `cancel_futures_sweep` answer `{:error, {:unknown_option, key}}` for either, whatever the
  value, before anything is sent (the `Fake` too). They used to accept the key and then
  overwrite it with `retry_attempts: 1`, so a caller's `retry_attempts: 3` was silently
  ignored. Writes retried under an idempotency key (`place_order`, `close_position`, the
  Prime staking writes) keep both keys. `replace_order`'s read-back of the order is a read
  and now runs with Core's default retry (it no longer inherits a caller's retry value).
- `cancel_order/3` for an id the venue does not hold is `{:refused, :not_found}` (conformance
  group 49, as `get_order/3`). The `Fake` answers it for an id it never issued. The real path
  does NOT infer it from the reason: at-spec.yaml:6373 titles `UNKNOWN_CANCEL_ORDER`
  "Internal error when placing cancel request" (the words it also gives
  `INVALID_CANCEL_REQUEST`). On that per-row reason it makes one `get_order` read of the id
  (sent once) and answers `{:refused, :not_found}` only if the venue's own answer to that read
  is a 404; any other read answer (the order exists, a transport error) keeps
  `{:refused, {:cancel_rejected, "UNKNOWN_CANCEL_ORDER"}}`. Every other reason is unchanged.
  The cancel was `{:cancel_rejected, "UNKNOWN_CANCEL_ORDER"}` for an unknown id before.
- A conversion whose status is `TRADE_STATUS_EXPIRED` or `TRADE_STATUS_FAILED` is now refused
  as `{:unknown_conversion_status, word}` (on a commit, `{:write_unconfirmed, trade_id, _}`)
  instead of read as `:expired` / `:failed`. at-spec.yaml `TradeStatus` is UNSPECIFIED,
  CREATED, STARTED, COMPLETED and CANCELED only; the other two were mapped with no spec
  evidence.
- `query_transaction_validators/3` checks the paging members of `opts[:extra]` it can name
  from the spec: `cursor` a string, `limit` an integer 1..1000, `sort_direction` `"DESC"` or
  `"ASC"`; otherwise `{:error, {:invalid_extra, key, value}}` and nothing is sent.
- Prime staking `opts[:metadata]` is held to the spec: `PortfolioStakingMetadata` and
  `WalletStakingMetadata` define `external_id` only (a string, at most 255 bytes), so a map
  with any other member, or a non-string or longer `external_id`, is
  `{:error, {:invalid_metadata, v}}` (it was any map). The docs now say a repeated
  idempotency key FAILS on the wallet-scoped stake/unstake (the portfolio ones and
  `claim_rewards` return the original); a re-sent wallet write was already
  `write_unconfirmed`, never a refusal.

## [0.3.139] - 2026-10-18

Depends on dp_exchange_core 0.3.105 (conformance group 46: a call that sends no request takes no transport key).

### Changed (BREAKING)

- A shared transport key is accepted only where the call reads it (tick AK). The calls that
  send no request (`subscribe`, `subscribe_notices`, `unsubscribe`, `update_symbols`,
  `coverage`, `wanted`, `coverage_by_kind`, `market_status`) now accept only their own keys
  plus `:credentials`: `timeout: 5_000`, `plug:` and the rest answer
  `{:error, {:unknown_option, key}}` (the plain-value reads raise `ArgumentError`). On every
  request call `:environment` and `:base_url` are refused the same way: the hosts are
  constants and neither was ever read, so a caller who passed one got production regardless.
- `:adapter`, `:req_adapter`, `:max_retry_after_s`, `:max_body_bytes` and `:log_requests`
  were accepted and silently dropped on every REST and Prime call; they are now forwarded to
  `Core.HttpClient`, so `max_body_bytes:` really caps a response body.


## [0.3.138] - 2026-10-18

Depends on dp_exchange_core 0.3.103 (conformance groups 44, fake export parity, and 45, notice shapes).

### Fixed

- **BREAKING (notice shape): `Notice.details.reason` is an atom or atom-led tuple, never
  text** (Core's notice conformance rules). The text moved to `details.message`:
  `:link_down` from a socket drop is `:disconnected`, from a crashed shard `:shard_crashed`;
  `:coverage_change` is `:subscribe_failed`, `:unsubscribe_failed` or `:shard_open_failed`;
  the degraded-attribution `:data_quality` is `:alias_catalogue_unavailable`; an unsubscribed
  channel notice gained `:unsubscribed_channel`; a frame that is not JSON is `:undecodable`
  (was the decoder's text). Telemetry `reason` is unchanged.
- **`opts[:metadata]` is now sent on the portfolio-scoped staking writes.** The spec gives
  `PortfolioStakingInitiate` and `PortfolioStakingUnstake` a top-level `metadata`
  (`external_id`) member (prime-spec.yaml:7286, :7453), the same option the wallet-scoped
  body already sent; `Prime.stake_portfolio/5` and `unstake_portfolio/5` accepted it and sent
  nothing. A `:metadata` that is not a map is now `{:error, {:invalid_metadata, v}}` on all
  four staking writes, and the Fake refuses it identically.
- **`get_accounts(uuid: _, limit: _)` is `{:error, {:unsupported_option, :limit}}`.**
  `GET /accounts/{account_uuid}` has no page size; the key was validated and then sent
  nowhere, while `portfolio:` beside `uuid:` was already refused. The Fake refuses identically.

### Documentation

- `usage-rules.md` stated the `dp_exchange_core` floor as `~> 0.3.95`; it is `~> 0.3.101`.
  The staking `:metadata` paragraph and the `get_accounts` option notes now match the code,
  and `OptionKeys`' moduledoc lists `get_alias_map` among the functions with no own keys.

## [0.3.137] - 2026-10-17

### Changed — BREAKING

- **Every facade function that takes options now refuses a key it does not read, through
  `DpExchange.Core.Options` — requires `dp_exchange_core ~> 0.3.101`.** The earlier local
  helpers (`Rest.check_options/2`, and the lists kept in `Prime` and `Feed`) are gone;
  `DpExchange.Coinbase.OptionKeys` is the one table of each function's own keys, and
  `DpExchange.Coinbase` and `DpExchange.Coinbase.Fake` both call it. The calls added by this
  change: `get_price/2`, `get_top_of_book/2`, `get_symbols/1`, `get_market_overview/1`,
  `list_instruments/1`, `get_server_time/1`, `test_connection/2`, `get_roles/1`,
  `market_status/1`, `place_order/3`, `preview_order/3`, `replace_order/4`,
  `preview_replace/4`, `cancel_order/3`, `get_order/3`, `close_position/3` (its keys are
  `:client_order_id` and `:size`), `list_payment_methods/2`, `get_payment_method/3`,
  `rename_account/3`, `delete_portfolio/3`, `quote_conversion/4`, `commit_conversion/2`,
  `get_conversion/2`, `staking_status/4`, `unstake_status/4`, `preview_unstake_wallet/6`,
  `unsubscribe/2`, `update_symbols/2` and `coverage/1`, `wanted/1`, `coverage_by_kind/1`
  (these three have no error channel, so they raise `ArgumentError` on an unknown key or on
  options that are not a keyword list). A key such as `limt:` answers
  `{:error, {:unknown_option, :limt}}` before anything is sent. The shared transport keys
  are now `DpExchange.Core.Options.transport_options/0` (adding `:environment`, `:base_url`,
  `:req_adapter`, `:adapter`, `:max_retry_after_s`, `:max_body_bytes`, `:log_requests`). A
  call that answers `{:error, :not_supported}` still does, whatever the options. A caller
  that passed a stray key must stop passing it.
- **Streaming calls read only what routes them.** `subscribe/2` and `subscribe_notices/1`
  accept `:to` and `:feed`; `unsubscribe/2`, `update_symbols/2`, `coverage/1`, `wanted/1` and
  `coverage_by_kind/1` accept `:feed`. A start option such as `:url` or `:max_queue_len`
  passed to them was silently ignored and is now `{:unknown_option, key}` (or
  `ArgumentError` for the three plain reads). `Feed.subscribe_options/0` is removed.
- **Positional arguments are refused before options** in `get_trades/2`,
  `get_historical_prices/4` (a malformed symbol was answered after a missing `:limit` or a
  bad option) and `stake/3` / `unstake/3` (`asset` and `amount` before the options).
- **Options that are not a keyword list no longer raise** in `get_positions/1`,
  `list_futures_positions/1`, `list_portfolios/1`, `create_account/1`, `rename_account/3`,
  `get_roles/1`, `quote_conversion/4`, `commit_conversion/2`, `get_conversion/2` and
  `transfer_internal/4` (`Keyword.get/3` and `Keyword.merge/2` raised before the option
  check could run); they answer `{:error, {:invalid_options, v}}`.
- **An option a read does not honour is refused by name: `{:error, {:unknown_option, key}}`.**
  `get_orders/2`, `get_trade_history/2`, `get_trades/2`, `get_historical_prices/4` (its
  options and its range), `get_order_book/2`, `get_balances/2`, `get_accounts/2`,
  `get_fees/2`, `get_trade_volume/2`, `list_portfolios/2`, `get_portfolio_breakdown/3`,
  `create_portfolio/2`, `transfer_internal/4`, every futures (CFM) read and sweep call
  (`schedule_futures_sweep/2` included: a misspelt `usd_amout:` read as absent sweeps every
  available dollar), `get_current_margin_window/2`, the Prime staking calls (`stake/3`,
  `unstake/3`, `claim_rewards`, `query_transaction_validators`) and `subscribe/2` /
  `subscribe_notices/1` (a misspelt `too:` subscribed the caller) dropped a misspelt key
  without a word, and
  answered for a different question than the one asked: `limt: 5` returned an unbounded
  history, `symbl: "BTC-USD"` an unfiltered one, `strat:` a default 300-bar window. The
  transport keys (`:plug`, `:retry_attempts`, `:retry_delay`, `:timeout`, `:weight`,
  `:rate_limit_blocking`, `:limiter`, `:credentials`) are always accepted. Options that are
  not a keyword list are `{:error, {:invalid_options, v}}` (they raised
  `ArgumentError`). `Fake` refuses identically (it calls the same `Rest` validators).
  A caller that passed an extra key to these reads must stop passing it. Pinned by
  `option_and_decoder_review_test.exs`.

### Fixed

- **`get_orders/2` and `get_trade_history/2` sent a `:limit` above the spec's type.** The
  order list's `limit` is `int32` and the fills' `int64` (at-spec.yaml); a larger integer is
  now `{:error, {:invalid_option, :limit, v}}`, as `get_trades/2` answers it, and nothing is
  sent.
- **A fill commission the venue stated and this could not read became a fee-free fill.**
  `"abc"`, `"NaN"`, `"Infinity"` or an object in `commission` went through bare `decimal/1`
  to `fee: nil`. It is now `{:error, {:invalid_decimal, :fee, v}}`; an absent, `null` or `""`
  commission is still `nil`, "not stated".
- **A fills `cursor` that was present and not a string ended the walk as complete.** A
  number or object there returned the pages so far as the whole history. It is now
  `{:error, :unexpected_response_shape}`.
- **A Prime `opts[:extra]` / `opts[:body]` with a key that is not an atom or string** (a
  tuple, a map) raised `Protocol.UndefinedError` in `to_string/1` in the caller's process;
  it is now `{:invalid_extra, v}` / `{:invalid_body, v}`.
- **The futures (CFM) reads without options (`get_futures_balance_summary/2`,
  `list_futures_sweeps/2`, `cancel_futures_sweep/2`, `get_intraday_margin_setting/2`,
  `set_intraday_margin_setting/3`) ignored `portfolio:`**; they now refuse it as
  `{:unsupported_option, :portfolio}`, as `get_positions/2` already did.
- **`quote_conversion/5` and `get_conversion/3` raised `FunctionClauseError` in the caller's
  process for a `total_fee` that was a string or a number** (`get_in/2` through
  `Access.get/3`). An absent or `null` `total_fee` is `fee: nil` ("not stated"); one the
  venue sent that is not an object with a readable `amount` (a string, a number, an object
  with no `amount` or an unreadable one) is `{:error, :unexpected_response_shape}`, since
  "no fee" and "a fee this could not read" are different answers.

## [0.3.136] - 2026-10-17

### Fixed

- `DpExchange.Coinbase.Fake` now exports every function the facade does, at the same
  arities. It lacked the futures reads and sweeps (`list_futures_positions/1`,
  `get_futures_position/3`, `get_futures_balance_summary/2`, `list_futures_sweeps/2`,
  `schedule_futures_sweep/2`, `cancel_futures_sweep/2`, `get_intraday_margin_setting/2`,
  `set_intraday_margin_setting/3`, `get_current_margin_window/2`), the Prime staking calls
  (`query_transaction_validators/3,4`, `staking_status/3,4`, `unstake_status/3,4`,
  `claim_rewards/3,4`, `preview_unstake_wallet/5,6`), `get_portfolio_breakdown/3`,
  `delete_portfolio/3`, `get_server_time/0,1`, `venue_does_not_serve/0`, and the zero-option
  forms `get_market_overview/0` and `list_instruments/0`; a consumer's test calling any of
  them got `UndefinedFunctionError` where production answered. Each runs the injected outcome,
  the real function's own argument checks, the credential check (Prime's triple for Prime)
  and answers in the vendor spec's shape. A new test asserts
  `Coinbase.__info__(:functions) -- Fake.__info__(:functions) == []`.

### Changed

- New public validators shared by the real code and the Fake so they cannot drift:
  `Rest.validate_futures_position/2`, `Rest.validate_sweep_amount/1`,
  `Rest.validate_margin_setting/1`, `Rest.validate_margin_window_options/1`,
  `Rest.validate_portfolio_breakdown/2`, `Prime.validate_validators_query/2`,
  `Prime.validate_wallet_scope/2`, `Prime.validate_preview_unstake/3`,
  `Prime.validate_claim/3`. Behaviour of the real calls is unchanged.

## [0.3.135] - 2026-10-17

### Dependencies

- Requires `dp_exchange_core ~> 0.3.99`: its tightened conformance groups 12 and 38 run
  against this package's fake and pass.

### Fixed

- **A crashed shard socket now emits telemetry `[:dp_exchange, :link, :down]` (tick AI).**
  `Feed.isolate_crashed_shard/5` sent the `:link_down` notice but no telemetry event, because a
  crashing socket runs no `handle_disconnect/2`, so a consumer's link gauge stayed "up". The
  feed emits it once with bounded reason text, and skips a socket already in `down_links` (its
  own drop was already reported). Tests in `feed_crash_telemetry_test.exs`.
- **The feed's four retry/deadline/refresh delays are validated at start (tick AI).**
  `subscribe_retry_delay_ms`, `alias_map_retry_delay_ms`, `alias_map_fetch_timeout_ms` and
  `alias_map_refresh_ms` were read unchecked and handed to `Process.send_after/3` later, so a
  negative, fractional or string value crashed the `Feed` inside `handle_info` on every alias
  fetch (a restart loop). Each must now be a non-negative integer (`nil` = default) or `init/1`
  raises `ArgumentError`, as `shard_spacing_ms` does. The four options are now documented in
  `usage-rules.md`. Tests in `feed_delay_opts_test.exs`.

## [0.3.134] - 2026-10-16

- **Conformance group 42 supplied (tick AH).** The contract test now passes
  `ambiguous_place_order:`, running the real `Rest.place_order/3` against a 503 plug, so the
  suite holds `{:order_unconfirmed, id, reason}` after a fault past the send. The
  `dp_exchange_core` floor is `~> 0.3.98`.

## [0.3.133] - 2026-10-16

- **Retries on keyed or repeat-safe writes are requested explicitly (tick AH).** Core 0.3.98
  sends a non-GET once by default. `Rest` (orders, close position, previews, convert quote,
  rename, margin setting) and `Prime` (keyed staking writes, previews, validator query) now
  pass `retry_attempts: 3` via `put_new`: behaviour is unchanged on any Core and a caller
  can still lower it. Writes with no venue key (`once/1` paths) still send once. Docs that
  said Core retries writes by default were corrected.

- **Prime staking writes follow DV6 (tick AH).** A Prime write's first-attempt 4xx was a
  refusal only for 400/401/403/404; a 409 or 422 fell through to
  `{:error, {:write_unconfirmed, key, _}}`, inviting a retry of a request the venue had
  plainly declined, and a first-attempt 429 was unconfirmed too instead of a plain
  `{:error, _}`. Every first-attempt 4xx except 429 is now `{:refused, _}`; a first-attempt
  429 is a plain error; either answered to an internal retry stays unconfirmed.

## [0.3.132] - 2026-10-16

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.131] - 2026-10-16

- **The last data subscriber's death releases the feed's symbols (tick AG).** `Feed` dropped
  a dead pid subscriber but kept the shared `wanted` set, so shards stayed open, subscribed
  and delivering to nobody. When the dying pid was the last member of `subscribers`, the
  whole set is now released through the `unsubscribe/2` path (shards narrow and retire
  normally). A registered-name subscriber (never monitored) keeps the set; a notice-only
  subscriber's death releases nothing. Same rule as Gemini and Robinhood. Tests in
  `feed_test.exs`.
- **A socket's `delivering` set no longer outlives the subscription or the session (tick AG).**
  `Socket` kept every symbol it had ever delivered, so on a shard whose membership churned
  the set grew with the churn, and a `:sequence_gap` notice named books the consumer had
  unsubscribed ("re-read these" for symbols it no longer holds). `Socket.unsubscribe/3` now
  removes the symbols from the set, and a (re)connect resets it, since delivery is scoped to
  the session as `last_seq` is. Tests in `socket_test.exs`.

## [0.3.130] - 2026-10-15

- **Decoders refuse a reply that names the same thing twice, and an impossible bar (tick AF).**
  `get_historical_prices/4` refuses two bars with one `opened_at` and a bar whose high is
  below its low or whose open/close lies outside that range; `get_trades/2` refuses a repeated
  `trade_id`; `get_order_book/2` refuses two rows at one price on a side; `get_orders/2` a
  repeated order id; `get_trade_history/2` a fill row repeated byte for byte;
  `get_balances/2` the same account row twice; the catalogue reads
  (`get_symbols/1`, `get_market_overview/1`, `list_instruments/1`, `get_alias_map/1`) refuse
  two rows that disagree about one product and keep a row repeated verbatim once. All answer
  `{:error, :unexpected_response_shape}`; each used to return a plausible, wrong list.
- **A balance below zero, and a non-positive overview price, are not stated.**
  `available_balance`/`hold` below zero are `nil` (so is the total), and `get_market_overview/1`
  answers `nil` for a `price`, `high_24h` or `low_24h` at or below zero and for a negative
  `volume_24h`.
- **`Fake.get_order_book/2` caps a side at 50 levels.** A valid `depth: 2_000_000_000` built
  two billion levels and never returned. **`Fake.get_symbols/1`, `get_market_overview/1` and
  `list_instruments/1` now refuse a malformed `:credentials`**, as the real catalogue reads
  do (they ignored it).
- **A stale silence-check timer is cancelled.** `Socket` kept no ref for its 15 s silence
  check, so a dropped connection's pending tick fired into the next connection. The ref is
  kept (`:silence_timer`) and cancelled on disconnect, on a new connect and when re-armed.

## [0.3.129] - 2026-10-15

- **`dp_exchange_core` floor raised to `~> 0.3.95` (tick AE).** The old floor predated `wanted/1`
  (0.3.93), the conformance group 41 options this package's contract test passes (0.3.94,
  ignored by an older Core: a silent pass) and the groups that no longer pass vacuously
  (0.3.95).

### Fixed

- Documentation accuracy only, no behaviour change (tick AE). The README counted 88 callbacks
  with 49 `:experimental`; the contract has 89 (`wanted/1` joined it) and 50 are
  `:experimental`, 39 `:unsupported`. `usage-rules.md` now says the Fake's `subscribe/2`
  defaults to `channels: [:quotes]` where the real feed defaults to `[:quotes, :order_book]`.
  A stale spec line reference in `Rest` (the candles `limit`, `at-spec.yaml:476-482`) and the
  "other forty-eight" count in `capabilities/0`'s comment (forty-nine) were corrected.

## [0.3.128] - 2026-10-14

### Added

- The conformance suite runs Core's group 41 (family reasons) with `unlisted_symbol:` and
  `padded_credentials:`, so an unlisted symbol answering anything but `{:refused, :not_listed}`
  or a padded credential answering anything but `{:error, {:invalid_credentials, venue}}` fails
  this package's own suite. `dp_exchange_core` 0.3.94.

## [0.3.127] - 2026-10-14

### Changed

Facade consistency (tick AD part 2; design `2026-10-14_design-facade-consistency`).

- **BREAKING (returned reason): a plaintext remote URL on a credentialed socket is
  `{:error, {:insecure_url, :coinbase}}`**, not `{:error, :insecure_websocket_url}` (D8).
- **BREAKING (returned reason): `{:invalid_range, range}` carries the range the caller
  passed** (D9). `get_historical_prices/4` used to return `{:invalid_range, start: s,
  end: e}` with the window after defaults; `get_trade_history/2` now returns
  `{:invalid_range, [start: s, end: e]}` (same value as before, written as the list it is).
  `Fake` shares the validation.
- **BREAKING (notice kind): an `error` frame that is neither authentication nor "too many"
  is a `:refusal` notice, not `:degraded`** (D4), with `details: %{reason:
  :subscription_rejected, symbols: [...]}`; the venue's text stays in `message`. The frame
  names no product, so `symbols` is everything the socket was asked to carry. The `Socket`
  now remembers what it was asked to carry (tracked from `subscribe/4` / `unsubscribe/3`).
- **`wanted/1` on the facade, `Feed` and `Fake`** (D10): the symbols asked for, sorted,
  delivering or not. A plain public function; the Core callback is optional.
- **Vendored websockex no longer re-joins the whole buffer on every TCP chunk of a large
  frame.** It was quadratic in the chunk count. Chunks of an incomplete frame are now held
  until its header's length says the last byte has arrived, then joined once. Frame
  semantics unchanged; documented in the file as its fourth local change. Test: a ~400 KB
  frame delivered in 400 chunks, followed by a small frame, through a real socket.

### Fixed

Hot-path retention and timer hygiene (tick AD).

- **`Socket` no longer keeps a whole frame alive through a 120-character subject.** The
  strings `Jason` decodes are sub-binaries of the frame, and `reported_faults` (up to 256 per
  connection) and the notices sent to subscribers held slices of them: a `level2` frame of
  hundreds of kilobytes stayed in memory per remembered fault. The fault subject, the
  unsubscribed-channel name and the venue's error text are copied before they are kept.
- **`Feed` prunes a retired shard's gap bookkeeping.** `gap_resubscribed_at` and
  `gap_resubscribe_due` were never pruned, and a trailing gap re-issue timer armed for a shard
  that was since retired still ran its course. Both go with the shard, and the timer is
  cancelled.
- **`Feed` cancels the alias-map fetch's timeout timer when the fetch answers or dies.** The
  timer was dropped, so every fetch left one pending for the rest of its window.
- **`Feed`'s per-frame delivery does less work for the common frame.** A product with no
  alias is resolved by one set lookup rather than four list passes, and an unaliased payload is
  delivered as received instead of being rebuilt per frame. No observable change.

## [0.3.126] - 2026-10-14

### Fixed

Decoder robustness against hostile or malformed venue payloads. Every item is a value that
parses cleanly and used to be carried through as a plausible one.

- **A fill or a tape print of zero or negative size, or a fill at a price of zero or less,
  was returned as an execution.** `get_trade_history/2` and `get_trades/2` now refuse it
  (`{:non_positive_quantity, :quantity, v}`, `{:non_positive_price, :price, v}`), and a
  streamed `market_trades` print of zero or negative size is reported through `:data_quality`
  and not delivered.
- **A trade id that was a map, list, float or number was carried as the id** by REST. A trade
  id is a non-empty string on both paths now (the stream already refused a number), and a
  fill's `trade_id` is a string or absent.
- **A negative volume, size or price on a read was carried as stated.** A negative candle
  volume, a negative newest-print size on `get_price/2`, a negative streamed `volume_24_h`, and
  a negative `filled_size`, `base_size`, `limit_price`, `stop_price` or `average_filled_price`
  on an order read back are `nil` ("not stated"), as an unreadable value already was.
- **A JSON float with an absurd exponent (`1.0e300`) bypassed the 64-place bound** every
  decimal string is held to; it is `nil` now.
- **`get_top_of_book/2` accepted a best price of zero or less and a negative size.** It
  refuses them as `get_order_book/2` already did (`:unexpected_response_shape`).
- **A futures position whose `product_id` was a number, a map, `""` or blank** was returned as
  a position with that "symbol"; it refuses the reply (`{:missing_required_field, :symbol}`).
- **A portfolio row with `deleted` as a string** (`"false"` is truthy) or a non-string `name` /
  `type` is `:unexpected_response_shape`.
- **A preview whose `errs` (or an edit preview whose `errors`) was present and not a list**
  was returned as a successful preview; it is `:unexpected_response_shape`.
- **A catalogue row with a blank `product_id` was listed** as the symbol `""`; it is skipped
  like one with no name. A non-string `base_currency_id` / `quote_currency_id` / `status` is
  `nil`, not carried into a field typed `String.t() | nil`.
- **`get_accounts/2` (listing), `list_payment_methods/2`, `list_futures_sweeps/2` and
  `list_futures_positions/2` handed back a non-object entry** among the venue's own maps; they
  answer `:unexpected_response_shape`.
- **A venue's failure reason was copied whole** into `{:order_rejected, _}`,
  `{:close_rejected, _}`, `{:edit_rejected, _}` and `{:cancel_rejected, _}`. Strings are cut to
  2,048 characters as `refusal/2`'s text is, and a cancel's non-string `failure_reason` is
  `:unexpected_response_shape`.
- **A subscribed channel (`ticker`, `l2_data`, `market_trades`) whose `events` was absent,
  `null` or not a list, and a frame that was JSON but not an object, were dropped silently.**
  Each is now one `:data_quality` notice per fault (reason `:unexpected_event` /
  `:unexpected_frame`). Heartbeats and acknowledgements stay silent.

## [0.3.125] - 2026-10-14

- **A retried channel subscribe re-subscribed a symbol unsubscribed while it was pending.** It
  carried the list from when it failed; it now sends only what its shard still holds, and
  nothing at all when that is empty. On `level2` the resurrected symbol held one of the 30
  session slots until the socket died.
- **A frame sent to a socket between connections was treated as a permanent failure.** The
  socket answers `%WebSockex.NotConnectedError{}` at once for a send queued during a
  reconnect; that logged "failed permanently", sent a false "will keep failing every cycle"
  coverage notice and stranded an unsubscribe. It is now transient and retried.
- **A synchronous shard open whose connect failed discarded a pending crash-backoff open** for
  the same shard, leaving it closed until the next resubscribe tick (up to 60s). The pending
  open is now cancelled only once the socket is up.
- **Docs:** `{:error, :feed_timeout}` is documented as "no answer", not "not applied": the
  request is still applied when the feed reaches it, and the streaming calls are idempotent.

## [0.3.124] - 2026-10-13

- **Security: a credentialed `Socket` given a `%URI{}` URL skipped the plaintext check** and could
  send its JWT over `ws://`. A `%URI{}` is now checked like its string, and a URL that cannot be
  inspected is refused (`{:error, :insecure_websocket_url}`) rather than assumed safe.
- **A `Socket` whose subscriber is a registered name delivered data but dropped every notice**
  and every `:link_down`, `:reconnected` and `:sequence_gap` report: those were sent to a pid
  only. They now reach a name as they reach a pid.
- **Tests:** every line the suite never executed was read and either tested, proven dead and
  removed (`Fake.cast_decimal/1`'s nil branch, `Fake.native/1`'s non-binary clause,
  `Feed.shard_changed?/3`'s nil arm, `Rest.wire_number/1`'s fallback), or kept as a commented
  defensive clause.

## [0.3.123] - 2026-10-12

- **Security: credentials never go over a plaintext socket.** `Socket.start_link/1` with
  credentials refuses a `ws://` or `http://` `:url` to a non-loopback host with
  `{:error, :insecure_websocket_url}`; a signed JWT (valid 120s) was sent in the clear.
- **Security: an `api_key` that is not valid UTF-8 is refused by name**
  (`{:error, {:invalid_credentials, :coinbase}}`). It raised `Jason.EncodeError` quoting the key
  bytes in the caller's process and its crash report.
- **A venue websocket `error` message is quoted bounded** (1,024 characters) in its notice.

## [0.3.122] - 2026-10-12

- **Docs (`usage-rules.md` checked line by line against the code):** `:ssl_options` is not a
  consumer override (`Feed` passes only `:url` to `Socket`); only a credential map that can sign
  buys the authenticated ceiling; `get_trades/2` requires `:limit` (its error shapes named); a REST
  `OrderBook` is dated by the pricebook `time`; Prime `metadata` is sent for wallet stakes only; an
  order id refusal is `{:invalid_order_id, v}`; the reconnect backoff (jittered, short sessions
  counted, ends when `Feed` stops the socket), `level2_pairs_per_socket`, the pagination, Prime and
  order-request refusal tags, and symbol upper-casing are documented.

## [0.3.121] - 2026-10-12

- **A deferred shard reconcile acted on a stale snapshot.** It carried the symbol lists computed
  when it was scheduled (up to `(shards - 1) * shard_spacing_ms` earlier), and its unsubscribe
  retry resent them too. A symbol unsubscribed in between was subscribed at the venue anyway,
  where on `level2` it held one of the 30 session slots for the life of the socket; a symbol
  wanted again was unsubscribed. Both lists are now cut to the shard's current symbols.
- **A Socket in its reconnect backoff ignored its parent stopping it.** The wait, up to 30s, was a
  bare sleep, so a socket `Feed` had retired (a reshard) or orphaned (a `Feed` restart) slept out
  the delay and dialled the venue once more. The wait now exits with the parent's reason.
- **Reconnect backoff is jittered per socket** (`Socket.jittered_delay_ms/1`: shortened by up to
  a quarter, never lengthened; an immediate first reconnect stays immediate). Every shard's
  socket, dropped together by one venue event, no longer retries on identical schedules. The
  `link_reconnect_attempt` telemetry `delay_ms` reports the delay actually waited.
- **Past the 256-fault cap, a new data-quality fault was notified on every frame.** The fault
  set now starts over with only the new fault, so each fault is notified at most once per fill.

## [0.3.120] - 2026-10-12

- Docs: every public facade function is documented in HexDocs (152 added); docs build is warning-free.

## [0.3.119] - 2026-10-12

Tick U: test-suite quality, regression review of tick T.

### Fixed

- `Fake.subscribe/2` pushed a `Quote` (and covered `:quotes`) whatever `:channels` said, so
  `channels: [:trades]` delivered a kind the real feed would not open. A kind not named is now
  not pushed. `Fake.coverage/1` reports a symbol delivering on any kind, and `update_symbols/2`
  no longer gives a trades-only or book-only symbol quote coverage.
- `Fake.subscribe/2` accepted any `:channels`, where `Feed.start_link/1` raises for an unknown
  kind or an empty list. The Fake has no start step, so it now answers
  `{:error, {:invalid_option, :channels, value}}` before pushing anything. The check is the new
  public `Feed.check_channels/1`, which both share as the one definition of a valid value.

### Tests

- The Fake's `[start, end)` fill window is pinned at both boundaries (the tick T `:start` fix
  had no test).
- `FeedCase.wait_until/1` defaults to a 5s limit (was 2s); the dead-subscriber tests wait for
  the feed's own `:DOWN` handling instead of assuming it ran before their `Feed.coverage/1`
  call, and use 5s margins on the `:DOWN` receives.
- Two near-identical tests of "a 4xx answered to an internal retry is unconfirmed" are one,
  covering 400, 409 and 422 and asserting exactly two attempts were sent.

## [0.3.118] - 2026-10-12

Tick T: regression review of tick S, docs against code, hot paths.

- **The Fake read a fills `:start` as exclusive.** The family range rule is `:start` inclusive; a
  fill stamped exactly at `:start` is now kept, as `Rest` sends the bound to the venue.

### Changed

- `Socket`: a `level2` snapshot drops zero-size levels in the same pass that files the rest by
  side (one pass over ~44,000 rows instead of two). Behaviour unchanged.

### Fixed

- `Rest.close_position/3` answered `{:ok, %Order{id: nil}}` for `success: true` with no
  readable `order_id`, which `Core.Types.Order` does not allow and `usage-rules.md` already
  said was `{:order_unconfirmed, ...}`. It is now
  `{:error, {:order_unconfirmed, client_order_id, {:missing_required_field, :order_id}}}`,
  as for `place_order/3` (DV5): the order MAY be live, and the id sent looks it up.

### Documentation

- `usage-rules.md` now states that `get_trades/2`'s `:end` is exclusive and filtered
  client-side, that a `level2` gap inside the 5-second interval gets one trailing re-issue,
  the full list of writes sent once (adds `cancel_futures_sweep/2`, `cancel_order/3`,
  `delete_portfolio/3`), that a read refuses only 400/401/403, and the required core floor
  (`~> 0.3.70`).
- Moduledocs and `@doc`s corrected to what the code does now: `Socket` (reconnect and
  coverage), `Feed` (function arities, the optionally-authenticated `level2`, the gap
  re-issue section, `:trades` kind), `Fake` (`coverage_by_kind/1` and streaming defaults),
  `Credentials`, `Prime` (idempotency key is a UUID), and `Rest` (pagination errors, 4xx on a
  write's first attempt, `get_order_book/2`'s `venue_time`, candle request errors).

## [0.3.117] - 2026-10-12

Tick S: regression review of tick R.

### Fixed

- `Rest.get_historical_prices/4` with `limit: n` sent `limit=n`, which the venue answers
  newest-first, so the forming bar took a slot and was then withheld: `limit: 1` returned `[]`
  (read as "no data"). The venue is now asked for one more (up to 350) when the forming bar is
  withheld, and `Rest.select_candles/4` keeps the newest `limit` closed bars. Which end the
  venue truncates is unmeasured here.
- A `level2` sequence gap inside the 5-second re-issue interval was dropped, leaving a book
  the gap had made unreliable until the 60-second timer. One trailing re-issue per shard is
  now scheduled for when the interval ends (`:gap_resubscribe_due`), keyed by shard so a
  replaced socket is not missed; still at most one snapshot burst per interval.

## [0.3.116] - 2026-10-12

Tick R: family market-data conventions (MD) and order-convention deviations (DV).

### Changed

- **BREAKING (MD1) `get_historical_prices/4` no longer returns the bar still forming**
  (`opened_at + width > now`). The end defaults to now, so the last element used to be a
  bar that was still moving. Pass `include_partial: true` to get it as the venue sent it
  (`Candle` has no flag marking it). A non-boolean is `{:invalid_option, :include_partial,
  v}`. REST and Fake (`Rest.select_candles/4` is shared).
- **BREAKING (MD2) `range[:start]` is inclusive and `range[:end]` exclusive on `opened_at`**,
  filtered client-side for a bound the caller passed. The venue's own treatment of the two
  bounds is unmeasured; the filter makes the rule exact whatever it does.
- **BREAKING (MD4) candles `:limit` is sent** (the spec's `limit`, default and maximum 350)
  where it used to be ignored. Zero, a negative, a non-integer or above 350 is
  `{:error, {:invalid_option, :limit, v}}`. `validate_candle_request/2` is now
  `validate_candle_request/3` (it takes the options).
- **BREAKING (MD4) `get_trades/2` sends `:since` as the ticker's `start` and `:end` as its
  `end`** (at-spec.yaml:530-541), where it sent only `limit`. A non-`DateTime` is
  `{:invalid_option, key, v}`; a limit above `int32` is `{:invalid_option, :limit, v}`. A
  `:since` read that returns `limit` rows may have a hole and is `{:error, :history_truncated}`.
  Which rows the venue keeps when more match than `limit` is unmeasured. Fake parity. (Tick
  S: `:end` is now also applied client-side, exclusive, so it holds whatever the venue does.)
- **BREAKING (MD5) the order book depth option is `:depth`**, sent as the venue's `limit`.
  `:limit` is `{:error, {:unsupported_option, :limit}}`. A bad depth is
  `{:error, {:invalid_option, :depth, v}}` (was `{:invalid_limit, v}`), and `0` is refused
  (it was allowed; whether the venue reads `limit=0` as "none" is unmeasured). REST and Fake.
- **(MD5) Book levels, REST and stream:** a snapshot level with size `0` is dropped (no
  liquidity); a price of zero or less, or a negative size, refuses the whole book on REST too
  (the stream already refused them). A delta keeps its zero (remove this price).
- **BREAKING (MD6) a traded price of zero or less refuses the item**: `get_price/2`'s quote,
  `get_trades/2` rows, candle open/high/low/close (`{:error, {:non_positive_price, field, value}}`, the family's tag),
  a streamed ticker or `market_trades` row (a `:data_quality` notice).
- **BREAKING (MD7) a streamed `Quote`'s `venue_time` is `nil`.** It was the message envelope's
  `timestamp`, which the spec defines as "Server time the message was sent"; a `Ticker` row
  carries no trade time (at-async.json), and the `snapshot` event sent at every (re)subscribe
  is not a trade at all. A missing or unreadable envelope timestamp no longer drops the
  quote. Both event types are delivered with `venue_time: nil`; the choice not to drop the
  `snapshot` event is a judgement (a quiet product would otherwise stream nothing until its
  next trade), recorded here for review. The Fake's streamed quote matches.
- **(MD9) A `:sequence_gap` on a `level2` connection re-issues that shard's subscription**
  for a fresh snapshot (`Socket` reports the gap to `Feed`, which reuses the reconnect's
  `:resubscribe_shard` step; at most once per five seconds per shard). The notice is
  unchanged apart from saying so. A frame whose sequence number is not above the last applied
  was already dropped; tests now pin it.
- **BREAKING (DV4) sizing errors are tagged tuples:** neither `:quantity` nor `:quote_size`
  is `{:missing_field, :quantity}` (market orders gave the bare `:missing_order_size`), both
  is `{:unexpected_field, :quote_size}` (was the bare `:ambiguous_order_size`).
- **BREAKING (DV5) a `success: true` placement without a readable `order_id`** is
  `{:error, {:order_unconfirmed, client_order_id, {:missing_required_field, :order_id}}}`
  (was `{:ok, %Order{id: nil}}`). `close_position/3` keeps its `id: nil` answer.
- **BREAKING (DV6) every 4xx answered to the first attempt of a write is `{:refused, _}`**
  (409, 415, 422 and the rest; only 400/401/403/404 were). They were
  `{:order_unconfirmed, ...}` / `{:write_unconfirmed, ...}`. A venue 429 on the first attempt
  is a plain `{:error, _}` (was unconfirmed). A 4xx or 429 on an internal retry stays
  unconfirmed. Prime writes keep their own classification.
- **BREAKING (DV7) the page-bound errors are `{:error, :history_truncated}`**:
  `:too_many_product_pages`, `:too_many_account_pages`, `:too_many_fill_pages` and
  `:too_many_order_pages` are gone.
- **(DV9) `subscribe([])` and `update_symbols([])` schedule no alias-map fetch**: nothing
  wanted, nothing fetched. The first call that names a symbol still starts it.
- **(DV10) A GTD order's `end_time` is checked with the time in force**, before sizing and
  every price field (`{:missing_field, :end_time}` / `{:invalid_end_time, v}`).
- **BREAKING (DV2) an absent order `:symbol` is `{:invalid_symbol, nil}`** (was
  `{:missing_field, :symbol}`), the same tag as a blank or non-text one.

## [0.3.115] - 2026-10-12

### Changed

- **Limit orders (GTC, GTD, FOK) accept `:quote_size`** as the market leaves do, since all
  three spec leaves carry it: exactly one of `:quantity` / `:quote_size` (both is
  `:ambiguous_order_size`, neither `{:missing_field, :quantity}`), sent as `quote_size`, and
  the returned `Order.quantity` is `nil`. `:quote_size` on a stop-limit order stays
  `{:unexpected_field, :quote_size}`. `place_order/3`, `preview_order/3` and the Fake.
- **`post_only: false` on a leaf without that field means absent**: accepted and not sent.
  `post_only: true` there stays `{:unexpected_field, :post_only}`.
- **A futures position row with exactly zero `number_of_contracts` is skipped** (flat or
  closed). A negative or unreadable count and a side other than LONG/SHORT still refuse the
  whole reply. Was `{:invalid_position_quantity, "0"}`.
- **Writes sent once force `retry_attempts: 1`** (`Keyword.put`, was `put_new`): a caller's
  `retry_attempts: 3` no longer turns a transfer, sweep, commit, portfolio create/delete,
  order cancel or edit into several sends.
- The `place_order/3` `@doc` and usage-rules now list the checks in the order the code runs
  them (sizing, unexpected fields, price fields, leaf requirements, `end_time` / `post_only`,
  then `client_order_id`, margin fields, credentials).

### Fixed

- **A 4xx answered to an internal retry of `place_order/3` or `close_position/3` is
  `{:error, {:order_unconfirmed, client_order_id, reason}}`, not `{:refused, _}`** (family
  convention W2, which `Prime`'s staking writes already followed). The first attempt may have
  been placed (it was a 5xx or a timeout), so "the venue refused" was false. A 4xx on the
  first attempt stays a refusal; the signer count decides which attempt it was.

## [0.3.114] - 2026-10-12

### Fixed

- **BREAKING: `{:invalid_symbols, v}` carries the caller's whole argument** from `subscribe`,
  `unsubscribe` and `update_symbols` (facade, `Feed` and Fake): `["BTC-USD", "  "]` comes
  back as given. It was only the bad elements (`["  "]`, capped at five).

Family non-order write conventions (tick Q: W1 unconfirmed writes, W3 results, W4 amounts,
W5 return types, W6 fakes, W7 reads), in `Rest`, `Prime` and `Fake` alike. Nothing here was
run against the live venue; the portfolio parameter's behaviour for CDP keys is unmeasured.

- **BREAKING: an unconfirmed non-order write is `{:error, {:write_unconfirmed, key, reason}}`.**
  `transfer_internal/4`, `schedule_futures_sweep/2`, `cancel_futures_sweep/2`,
  `commit_conversion/2`, `create_account/1`, `rename_account/3`, `delete_portfolio/3`,
  `set_intraday_margin_setting/3` and the Prime writes `stake/3`, `unstake/3` and
  `claim_rewards/4`. Old -> new: a transport error or `5xx` after the send was a bare
  `{:error, {:exchange_error, :coinbase, _}}`; a `2xx` that is not an object was
  `{:error, :unexpected_response_shape}`; a conversion commit the venue accepted but whose
  trade had no id or an unknown status was `{:error, {:missing_required_field, :id}}` /
  `{:error, {:unknown_conversion_status, _}}`; a created portfolio with no uuid was
  `{:error, {:missing_required_field, :id}}`; Prime's `unwrap/1` dropped the generated
  idempotency key on a final failure. `key` is what was sent: the Prime `idempotency_key`
  (generated ones included), the trade id for a commit, the portfolio uuid for a delete,
  `nil` where the venue gives the call no key. A venue `400`/`401`/`403`/`404` stays
  `{:refused, _}`, except a Prime `4xx` that answers one of the call's own internal retries
  (W2), which is unconfirmed because the earlier attempt may have been accepted. Validation,
  credentials, our own rate limiter refusing before any send and signing failures stay plain
  `{:error, _}`; the signer is counted (as `place_order/3` counts it) wherever a call retries,
  so a limiter refusal of a retry after a sent attempt is unconfirmed. `Types.Conversion`
  enforces a non-nil `:id` and `:status`, so a commit with neither cannot return a struct
  with `nil`s (W3); it is `write_unconfirmed` keyed by the trade id.
- **BREAKING: `stake/3` and `unstake/3` return a `Core.Types.StakingTransaction`** (Core's
  callback type) in the real path and the Fake, not Prime's raw map (`"currency"`,
  `"portfolio_id"`, `"scope"`, `"settled"` keys are gone from the Fake's answer). `id` is
  Prime's `transaction_id`; an unstake carries `amount_remaining` equal to the requested
  amount. A `2xx` with no `transaction_id` is `write_unconfirmed` with the key. The `Prime`
  functions still return the raw maps.
- **BREAKING: a wallet-scoped `stake/3` / `unstake/3` verifies the asset against the wallet.**
  The wallet-scoped bodies carry no currency, so the `asset` argument was ignored: naming
  `"ETH"` for a wallet holding `SOL` staked the SOL. The package now reads
  `GET /portfolios/{pid}/wallets/{wid}` (`Wallet.symbol`) first: mismatch is
  `{:error, {:wallet_asset_mismatch, asked, held}}`, an unreadable symbol is
  `{:error, {:wallet_asset_unverified, :unexpected_response_shape}}`, and a failed read is
  returned as it came; nothing is written. One extra signed `GET` per wallet-scoped write.
  The asset is also validated in the wallet scope now (`{:invalid_asset, v}`; it was only
  validated for the portfolio scope).
- **Fake staking parity (W6).** `Fake.stake/3` and `Fake.unstake/3` share
  `Prime.validate_write/3` with the real path, so they now refuse a non-UUID or `""`
  `idempotency_key`, a non-map `:extra` and an amount beyond the 64-place exponent bound,
  as Prime does. Each placement has a unique id (a reused key answers with the original).
- **BREAKING: `transfer_internal/4` with the same portfolio on both sides is
  `{:error, {:invalid_transfer, :same_account}}`** (it was sent), in `Rest` and the Fake. The
  facade's `Keyword.merge(request_opts, opts)` (the third argument wins on a repeated key) is
  now documented on `DpExchange.Coinbase.transfer_internal/4`.
- **BREAKING: `portfolio:` is honoured by `get_balances/2`, `get_accounts/2`, `get_orders/2`
  and `get_trade_history/2`**, sent as the spec's `retail_portfolio_id` (deprecated, "only
  applicable for legacy keys"; at-spec.yaml accounts, orders/historical/batch and fills).
  It used to be ignored. A blank or non-string value is `{:invalid_option, :portfolio, v}`;
  `get_accounts(uuid:, portfolio:)` and the futures reads (`get_positions/1`,
  `list_futures_positions/1`, `get_futures_position/2`, which have no such parameter) are
  `{:error, {:unsupported_option, :portfolio}}`. The Fake scopes by it (another portfolio
  holds nothing).
- **BREAKING: `get_positions/1` refuses a position row it cannot read as a whole
  `Types.Position`.** An UNKNOWN (or any other than `LONG`/`SHORT`) side is
  `{:error, {:unknown_position_side, v}}` and an absent, unreadable, zero or negative
  `number_of_contracts` is `{:error, {:invalid_position_quantity, v}}`; they were reported
  with `side: nil` / `quantity: nil`, which the type forbids. `list_futures_positions/1` is
  unchanged.
- Tests: `non_order_writes_test.exs`; additions in `prime_staking_test.exs`,
  `portfolios_test.exs`, `convert_test.exs`, `money_surface_test.exs` and `futures_test.exs`;
  `spec_examples_test.exs` answers the wallet read.

## [0.3.113] - 2026-10-12

### Fixed

Family trading conventions (tick P) applied to orders, in `Rest` and `Fake` alike.

- **BREAKING: an unconfirmed write is `{:error, {:order_unconfirmed, client_order_id, reason}}`.**
  `place_order/3`, `close_position/3` and `replace_order/4`. Old -> new: retries exhausted
  returned a bare `{:error, "Request failed..."}` and the generated `client_order_id` was lost;
  a `2xx` that is not a map or has no `success` returned `{:error, :unexpected_response_shape}`
  with no id; a `DUPLICATE_CLIENT_ORDER_ID` answer (after an internal retry, the earlier
  attempt may have been placed) returned `{:refused, {:order_rejected, ...}}`. The id is the one
  actually sent, generated ones included; `replace_order/4` carries `nil`. Validation,
  credentials, our own rate limiter and signing failures stay plain `{:error, _}` when nothing
  was sent; a venue `400`/`401`/`403`/`404` stays `{:refused, _}`. The signer is counted per
  attempt, so a limiter refusal of an internal retry after an earlier attempt was sent (say a
  5xx) is `{:order_unconfirmed, ...}`, not plain.
- **BREAKING: `:order_type` and `:time_in_force` are required.** Old: absent type defaulted to
  `:limit`, absent tif to `:gtc` (and a market order with no tif was refused for a tif never
  named). New: `{:error, {:missing_field, :order_type | :time_in_force}}`; an unknown type is
  `{:unsupported_order_type, type}`. A GTD order without `:end_time` is `{:missing_field,
  :end_time}` (an `end_time` that is neither text nor a `DateTime` is `{:invalid_end_time, v}`).
- **BREAKING: a field the type does not use is `{:error, {:unexpected_field, key}}`.** Old:
  `:price` / `:stop_price` on a market order, `:stop_price` or `:quote_size` on a limit order,
  and `:post_only` / `:stop_direction` on market were silently dropped; `post_only` / `end_time`
  on a leaf without them were `{:unsupported_order_field, key, {type, tif}}`.
- **BREAKING: order validation tags and order.** `{:missing_limit_price}` / `:missing_stop_price`
  are `{:missing_field, :price | :stop_price}`; `{:invalid_order_amount, field, v}` is
  `{:invalid_quantity | :invalid_quote_size | :invalid_price | :invalid_stop_price, v}` (a
  close's `:size` is `{:invalid_quantity, v}`); **floats are refused** (they had been accepted
  via `Decimal.from_float/1`); a blank `client_order_id` is refused (`"  "` was sent). Checks run
  as request-is-a-map, unknown keys, symbol, side, type, time-in-force/pair, quantity, prices,
  `client_order_id`, remaining optional fields, credentials, wire; credentials are now checked
  explicitly before the wire by `place_order/3`, `preview_order/3`, `close_position/3` and
  `replace_order/4`.
- **BREAKING: floats are refused on the other money amounts that share the order parser**:
  `schedule_futures_sweep/2` `:usd_amount` (`{:invalid_amount, 150.0}`; pass a `Decimal`,
  integer or numeric string), a close's `:size` and `:leverage`. Fail closed: a float has lost
  digits before it arrives.
- **Every `Rest.validate_id/2` id (payment method, portfolio, trade, product, account uuid)
  is refused when blank after trimming**, `Fake` included (`Fake.get_payment_method("  ")`
  returned `:ok`). `Rest.validate_order_request/2` is removed; `Rest.order_plan/2` is the one
  validator and has callers in `Rest` and `Fake`.
- **BREAKING: `{:invalid_order_id, v}`** replaces `{:invalid_id, :order_id, v}` on `get_order/3`,
  `cancel_order/3`, `replace_order/4` and `preview_replace/4`; an id blank after trimming is
  refused (`"  "` was sent percent-encoded).
- **BREAKING: a 404 on anything but a symbol is `{:refused, :not_found}`.** `{:refused,
  :not_listed}` stays for the symbol reads (price, candles, trades, book, top of book, product,
  symbols, futures position). Orders, accounts, payment methods, portfolios, conversions and
  the rest used to say `:not_listed`.
- **BREAKING: a transport failure keeps Core's tag.** `{:error, {:exchange_error, :coinbase,
  message}}`; `classify/1` used to strip it to the bare message string.
- **BREAKING: `{:edit_accepted_refetch_failed, order_id, reason}` is
  `{:replace_accepted_unread, order_id, reason}`.**
- **A comment in `Capabilities` said the endpoint had no post-only flag** while `Rest` sends
  `post_only` on the limit GTC/GTD leaves; corrected. (`post_only` is a per-order flag, not an
  order type, so `supported_order_types` is unchanged.)
- **Fake: shares the real validator** (`Rest.order_plan/2`, which now also checks
  `client_order_id`); returns the side as the atom (`"buy"` was echoed raw); a re-sent
  caller-supplied `client_order_id` returns the original order instead of a second one; an
  unknown order or conversion or account is `{:refused, :not_found}`.

## [0.3.112] - 2026-10-11

### Fixed

- **A whitespace-only symbol passed `Rest.validate_symbol/1`.** The market-data reads (and
  `place_order/3`, `close_position/3`) accepted `" "` and built `/products/%20/ticker`;
  `Feed.check_symbols/1` already refused it. Blank after trimming is now
  `{:error, {:invalid_symbol, value}}` on every one of them, and in `Fake`.

## [0.3.111] - 2026-10-11

### Fixed

Found by a cross-venue consistency audit against the family conventions.

- **BREAKING: `unsubscribe/2` and `update_symbols/2` validated symbols only inside the feed.**
  With no feed running, `unsubscribe(nil)` answered `:ok` and `update_symbols(nil)` answered
  `{:error, :feed_not_started}`, where `subscribe(nil)` refused. All three now answer
  `{:error, {:invalid_symbols, value}}` in the caller, before `:feed_not_started`.
- **BREAKING: a whitespace-only symbol (`[" "]`) was accepted** by `subscribe/2`,
  `unsubscribe/2` and `update_symbols/2` (the check was only `!= ""`). It is now
  `{:error, {:invalid_symbols, [" "]}}`. An improper list is refused the same way instead of
  raising in `canonical_case/1`.
- **BREAKING: a blank `api_key` signed a token with `kid: ""`, and a blank `api_secret`
  answered `{:unsupported_key_size, 0}`.** Blank or whitespace-only is now
  `{:error, {:missing_credentials, :coinbase}}`; a value padded with whitespace is
  `{:error, {:invalid_credentials, :coinbase}}` (never trimmed, never echoed). One check,
  `Auth.check_credentials/1`, serves `Auth.jwt/2`, `Rest.validate_credentials/1`, the Fake
  and the supervisor's ceiling choice (a blank key no longer buys the authenticated ceiling).
- **Fake: `subscribe_notices/1` sent a `:link_up` on registration** the real feed does not
  send. It now registers and sends nothing.
- **Fake: delivery to a `to:` atom naming no process raised `ArgumentError`.** It is skipped,
  as `Core.Fanout` skips it.
- **Fake: `coverage_by_kind/1` always carried a `:quotes` key**, empty or not. Empty kinds
  are omitted, as the real feed omits them.
- **Fake: `get_price/2` ignored `credentials:`** where the real call signs with a given
  credential. It now refuses a malformed one with the real validator
  (`Rest.validate_optional_credentials/1`), and `get_top_of_book/2` refuses a blank
  `api_secret` through the shared check.
- `Feed.start_link/1` now wraps raw credentials (`Credentials.wrap_opt/1`, idempotent), so
  the OTP init argument never prints them. Conventions 11 (verified TLS on
  `ssl_options: nil`, `socket.ex`) and 12 (`Supervisor`) were already in place.

## [0.3.110] - 2026-10-11

### Fixed

Found by reading the load, security and leftovers paths of `lib/`.

- **A venue that repeated a pagination cursor was walked to the page bound.** A page offering
  back the cursor it was fetched with is the same page again; `get_balances/2`,
  `get_accounts/2`, `get_orders/2`, `get_trade_history/2` and the product catalogue behind
  `get_symbols/1`, `get_market_overview/1`, `list_instruments/1` and `get_alias_map/1` made
  fifty identical requests before answering `too_many_*_pages`. They now answer
  `{:error, :pagination_cursor_repeated}` on the second request. The four page-bound tests
  now send a new cursor each time, so they still reach the bound.
- **A 4xx `message` was copied into `{:refused, {:venue_error, status, message}}` whole.**
  It is cut at 2,048 characters, as the unexpected-status text already was.
- **The socket quoted venue values into notices unbounded.** `inspect/1` of an unexpected
  `market_trades` event or the first unreadable book row ran over the whole value (a `level2`
  frame is hundreds of kilobytes) before `report_quality/5` cut the result to 120 characters,
  once per malformed frame; `{:invalid_decimal, field, value}` and
  `{:unparseable_venue_timestamp, value}` carried the whole value into `details.reason`. All
  are cut at the source (120 characters, `inspect` limit 20).
- **`:out_of_order` notices were one per late frame.** They go through the unbounded notice
  path, and a late message interleaved with in-order ones never reached the re-base
  threshold, so every notice subscriber got one per late frame at the frame rate. At most one
  a second per connection now; `details.suppressed` counts the withheld ones. The messages are
  still ignored every time.
- **A shard crash notice and several `Feed` log lines carried the exit reason whole.** A
  crashed socket exits with its stacktrace, and a failed function clause lists its arguments
  there: the venue frame and the socket's state. `details.reason` and the message of the
  `:link_down` crash notice, and the reasons quoted into the subscribe, unsubscribe and
  alias-catalogue log lines and notices, are bounded (`limit: 50`, `printable_limit: 1_024`).
- **`DpExchange.Coinbase.Supervisor.start_link/1` stored a raw `:credentials` map.** Only
  `DpExchange.Coinbase.child_spec/1` wrapped it, so starting `DpExchange.Coinbase.Supervisor`
  directly left the key pair in the supervisor's state and in the `Start Call:` line of its
  `Feed` child, which OTP prints when it crashes. It wraps (idempotently) in `start_link/1`
  and `init/1`.
- **`ssl_options: nil` turned certificate verification off for the socket.** `websockex`
  reads `nil` as "none" and falls back to `verify_none`; `Socket.connection_opts/1` only
  supplied the verified defaults when the key was absent. `nil` is now treated as absent. The
  verified defaults had no test; they do now.

Left as it is, deliberately: a `Rest` call made with a raw credentials map that raises in
the caller's own process can still print it in that caller's crash report, since the map is the
caller's. `DpExchange.Coinbase.Credentials.wrap/1` is public for a caller that wants it.

## [0.3.109] - 2026-10-11

### Fixed

- **A `:to` that is not a pid or a registered name crashed the shared `Feed`.**
  `Feed.subscribe/3` and `Feed.subscribe_notices/2` stored any term, and `Core.Fanout.resolve/1`
  only has pid and atom clauses, so a string, an integer, `{:global, _}` or `{:via, _, _}`
  raised `FunctionClauseError` inside the feed on the first delivery; the restart dropped every
  consumer. Both now answer `{:error, {:invalid_subscriber, to}}` in the caller, recording
  nothing; `subscribe/3` checks symbols first. `subscribe_notices/2`'s spec widens from `:ok`.
  `DpExchange.Coinbase.Fake` refuses the same way, in the same order, and now also refuses a
  bad symbol list in `subscribe/2`, `unsubscribe/2` and `update_symbols/2` as the feed does.
- **`coverage/1` and `coverage_by_kind/1` raised for a `{:global, _}` or `{:via, _, _}` feed.**
  The facade's liveness check had only atom and pid clauses; any other server reference is
  now resolved with `GenServer.whereis/1`.

- **A market-data read with a symbol that names no product raised.** `get_price/2`,
  `get_top_of_book/2`, `get_historical_prices/4`, `get_order_book/2`, `get_trades/2`,
  `quantization/1` and `Rest.get_product/2` passed the symbol to
  `SymbolFormat.to_exchange_symbol/1`, which has no clause for `nil`, an atom or a number
  (`FunctionClauseError` in the caller), and built `/products//ticker` for `""`. All now answer
  `{:error, {:invalid_symbol, value}}` before anything is built, after the timeframe and
  limit checks that already ran first. `Fake` refuses identically (it answered
  `{:refused, :not_listed}`), and `Fake.quantization/1` now upper-cases like the real path.
- **A caller-supplied term JSON cannot encode raised on a write.** `trade_incentive_metadata`
  on `quote_conversion/5`, and `opts[:extra]`, `:metadata` and `:body` on the Prime staking
  writes, went to `Jason.encode!/1` after validation and raised `Protocol.UndefinedError`
  (a tuple, a pid). They answer `{:error, :unencodable_body}` now, with nothing sent.

- **`Fake` diverged from the real path in three places.** `Fake.get_orders/2` raised
  `FunctionClauseError` for `status: [:open, :pending]` (a list is the union, as at the venue);
  `Fake.stake/3` and `Fake.unstake/3` accepted a portfolio or wallet id the real path refuses
  with `{:invalid_portfolio_id, _}` / `{:invalid_wallet_id, _}` (new `Prime.validate_scope/2`,
  shared), and raised on a non-string asset in wallet scope, where the real path sends none.

### Changed

- **`DpExchange.Coinbase.Feed.start_link/1` and `DpExchange.Coinbase.Supervisor.start_link/1`
  carry a `@doc`.** Both were public with a
  `@spec` and no documentation. No behaviour change.
- **Tests that wait on a spawned process or timer now wait at least 5_000 ms.** Several
  `assert_receive`s on the feed, socket and alias-catalogue task (1_000 / 2_000 / 500 ms)
  and `FeedCase.wait_until/3`'s 2_000 ms default are raised; a wait only costs time when the
  condition is not met. No behaviour change.

## [0.3.108] - 2026-10-11

### Fixed

- **An order the venue calls `STOP` read back with `order_type: nil`.** The spec's `OrderType`
  enum (`at-spec.yaml`) names `STOP` ("becomes a market order when triggered") and Core's
  `Order.order_type` has `:stop`, but the reader only knew `MARKET`, `LIMIT` and
  `STOP_LIMIT`. `STOP` is now `:stop`; `BRACKET`, `TWAP`, `ROLL_*`, `LIQUIDATION` and
  `SCALED` have no Core atom and stay `nil`.
- **A socket disconnect reason went whole into the `:link_down` notice and the telemetry
  `reason`.** A refused upgrade carries the venue's response inside the reason, so a large
  body was copied to every notice subscriber and telemetry handler. Both are quoted bounded
  now (`limit: 50`, `printable_limit: 1_024`); a short reason prints as before.

## [0.3.107] - 2026-10-11

### Fixed

- **Error text quotes a venue body bounded.** An unexpected HTTP status put `inspect(body)`
  into `{:exchange_error, :coinbase, _}`, and a socket `error` frame with a non-string
  message put `inspect(frame)` into a notice, so a CDN error page or an oversized frame
  became the message. Both are quoted bounded now (`limit: 50`, `printable_limit` 2_048
  and 1_024), as Core does.

Found by reading the private surface of `rest.ex`, `prime.ex` and `fake.ex` against
`docs/reference/coinbase/openapi/at-spec.yaml` and `prime-spec.yaml`.

- **Seven calls raised `FunctionClauseError` in the caller's process for a non-string id.**
  `get_payment_method/3`, `get_portfolio_breakdown/3`, `delete_portfolio/3`,
  `rename_portfolio/4`, `commit_conversion/3`, `get_conversion/3` and `get_futures_position/3`
  guarded on `is_binary/1` with no fallback. All now answer
  `{:error, {:invalid_id, name, value}}` through the public `Rest.validate_id/2`, which the
  fake shares (it also now refuses `""`/`nil` order ids on `get_order/3`, `cancel_order/3`,
  `replace_order/4` and `preview_replace/4`, as the real calls do).
- **Enum filters went to the venue as given, or raised in the query encoder.** `get_fees/2`
  and `get_trade_volume/2` (`:product_type`, `:contract_expiry_type`, `:product_venue`),
  `list_portfolios/1` (`:portfolio_type`) and `get_current_margin_window/2`
  (`:margin_profile_type`) are checked against the spec's enums:
  `{:error, {:invalid_option, key, value}}`. `get_portfolio_breakdown/3`'s `:currency` must be
  a non-empty string. The fake runs the same checks.
- **`get_balances/2` / `get_accounts/2` sent any `:limit`.** A map raised
  `Protocol.UndefinedError`; `0`, `-1` or `100000` went out unmeasured. The spec's "max 250"
  now bounds it: an integer in `1..250` or `{:error, {:invalid_limit, v}}`.
- **`get_trade_history/2` forwarded `:order_id`, `:start` and `:end` unchecked.** A map in any
  of them raised; a string bound or an inverted window went out unmeasured. `:order_id` is a
  string or list of strings, `:start`/`:end` are `DateTimes` with `:start` before `:end`
  (`{:invalid_order_id, v}`, `{:invalid_time, :start | :end, v}`,
  `{:invalid_range, start: s, end: e}`); the fake runs the same check
  (`Rest.validate_fill_filters/1`).
- **`quote_conversion/5` sent `null` for a missing account; `transfer_internal/4` sent `null`
  for a missing asset.** Both are now refused (`{:invalid_id, :from | :to, v}`,
  `{:invalid_asset, v}`), and an empty `from`/`to` (conversion commit and read, transfer) or
  an empty portfolio name (`create_portfolio/2`, `rename_portfolio/4`) is refused like a
  missing one. The fake used to accept an unchecked amount and asset on both; it now calls
  `Rest.validate_conversion_quote/3` and `Rest.validate_transfer/3`.
- **The fake's conversion quote always issued the id `convert-1`**, so a second quote
  overwrote a first that had been committed. Ids are now per quote.
- **The fake's `close_position/3` checked nothing but the credential.** A `nil` symbol, an
  empty `client_order_id` or a zero `size` were "closed". It runs
  `Rest.validate_close_request/2`, the check `Rest.close_position/3` runs.
- **`schedule_futures_sweep/2` and `cancel_futures_sweep/2` returned `{:ok, _}` for a `200`
  carrying `success: false`.** Both response schemas are one `success` boolean, and a decline
  on a call that moves funds read as a green light. It is now `{:refused, :sweep_not_scheduled}`
  / `{:refused, :sweep_not_cancelled}`. A body that does not carry `success` is passed through
  as before; the spec has no example of one and what a real success looks like beyond
  `success: true` is unmeasured.
- **A refused order edit reported the unset edit reason over a stated preview reason.**
  `EditOrderError` carries `edit_failure_reason` and `preview_failure_reason`, each with an
  `UNKNOWN_*` zero value; `{:refused, {:edit_rejected, reason}}` now carries the first one
  that is set (the edit reason when neither is).
- **`Prime.query_transaction_validators/3` forwarded any list as `transaction_ids`.** The spec
  allows at most 100 string ids; anything else is
  `{:error, {:invalid_transaction_ids, ids}}` and nothing is signed.

### Documentation

- `usage-rules.md` told you to narrow a truncated `get_orders/2` by "a date range"; that call
  sends no date option. Corrected, `:limit` is stated as a page size rather than a cap, and
  the new refusals are listed.
- `Rest.get_trade_history/2`'s doc now says `:limit` is the venue's page size and the walk
  follows the cursor past it; whether the venue withholds the cursor at `limit` was not
  measured.

## [0.3.106] - 2026-10-11

### Fixed

Found by reading `socket.ex`, `feed.ex`, `auth.ex`, `rest.ex`'s market-data readers and the
committed AsyncAPI/OpenAPI specs.

- **A shard whose socket crashed on every attempt was reopened in a tight loop.**
  `Feed.isolate_crashed_shard/5` rescheduled the open at delay 0 every time, so a socket that
  died as soon as the venue's next frame arrived cost a connect, a subscribe, a crash and a
  `:link_down` notice per round trip, with no backoff on that path. The first crash still
  reopens at once; a crash within five minutes of the previous one waits 1s, then 2s, 4s, up
  to 60s (`Feed.crash_reopen_delay/3`, state `shard_crashes`, dropped with the shard).
- **`get_historical_prices/4` raised on a malformed window.** A `range` that was not a keyword
  list, or a `:start`/`:end` that was not a `DateTime`, reached `DateTime.diff/3` and raised
  `FunctionClauseError` in the caller's process (an explicit `end: nil` did the same). It is
  now `{:error, {:invalid_range, _}}`; `nil` is an absent bound.
- **`get_order_book/2` stringified its options and sent them as given.** `limit: %{}` raised
  `Protocol.UndefinedError` in the caller's process and `limit: -1` or
  `aggregation_price_increment: "abc"` went to the venue. `:limit` must now be an integer in
  `0..int32` (`{:invalid_limit, v}`) and `:aggregation_price_increment` a finite positive
  number (`{:invalid_aggregation_price_increment, v}`), sent in plain notation. The fake runs
  the same check (`Rest.validate_book_options/1`) before it consults its symbol list.

### Changed

- **A `level2` snapshot parses each distinct `event_time` once.** `Socket.latest_event_time/1`
  ran `DateTime.from_iso8601/1` on every one of a snapshot's ~44,000 rows inside the socket
  process; rows share a handful of stamps. The distinct strings are collected first. The
  result (the newest readable stamp, unreadable ones skipped) is unchanged.

## [0.3.105] - 2026-10-11

### Fixed

Found by reading the order, edit, sweep, fill, Prime and user-channel code against
`docs/reference/coinbase/openapi/at-spec.yaml` and `prime-spec.yaml`.

- **Unknown order request keys were dropped without a word.** Every key of a `place_order/3`
  or `preview_order/3` request is now read or refused by name:
  `{:error, {:unsupported_order_field, key}}` for `reduce_only` (not in the schema),
  `attached_order_configuration`, `prediction_metadata`, `equity_order_metadata`,
  `cost_basis_method` (in the schema, not built here) and any other key. `retail_portfolio_id`,
  `preview_id` (place only) and `sor_preference` are sent when valid
  (`{:error, {:invalid_order_field, key, value}}` otherwise). Every key Core's conformance
  request sends is accepted. `Rest.validate_order_request/2` takes `:place | :preview`.
- **The fake did not apply `get_orders/2` / `get_trade_history/2` filter refusals.** It now
  calls `Rest.validate_order_filters/1` and `Rest.validate_fill_filters/1` (public, the same
  functions `Rest` runs) before the credential, and a `:symbol` list narrows instead of
  raising.
- **`Prime` accepted any non-empty string as an `idempotency_key`.** The spec says uuid; a
  caller key (`:idempotency_key`, or inside a `claim_rewards/4` body) must be the canonical
  8-4-4-4-12 hex form, otherwise `{:error, {:invalid_idempotency_key, value}}`. Generated keys
  are v4 UUIDs and already satisfy it.
- **A scheduled futures sweep took any `:usd_amount`.** The documented default for a missing
  amount is to sweep every available excess dollar, and `""`, `"abc"`, `0` and negatives were
  sent as given, so what the venue did with them was unmeasured on a call that moves the lot.
  Only an absent amount means "all"; a present one must be finite and positive
  (`{:error, {:invalid_amount, value}}`) and is sent in plain notation.
- **`leverage` and `margin_type` on an order were dropped without a word.** `NewOrderRequest`
  and `OrderPreviewRequest` carry both; `place_order/3` and `preview_order/3` ignored the
  request's `:leverage` and `:margin_type`, so an order asked at 5x isolated was placed at the
  venue's default 1.0 cross. They are now sent when named and refused when not in the schema
  (`{:invalid_leverage, v}`, `{:invalid_margin_type, v}`). Unmeasured against the live venue.
- **An absurdly scaled amount was admitted.** `%Decimal{coef: 1, exp: 999_999_999}` (or the
  float `1.0e300`) passed the finite/positive check on order prices and sizes, edits,
  `quote_conversion/5`, `transfer_internal/4` and every `Prime` stake, and was then rendered in
  plain notation: a billion-character string built in the caller's process. The 64-place bound
  already applied to parsed strings now applies to every amount that is sent.
- **A request that was not a map raised.** `place_order/3`, `preview_order/3` and
  `validate_order_request/1` with `nil` or a keyword list raised `BadMapError`;
  `replace_order/4`, `preview_replace/4` and `validate_order_edit/1` the same for `changes`.
  They answer `{:error, {:invalid_order_request, v}}` and `{:error, {:invalid_order_changes, v}}`.
- **Order and fill filters raised or were sent unchecked.** `get_orders/2` and
  `get_trade_history/2` called `SymbolFormat` on a non-string `:symbol` (`FunctionClauseError`),
  accepted `""` and `[]` as a filter, and sent a `:limit` of `0`, `-5` or `"x"`; they now answer
  `{:error, {:invalid_symbol, v}}` and `{:error, {:invalid_limit, v}}`. A `:symbol` list works
  on fills as it already did on orders. `trade_types: "FILL"` raised after every page had been
  fetched; it is `{:error, {:invalid_trade_types, v}}` before the first.
- **`Prime` raised on an `extra` that was not a map, and on a claim body whose `inputs` was
  not.** Both now answer `{:error, {:invalid_extra, v}}` / `{:error, {:invalid_inputs, v}}`
  before anything is signed.
- **An unsubscribed channel raised one notice per frame.** `Socket` reported `candles`,
  `user`, `ticker_batch`, `status` and `futures_balance_summary` with a `:data_quality` notice
  on every frame the venue pushed. It is once per channel per connection, through the set
  that already de-duplicates decode faults.

## [0.3.104] - 2026-10-11

### Fixed

- **A finite number with an absurd exponent was admitted as a price.** `"1e999999999"` passed
  the NaN/Infinity guard in `Socket` and `Rest`, and `Decimal.compare/2` (run on every
  snapshot's sort) then builds `10 ** 999_999_999`, a ~415 MB integer, inside the socket or
  caller process. A decimal whose exponent is beyond 64 places either side of the point is now
  unreadable, as NaN is. The bound is a judgement, not a venue measurement.
- **`get_top_of_book/2` read a quoted-but-unreadable level as an empty side.** A first bid or
  ask whose price or size was `""`, NaN, missing or not a map became `nil`, which the contract
  reads as "nobody quotes this side". It is now `{:error, :unexpected_response_shape}`, as
  `get_order_book/2` already answered the same level. An absent or empty side stays `nil`.
- **A dated future was labelled perpetual.** `list_instruments/1` mapped `product_type`
  `FUTURE` to `:perp` whatever the contract. It now passes
  `future_product_details.contract_expiry_type` (spec: `EXPIRING | PERPETUAL |
  UNKNOWN_CONTRACT_EXPIRY_TYPE`) to `Instrument.instrument_from/2`: PERPETUAL is `:perp`,
  EXPIRING is `:future`, a FUTURE with no details or an unknown type is `:unknown`. Needs the
  Core release that adds `instrument_from/2` (`mix deps.update dp_exchange_core`).
- **The fake's tape and top of book diverged from `Rest`.** `Fake.get_trades/2` returned
  the newest print first (`Rest` sorts oldest first), ignored `limit` beyond presence, and
  accepted `0`, `-1` and `"5"` (`Rest`: `{:error, {:invalid_limit, v}}`). It now matches all
  three. `Fake.get_top_of_book/2` answered `nil` sizes, which reads as "nobody quotes"; it
  carries sizes, as the endpoint does. `Fake.get_order_book/2` raised on a non-integer
  `limit`; it answers `{:error, {:invalid_limit, v}}`. Its symbol lookups upper-case the
  caller's spelling as `Rest` does, so `btc-usd` is found; `BTC/USD` is unlisted in both.
- **A source returning neither `{:ok, map}` nor `{:error, _}` crashed `Feed`.** The alias
  catalogue fetch now treats it as a permanent failure,
  `{:invalid_alias_map_result, other}`, through the existing error path.

## [0.3.103] - 2026-10-11

### Fixed

- **`get_top_of_book/2` answered the first pricebook in the response, whatever its product.**
  It took `hd(pricebooks)` without comparing its `product_id` with the product asked for,
  so a response carrying another product's book was reported as the requested one's quote.
  The matching book is now selected by `product_id`; when none matches the answer is
  `{:error, {:product_not_in_response, product_id}}`.
- **The fake's `replace_order/4` and `close_position/3` returned ids nothing could read back.**
  `close_position/3` always answered `fake-close-1`, which `get_order/3` and `cancel_order/3`
  called unknown; `replace_order/4` answered success for any id, remembering the edit only if
  the order had already been stored, so an edit of the canned order read back unedited and an
  edit of an id never issued returned an order no read could find. `close_position/3` now
  mints a new id per call and remembers the order (per process, open), and `replace_order/4`
  always remembers the edited order under its own id, so `get_order/3` and `cancel_order/3`
  answer both. `replace_order/4` on an id the fake never issued is now `{:refused,
  :not_listed}`, the venue's 404 on the read-back. (`place_orders/3` is declared absent here
  and stays `not_supported`.)
- **A caller's id could rewrite the request path.** `get_payment_method/3`,
  `commit_conversion/3`, `get_conversion/3` and `get_futures_position/3` interpolated the id
  raw, so `"a/b?c"` named another resource and `""` turned `/payment_methods/{id}` into the
  list endpoint, both under a JWT minted for the path as built. The id is now an escaped
  segment (`.` and `..` included, in every route that escapes one) and an empty id is
  `{:error, {:invalid_id, name, id}}` before any request.
- **Empty portfolio uuids, product symbols and listing walks.** `get_portfolio_breakdown/3`,
  `rename_portfolio/4` and `delete_portfolio/3` with `""` addressed `/portfolios/` (the list;
  for delete, a request naming no portfolio): now `{:error, {:invalid_id, :portfolio_uuid,
  ""}}`. Product symbols in `get_price/2`, `get_trades/2`, `get_product/2` and the candles
  path are escaped as segments. The product catalogue walk (`get_symbols/1`,
  `get_market_overview/1`, `list_instruments/1`, `get_alias_map/1`) answered a first page as
  the whole catalogue when `pagination.has_next` was true with no `next_cursor`; it is now
  `{:error, :pagination_cursor_missing}`, as `/accounts` and `/orders` already were.
- **Money amounts and enums on writes were passed through unchecked.** `quote_conversion/5`
  and `transfer_internal/4` raised on a float or string amount and sent zero, negative, NaN
  or infinite ones; now `{:error, {:invalid_amount, amount}}`. `set_intraday_margin_setting/3`
  refuses a value outside the spec's three (`{:error, {:invalid_margin_setting, value}}`),
  `place_order/3` refuses a `stop_direction` outside `STOP_DIRECTION_STOP_UP|DOWN` and a
  non-boolean `post_only`, and `get_orders/2` refuses a `:status` outside
  `OrderExecutionStatus` (`{:error, {:invalid_status, value}}`). The venue's handling of
  those values is unmeasured, so none is sent.
- **Reads that answered a question not asked.** `get_historical_prices/4` with `start` at or
  after `end` is `{:error, {:invalid_range, start: _, end: _}}` instead of being sent (see
  `usage-rules.md`). `get_trades/2` with a `:limit` that is not a positive integer is
  `{:error, {:invalid_limit, limit}}`.
- **A negative price or quantity in a `level2` row was a level.** `Socket` accepted any
  parsable number, so `"price_level": "-1"` or `"new_quantity": "-5"` stood in a snapshot or
  delta. A row with a non-positive price or a negative quantity is now unreadable, and the
  event is refused whole with one `:data_quality` notice, as for any unreadable row. A zero
  quantity (the venue's "removed") is unchanged.
- **`Prime.claim_rewards/4` crashed or sent an unusable idempotency key from `opts[:body]`.**
  A non-map body raised in the caller's process; a body carrying `"idempotency_key": ""` or
  `nil` was kept, and the venue returns the first response for a repeated key. An
  atom-keyed `:idempotency_key` was sent beside a generated string one. The body must be a
  map (`{:error, {:invalid_body, body}}`), its key a non-empty string
  (`{:error, {:invalid_idempotency_key, key}}`), and keys are sent as strings.

## [0.3.102] - 2026-10-11

### Fixed

- **The fake read back and cancelled a canned order, not the one that was placed.**
  `place_order/3` issued `fake-order-1` for every placement, `get_order/3` returned a BTC-USD
  buy for it whatever had been placed, and `cancel_order/3` left every later read `:open`.
  `place_order/3` now issues a new id per order and remembers the order (per process);
  `get_order/3`, `get_orders/2` and `replace_order/4` answer from it with its own symbol,
  side, type, size and price, and `cancel_order/3` marks it cancelled, so the next read says
  so and a second cancel is refused. An id the fake never issued is still the venue's 404
  (`{:refused, :not_listed}`) on a read and `UNKNOWN_CANCEL_ORDER` on a cancel. The canned
  `fake-order-1` still answers before anything is placed.
- **A deferred shard open no longer depends on the plan forgetting it.** `Feed`'s placement
  planned from `state.shards` alone, so a pending open (a crashed shard's reopen, or a boot
  open that had not fired) was invisible to the next plan. Its symbols were re-placed into
  other shards' gaps and under a fresh overflow index while the pending open still fired under
  its old index with its old symbols: the same symbols scheduled to open twice, or sitting in a
  gap nothing reconciled, until the next explicit call. Placement now counts a pending open as
  a shard, so an index is stable until its shard is empty. The `:resubscribe` tick also
  reconciles an open shard whose gap the plan filled and cancels a pending open the plan no
  longer has. A deferred open intersects its symbols with what is wanted when it fires, and a
  crashed shard reopens only on its still-wanted symbols, and not at all if none remain.

- **The fake issued portfolio and preview ids in a shape the venue never produces.**
  `list_portfolios/1`, `create_account/1`, `get_roles/1` and `preview_order/3` answered
  `pf-1`, `pf-2`, `pf-new` and `fake-preview-1`; the spec's portfolio `uuid` and
  `preview_id` are UUIDs (`docs/reference/coinbase/openapi/at-spec.yaml`), so a consumer
  validating a portfolio uuid passed against the venue and failed against the fake. They
  are now fixed UUIDs, and `get_roles/1` reports the portfolio `list_portfolios/1` lists
  first. The order and conversion ids (`fake-order-1`, `convert-1`) are unchanged: the spec
  documents them as opaque strings and `Rest` accepts any non-empty one, so place, get and
  cancel already round-tripped.

## [0.3.101] - 2026-10-11

### Fixed

Found by reading the socket, feed, Prime and signing code against
`docs/reference/coinbase/openapi/at-async.json` and `prime-spec.yaml`.

- **A second `subscribe/2` or `update_symbols/2` inside the boot stagger opened shards on
  stale symbols.** Each `reshard/1` scheduled an `:open_shard` for every key still waiting,
  and nothing replaced an earlier one. The older fired first and opened the shard on the
  symbols it was scheduled with; the newer one, carrying the current symbols, then found the
  shard present and was dropped. A symbol added in that window was never subscribed (the
  60-second re-issue sends the recorded, stale list), and one removed in it was subscribed
  and held a `level2` slot. `Feed` now keeps one pending open per shard key
  (`state.pending_opens`): scheduling another replaces and cancels the earlier timer, a copy
  already in the mailbox is ignored by its `ref`, and a plan that no longer has the key
  cancels it. `retry_missing_shards/1` leaves a key alone while its open is pending.
- **One bad symbol in a `subscribe/2`, `unsubscribe/2` or `update_symbols/2` list wiped every
  caller's subscription.** `SymbolFormat.to_exchange_symbol/1` has no clause for a
  non-binary, so `subscribe(["BTC-USD", :eth])` or `update_symbols(nil)` raised inside the
  shared `Feed`'s `handle_call/3`; the supervisor restarted it from its static options and
  every symbol every caller had subscribed was gone. The three calls now take a list of
  non-empty strings and answer `{:error, {:invalid_symbols, invalid}}` otherwise, before any
  state moves.
- **A `:sequence_gap` notice named symbols the consumer does not hold.** `details.symbols`
  carried the venue's ids, and the venue renames aliased products (112 of the first 114 USDC
  ones), so a consumer that subscribed `XLM-USDC` was told to re-read `XLM-USD`. `Feed` now
  resolves them through the alias catalogue the way it resolves a delivered frame, and leaves
  out a symbol that is no longer wanted.
- **One refused `level2` event raised one `:data_quality` notice per unreadable row.** A
  snapshot is ~44,000 rows at `BTC-USD`'s measured size and an unreadable row is usually a
  fact about the venue's format (a side this package does not know, a `null` quantity), true
  of every row, so a single refused snapshot sent notice subscribers tens of thousands of
  notices through the one fan-out path that is never bounded. It is now one notice per event,
  naming the first unreadable row, with `details.bad_rows` counting them. The event is still
  refused whole.
- **A fault on every frame raised a notice on every frame.** A ticker with no timestamp or a
  trade with a null size fails each frame that carries it, and `ticker` alone is several
  frames a second per product, so notice subscribers got an identical `:data_quality` notice
  per frame for as long as the fault lasted. Each fault (channel, product, kind of reason) is
  now reported once per connection; the frames are still dropped every time. A reconnect
  reports a fault that is still present again, and the remembered set is capped at 256.
- **A frame that was not JSON copied itself into the notice.** `report_quality/4` put the
  `Jason.DecodeError` struct, which holds the entire payload in `:data`, into `details.reason`
  and into the message through `inspect/1`. `details.reason` is now the decoder's own message
  (the byte and its position).
- **`Prime` signed and sent any value as a portfolio or wallet id.** `nil` interpolated to
  `""` and reached `/portfolios//staking/initiate`; the facade's wallet scope was chosen by
  `wallet_id != nil`, so `""` reached `/wallets//`; `"x/../y"` or `"x?a=1"` named another path
  from the one the function promises. A portfolio or wallet id must be a string of letters,
  digits, `_` and `-`, otherwise `{:error, {:invalid_portfolio_id, value}}` or
  `{:error, {:invalid_wallet_id, value}}` and nothing is signed or sent.
- **`Prime` accepted `idempotency_key: ""`.** `"" || generate()` is `""`, and the venue
  answers a repeated key with the first response, so every later stake or unstake sent with it
  came back `{:ok, _}` as a copy of the first. A given key must be a non-empty string, otherwise
  `{:error, {:invalid_idempotency_key, value}}`.
- **`Prime`'s `opts[:extra]` could replace the amount it had just validated.** It was merged
  over `amount`, `currency_symbol`, `idempotency_key` and `transaction_ids`, so
  `extra: %{"amount" => "1000"}` sent 1000 after `valid_amount/1` had checked 1. It is merged
  under them now, with atom keys spelled as strings so a merge can replace what it names.
- **A PEM `api_secret` was reported as `:invalid_base64`.** The error sent the reader to check
  an encoding that was fine; the key type is what `Auth.jwt/2` does not sign with. It answers
  `{:error, :unsupported_key_format}`. Nothing is converted.

### Changed

- **`usage-rules.md` gave the resubscribe floor as `(shards - 1) * 5_000ms + 5_000ms`** and
  said the 60s default was extended past thirteen shards. The code reads `shard_spacing_ms`,
  which defaults to `1_000`, so it is extended from 57 shards. The same stale
  figure was in a comment in `feed.ex`. Both are corrected.
- **Tests that could not fail.** The `subscription messages` tests in `socket_test.exs`
  asserted on a `rebuild/3` that copied `Socket`'s own `cond`, so deleting the JWT from
  `level2`, or attaching one to `ticker`, left them green; they call
  `Socket.subscription_frame/3` now, and a new one pins what `subscribe/4` puts on the wire.
  The feed test titled "a credential-less feed still gets ticker only" asserted `["ticker"]`
  against behaviour its own code comment says was removed, and passed only because the `level2`
  shard is deferred behind the `ticker` one; it now waits for and asserts both.

## [0.3.100] - 2026-10-11

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.99] - 2026-10-11

### Fixed

Found by reading the order, cancel, edit, order-history, fill, account and portfolio code
against `docs/reference/coinbase/openapi/at-spec.yaml`.

- **`has_next: true` with no cursor returned the first page as the whole list.**
  `get_balances/2`, `get_accounts/2` and `get_orders/2` stopped at page one and answered
  `{:ok, page_one}`: every row real, the rest silently missing. It is now
  `{:error, :pagination_cursor_missing}`. (An existing test pinned the old behaviour; it
  now pins the error.)
- **`proof_token_required: true` on an empty page read as "no orders" / "no fills".** The
  spec says the data is withheld pending an EU SCA proof token. `get_orders/2` and
  `get_trade_history/2` answer `{:refused, :proof_token_required}` for such a page.
- **A fill with no `trade_type` was dropped without a word** by the `FILL`-only filter
  (`nil` is in no list), leaving a hole in the history. It is now
  `{:error, {:missing_required_field, :trade_type}}`; a stated, unwanted type is still
  excluded as documented.
- **Money fields were stringified, not validated.** `place_order/3`, `preview_order/3`,
  `replace_order/4`, `preview_replace/4` and `close_position/3` sent a float such as
  `1.0e-8` as `"1.0e-8"`, and sent `"abc"`, `""`, `0` and negative amounts for the venue to
  reject. `:quantity`, `:quote_size`, `:price`, `:stop_price` (and `size`) are now parsed to
  a finite, positive `Decimal`, always sent in plain notation, and refused locally with
  `{:error, {:invalid_order_amount, field, value}}`.
- **An edit with `price: nil` or `quantity: nil` counted as "given"** and sent `""`. It is
  now `{:error, :missing_required_edit_field}` (or `:no_order_changes` when both are nil).
- **`side` was upcased and sent whatever it was** (`:hold` went out as `"HOLD"`). Only
  `:buy` / `:sell` (or those strings) are accepted; anything else is
  `{:error, {:invalid_side, value}}`. The placed `Order` always carries the atom.
- **`client_order_id: ""` was sent** as the venue's idempotency key (`"" || generate()`
  kept the empty string). A supplied id must be a non-empty string, on `place_order/3` and
  `close_position/3`; otherwise `{:error, {:invalid_client_order_id, value}}`.
- **`success: true` with no `success_response` was `{:error, :unexpected_response_shape}`**
  on `place_order/3` and `close_position/3`, telling a caller nothing was placed when
  `success` is the only field the spec requires. It is accepted with `id: nil`, as an
  unreadable `success_response` already was; an `order_id` that is not a non-empty string
  is `nil` rather than carried as whatever it was.
- **An order naming no `order_id` was returned** by `get_order/3` / `get_orders/2` with
  `id: nil`, untrackable inside a list that looks complete. It is now
  `{:error, {:missing_required_field, :order_id}}`.
- **Caller ids were interpolated into URL paths raw.** An order, account or portfolio id
  such as `"../portfolios"` addressed another resource, and `""` / `nil` addressed the
  collection endpoints. Ids are percent-encoded, and `get_order/3`, `cancel_order/3`,
  `replace_order/4`, `preview_replace/4` and `get_accounts/2` (`opts[:uuid]`) refuse an id
  that is not a non-empty string with `{:error, {:invalid_id, field, value}}` before
  anything is sent.
- `place_order/3`'s returned `Order` now echoes `stop_price`, and its `@doc` records that a
  retry may come back refused with `DUPLICATE_CLIENT_ORDER_ID` for an order that was placed.

## [0.3.98] - 2026-10-10

### Fixed

- **`capabilities().measured_at` was older than the measurements `measured_against` cites.**
  It read `2026-09-08` while `measured_against` records the 2026-09-09 documentation search
  and the 2026-10-02 live observation of the `:trades` stream. It now reads `2026-10-02`,
  the latest measurement the field describes.
- **Documentation said things the code no longer does.** The README advertised only
  `quotes, order book` as streamed kinds (`:trades` is declared and opt-in) and told
  consumers to pin `~> 0.2.0`, which cannot resolve any 0.3.x release. `usage-rules.md`
  named `commit_conversion/3` and `create_portfolio/2` as facade calls (the facade exposes
  `commit_conversion/2` and `create_account/1`), cited a `subscribe/3` that is not a facade
  call, and gave `dp_exchange_core ~> 0.2.1` as the requirement (it is `~> 0.3.50`).
  `coverage_by_kind/1`'s `@doc` omitted that a `Trade` counts as `:trades`.

## [0.3.97] - 2026-10-10

### Fixed

- **`get_orders/2` raised on a list of statuses or symbols.** The spec declares
  `order_status` and `product_ids` as `explode: true` arrays, but `URI.encode_query/1`
  raises `ArgumentError` on a list value, so `status: [:open, :pending]` crashed in the
  caller's process. Lists are now sent as repeated keys. Its doc now also states that
  `:limit` is the venue's page size, not a cap on the walked result.

- **`get_portfolio_breakdown/3` returned any object as the breakdown, and `get_accounts/2`
  with `:uuid` returned `[nil]`.** A reply without a `breakdown` object (`{}`, an error body,
  `"breakdown": null`) came back `{:ok, body}` — an empty portfolio, or an error read as one
  — where the schema always carries `breakdown`; it is now
  `{:error, :unexpected_response_shape}`. A single-account reply whose `account` was `null`
  or not an object came back `{:ok, [nil]}`; it is now the same error.
- **`get_order/3` and `get_orders/2` never read an order's prices.** `price` and
  `stop_price` were left `nil` on every order read back, though the venue echoes the
  `limit_price` and `stop_price` it placed in the `order_configuration` leaf (the one the
  quantity is already read from). A limit order placed at 40000 read back as having no price,
  while `place_order/3`'s own return and the fake carried one. A market leaf still has none.
- **The fake accepted what the real path refuses.** It checked no credential at all, so a
  consumer that forgot its credentials saw green tests and a production
  `{:error, {:missing_credentials, :coinbase}}`. Every private fake call now refuses `nil`,
  `%{}` and a map that cannot sign, after the same local argument checks, in the same order,
  as the real function. The checks are `Rest`'s own, now public and documented
  (`validate_credentials/1`, `validate_order_request/1`, `validate_order_edit/1`,
  `validate_candle_request/2`, `convert_accounts/1`, `transfer_portfolios/1`,
  `required_name/1`), not a second copy: an order with no symbol raised `KeyError`, a limit
  order with no price was "placed", `get_top_of_book/2` treated `%{}` as a credential, and
  `get_historical_prices/4` answered `:not_listed` for an unlisted symbol where the real path
  first refuses the timeframe or window.
- **The fake gave answers the real package cannot.** An unknown order or account was
  `{:refused, :not_found}`; the venue's 404 is `{:refused, :not_listed}`. `get_orders/2` and
  `get_trade_history/2` ignored their filters (`:status`, `:symbol`, `:order_id`, `:start`,
  `:end`), handing a BTC-USD fill to a caller asking for ETH-USD's. `replace_order/4` read
  back the original size, not the edited one. A placed or previewed order carried the
  caller's raw value rather than the Decimal the real return carries. `get_order_book/2` with
  `limit: 0` returned two levels (a descending `1..0`).

## [0.3.96] - 2026-10-10

### Fixed

- **The JWT was the older Coinbase Cloud shape, not the claim set Coinbase documents.** It
  sent `iss: "coinbase-cloud"`, an `aud: ["retail_rest_api_proxy"]`, and its REST scope as a
  `uris` list. Coinbase's "API Key Authentication" samples (read 2026-10-10) build
  `iss: "cdp"`, no `aud`, and one `uri` string, so a REST token named its scope under a key
  the documented builder never writes. The token is now that documented set. Recorded in
  `docs/reference/coinbase/jwt-auth.md`; documentation-derived, not yet probed with a live
  key. `Auth.jwt/2`'s option is now `uri:` (a string), replacing `uris:` (a list).
- **A socket that connected and dropped at once reconnected with no delay, forever.**
  websockex restarts its attempt count at 1 after every successful connect, so a venue that
  accepted the upgrade and dropped the socket a second later was reconnected at delay 0 each
  time — the reconnect storm the backoff exists to prevent. A session that did not stay up
  30 seconds now counts toward the backoff, as in `dp_exchange_webull`; a stable session's
  drop still reconnects at once.
- **`credentials: %{}` became a credential made of `nil`s.** `Credentials.wrap/1`
  struct-ified an empty map, so through `child_spec/1` the "no credentials" paths did not
  fire: `level2` was refused `{:missing_credentials, :coinbase}` on every subscribe instead of
  going out without a JWT, and the limiter took the authenticated ceiling because a struct's
  `map_size/1` is never zero. `wrap(%{})` is now `nil`, and the supervisor grants the higher
  ceiling only to a pair `Auth.jwt/2` could sign with.
- **`Prime.claim_rewards/4` raised or sent a bad `opts[:amount]`.** A float or integer raised
  in `Decimal.to_string/2`; zero, negative and NaN went to the venue. A present amount is now
  refused `{:error, {:invalid_amount, _}}` like every other Prime write.
- **Docs.** `DpExchange.Coinbase.query_transaction_validators/3` documented `opts[:query]`,
  which nothing reads; it takes `opts[:transaction_ids]` and `opts[:extra]`. The
  `capabilities/0` `measured_against` text had a spliced, self-contradicting sentence about
  the REST ceilings.

## [0.3.95] - 2026-10-10

### Fixed

- **A staggered `:resubscribe_shard` undid an unsubscribe.** It carried the shard's symbols
  as read when the tick scheduled it, up to `position * shard_spacing_ms` earlier. An
  `unsubscribe/2` in between was re-subscribed at the venue and never released, and
  `coverage/1` reported it. Membership and stranded releases are now read from state when
  the message fires, and a gone or replaced shard is skipped.
- **Alias attribution lost every source but one.** `Rest.get_alias_map/1` was single-valued
  while the venue's `alias_to` is a list. Values are now sorted lists, and `Feed` delivers a
  frame to every wanted member. A map of single strings from an injected
  `:alias_map_source` still works.
- **`credentials: nil` on a private endpoint sent an anonymous request.** It now answers
  `{:error, {:missing_credentials, :coinbase}}` locally, as `%{}` did. Only `/market/…` paths
  and the public `/time` go out unsigned.
- **`credentials: %{}` broke public market-data calls.** `Supervisor` counted it as none,
  `Rest` path selection as a credential. `Rest` now treats `%{}` as `nil`.
- **`cancel_order/3` raised `CaseClauseError`** on a row with `success: false` and no
  `failure_reason`, or a non-boolean `success`. It answers
  `{:error, :unexpected_response_shape}`.
- **`replace_order/4` reported an applied edit as failed** when the read-back failed. It
  answers `{:error, {:edit_accepted_refetch_failed, order_id, reason}}`.
- **`get_trade_history/2` reported a possibly-quote size as base.** A fill with
  `size_in_quote: true` fails with `{:error, {:unsupported_fill_size_unit, :quote}}`.

### Changed

- `Rest.get_alias_map/1` returns `%{String.t() => [String.t()]}`, not a single string per key.

## [0.3.94] - 2026-10-10

### Fixed

- **`Fake` conversions were stateless.** Any id committed, and read back `:settled`, so a
  consumer's test could commit a conversion it never quoted. An id the fake did not quote is
  now `{:refused, :not_listed}`, the venue's 404. A quoted one reads back `:quoted` until it
  is committed.
- **`Fake.subscribe/2` consumed failures queued for `get_price/2`**, because it built its
  push through the injected `get_price/2`. It now builds the push directly.
- **`Fake` pushed nothing for `:order_book`.** It now pushes an `OrderBook` snapshot, as
  the level2 channel opens with one, and reports it under `coverage_by_kind/1`.
- **`Fake.update_symbols/2` counted an added symbol as covered with nothing pushed.** It now
  pushes for each symbol it adds.

## [0.3.93] - 2026-10-10

### Fixed

- **A level2 row whose side was neither `bid` nor `offer` was filed as an ask.** It is now
  an unreadable row.
- **A level2 event with an unreadable row was delivered without that row.** A snapshot came
  out as a book with a level silently missing, and a delta left a stale level standing. The
  whole event is now refused, after each bad row is reported through `:data_quality`.
- **A `:sequence_gap` notice named no symbols.** It now lists every symbol the connection
  delivers in `details.symbols`. The venue numbers per connection, so which product lost the
  message cannot be known.
- **`cancel_order/3`, `delete_portfolio/3` and `cancel_futures_sweep/2` were retried.** If
  one took effect and its answer was lost, the retry came back as "not there", a refusal for
  something the call had done. Each is now sent once, as other writes already are.
- **A cancelled conversion (`TRADE_STATUS_CANCELED`) was reported `:expired`.** It is now
  `:cancelled`, which `dp_exchange_core` 0.3.60 adds.
- **Prime staking writes raised on a `nil` asset or a non-Decimal amount.** They now return
  `{:error, {:invalid_asset, _}}` or `{:error, {:invalid_amount, _}}`. A zero, negative, NaN
  or infinite amount is also refused before anything is sent.
- **`Fake.stake/3` and `Fake.unstake/3` succeeded without Prime credentials**, which the real
  facade refuses. They now run the facade's checks. `Fake.transfer_internal/4` no longer
  echoes a `funds` field that `MovePortfolioFundsResponse` does not have.
- **The Prime staking docs said no idempotency key is generated.** One is, once per call.

## [0.3.92] - 2026-10-10

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.91] - 2026-10-10

### Fixed

- **`place_order/3` and `preview_order/3` raised `KeyError` for a missing `:symbol`, `:side`
  or (on a non-market order) `:quantity`.** Each is now `{:error, {:missing_field, key}}`.
- **A placed order echoed the caller's raw quantity and price** (a string, a float) rather than
  the Decimals `Order` declares. A `success: true` body with an unreadable id stays
  `{:ok, %Order{id: nil}}`, deliberately: the order is live, and an error would invite a retry
  that places a second one.
- **An unfilled order reported the venue's `average_filled_price` of `"0"` as a price.** It is
  now `nil` until something has filled.

## [0.3.90] - 2026-10-10

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.89] - 2026-10-10

### Fixed

- **The alias catalogue was read once and never again.** A product listed after the first
  subscribe was in no map, so every frame the venue delivered for it under its alias was dropped
  as unwanted. A fetch that gave up left aliasing off until restart. The catalogue is now
  re-read hourly (`:alias_map_refresh_ms`), including after giving up. A refresh that fails
  keeps the map already loaded, and the degraded notice fires once per outage.
- **`get_order_book/2` raised on a `""` price and skipped a row missing `price` or `size`.**
  Any unreadable level now refuses the book with `{:error, :unexpected_response_shape}`.
- **Every venue `error` frame that was not "too many" became `:credentials_rejected`.** A bad
  product id on the public `ticker` channel told the host to rotate a key. Only an
  authentication failure is `:credentials_rejected` now, and anything else is `:degraded`. A
  non-string `message` no longer crashes the socket.
- **A market order with both `quantity` and `quote_size` sent `quantity` and dropped the
  other.** It is now `{:error, :ambiguous_order_size}`.
- **`market_trades` prints were delivered newest first within a frame**, so the last print a
  consumer saw was the oldest, and the stream disagreed with `get_trades/2`. They are now
  delivered oldest first, by the trade's own time, using a stable sort.
- **One added symbol reshuffled every shard.** Shards were the wanted set chunked by position.
  Placement is now sticky: a shard keeps the symbols it carries, new symbols fill gaps, and
  only the overflow opens new shards.
- **`Prime` classified a refusal by matching `(404)` anywhere in the message.** A 5xx whose
  body quoted it came back as a permanent `{:refused, _}`. The match is now anchored to the
  message Core builds.
- Two tests that could not fail now assert what they name. One slept and checked
  `Process.alive?`, and now traces the feed's own `:resubscribe` ticks. The other checked only
  the granularity, and now checks the default 300-bar window.

### Documentation

- `Rest`'s moduledoc said the authenticated candles path still 401s. Since 2026-09-01 a
  credentialed caller reads it, and the July incident is now recorded as history. That path
  has not been probed since.
- `usage-rules.md` and a `Socket` comment listed `streamable` without `:trades`.

## [0.3.88] - 2026-10-08

### Fixed

- **`list_instruments/1` no longer marks a product `:tradable` when it is online but not
  trading** (issue #5). It read `status` alone. Coinbase also flags `cancel_only`,
  `trading_disabled`, `is_disabled` and `view_only`. On 2026-10-08, WHUF-USD and WHUF-USDC
  were `online` and `cancel_only`, so a consumer collected them and they never ticked. Any
  of those flags now gives `:unknown`, which is how `dp_exchange_webull` reports its
  liquidate-only rows, and the product returns to `:tradable` when the venue clears the
  flag. `limit_only` and `post_only` still trade, so they stay `:tradable`.
- **BRL is a declared quote, and there is one list of quotes** (issue #4). USDC-BRL has
  been listed since at least 2026-08-19. The quote list existed twice, in
  `capabilities/0` and in `SymbolFormat`, and the two had drifted: INR, AUD, CAD and SGD
  were declared but not split on. `SymbolFormat.quotes/0` is now the only list, and
  `capabilities/0` declares from it.

## [0.3.87] - 2026-10-05

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.86] - 2026-10-03

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.85] - 2026-10-02

### Fixed

- **Requires dp_exchange_core `~> 0.3.50`**, the first release whose `Quote` has the
  `volume_window` field this package now sets. The old floor admitted core releases
  without it, and a consumer resolving one would fail to compile. Locks 0.3.51, which also
  stops a blocking request being metered twice: a feed pacing itself with
  `rate_limit_blocking: true` had been running at half its declared ceiling.

## [0.3.84] - 2026-10-02

### Changed

- **Every `Quote` that carries a volume now says which quantity it is**, in
  `volume_window` (dp_exchange_core 0.3.50, dp-exchange-core issue #42). The stream's
  `volume_24_h` is `:rolling_24h`: a trailing day, which no interval's volume can be derived
  from. A consumer summed it into candles and read a pair's average volume about 1000× too
  high. `get_price/2`'s volume is the latest trade's size, so `:print`. For per-interval
  volume, use the new `:trades` stream.

### Added

- **A streamable `:trades` kind** (issue #3). `capabilities().streamable` now includes
  `:trades`. Start the feed with `channels: [:quotes, :order_book, :trades]` and it also
  subscribes each symbol to the public `market_trades` channel, delivering every print as a
  `Core.Types.Trade`. The default is unchanged (`[:quotes, :order_book]`), and
  `Fake.subscribe/2` takes the same `channels:`.
  - `side` is the **taker's**. The venue documents `MarketTrade.side` as "The maker's side of
    the trade." (the REST tape says the same, and `get_trades/2` already flips it), so a
    venue `BUY` is delivered as `:sell`.
  - **The venue's opening `snapshot` of recent history is not delivered.** It repeats on every
    subscribe and reconnect and would double count a consumer that sums quantities. Only
    `update` events are delivered, so **prints made during a reconnect gap are lost**;
    `get_trades/2` is the way to repair one.
  - An unreadable trade raises a `:data_quality` notice and is not delivered.
  - Observed live against the public endpoint on 2026-10-02 (BTC-USD, about 10 s): the frame
    shape, the snapshot-then-update order, and the side direction. **Not measured:** how many
    products one `market_trades` session accepts. It shares `ticker`'s 100-per-socket shards.

### Changed

- `market_trades` frames are no longer reported as "received an unsubscribed channel": the
  channel is now subscribed when `:trades` is asked for.

## [0.3.83] - 2026-10-01

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.82] - 2026-09-30

### Fixed

- **A dropped frame's `:data_quality` notice says what was dropped and why**
  (dp-exchange-core issue #41). It carried only `details.payload`, usually the product id,
  and no `message`, and every caller discarded the reason. A host logged
  `data_quality: (no message) %{payload: "CT-USD"}` about thirty times a day and could not
  tell a bad venue frame from a decoder gap. It now carries a readable `message` and
  `details.channel` (`:ticker`, `:level2` or `:frame` for unparseable JSON) and
  `details.reason`, beside the unchanged `payload`.

## [0.3.81] - 2026-09-29

### Added

- Spec-example tests drive every REST operation, Prime staking call and WebSocket channel
  this package uses with the vendor's own documented examples (or schema-built instances,
  each cited), and check requests against the documented parameters. Fixtures live under
  `test/fixtures/spec_examples/` with a README citing each source line.

## [0.3.80] - 2026-09-29

### Fixed

- A frame on the `ticker_batch`, `status` or `futures_balance_summary` channel, none of which
  this package subscribes to, now raises a `:data_quality` notice like the other unrequested
  channels. They fell through and were dropped with no notice.

## [0.3.79] - 2026-09-29

### Fixed

Checked against the vendor's Advanced Trade and Prime specs, fetched 2026-09-29 and now
committed under `docs/reference/coinbase/openapi/`.

- **Prime wallet staking dropped the caller's amount.** `stake_wallet/6` and
  `unstake_wallet/6` sent a flat body; the endpoint reads the amount from `inputs.amount` and,
  without it, stakes or unstakes the maximum available. The body is now the documented
  `{idempotency_key, inputs}`.
- Prime portfolio staking sends `currency_symbol`, the required field; it sent `currency`.
  `preview_unstake_wallet/6` sends only `{amount}`. `claim_rewards/4` sends the required
  `idempotency_key` and `inputs.amount`, and now retries because the key makes that safe.
  `query_transaction_validators/3` requires `:transaction_ids`.
- Conversions read their fee from `total_fee`; it was always `nil`.
- `replace_order/4` and `preview_replace/4` require both price and size, as the endpoint does
  (`{:error, :missing_required_edit_field}`).
- `post_only` is a JSON boolean, `end_time` is RFC 3339, and neither is sent on an order
  leaf whose schema does not define it. Stop-limit orders accept and send `stop_direction`.
- **The trade tape's side was inverted.** `get_trades/2` reported the venue's maker side as
  the taker's. It now reports the taker side, as `Types.Trade` defines it.
- `get_trades/2` requires `:limit`, which the endpoint requires; `get_price/2` sends
  `limit=1`.
- `EDIT_QUEUED` is `:open`. Order `fee_currency` is `nil`; the schema has no such field.
  `price_increment` comes from the product's `price_increment`, not `quote_increment`.
- The product catalogue asks for SPOT explicitly and follows its cursor, bounded. The docs now
  say SPOT rather than "every product".
- Order rejections read `new_order_failure_reason`, `message` and `error_details`, and edits
  `preview_failure_reason`, before the deprecated `error`.
- Level-2 books and deltas are dated by each update's `event_time`, the engine time, rather
  than the envelope's send time.
- `level2` streams without credentials; the vendor documents its token as optional.

## [0.3.78] - 2026-09-29

### Fixed

- `get_trade_volume/2` refuses a `volume_breakdown` that is an object rather than a list. It
  was wrapped into a one-row breakdown with the account totals merged in, a band the venue
  never listed. An absent breakdown is still empty.

## [0.3.77] - 2026-09-29

### Fixed

- `get_order_book/2` refuses a reply whose `bids` or `asks` is missing or not a list, with
  `{:error, :unexpected_response_shape}`. Such a side read as `[]`, so the reply became a
  book in which nobody bids or offers, carrying a real timestamp. An empty list is still an
  empty side.
- Locked `dp_exchange_core` 0.3.48.

## [0.3.76] - 2026-09-29

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.75] - 2026-09-29

### Fixed

- A retried request is signed again. `Core.HttpClient` retries a timeout or a 5xx, and every
  retry carried the first attempt's credentials: a JWT whose 120-second `exp` the default
  retry budget (about 127 seconds) can outrun, and a Prime `X-CB-ACCESS-TIMESTAMP` that aged
  with every attempt. Either was refused as a credential failure. Headers are now a function
  `Core.HttpClient` calls per attempt. Orders stay safe to retry through `client_order_id`,
  Prime staking writes through their idempotency key. Requires `dp_exchange_core` 0.3.46.

## [0.3.74] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.73] - 2026-09-28

### Fixed

- **The fake upper-cases subscribed symbols, as the real facade has since the previous
  release.** `Fake.subscribe/2`, `unsubscribe/2` and `update_symbols/2` took symbols exactly
  as given. So a `btc-usd` subscription delivered nothing against the fake while the real
  package delivered `BTC-USD`, and a consumer's tier-1 tests certified silence where the
  venue delivers.

## [0.3.72] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.71] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.70] - 2026-09-28

### Fixed

- **A lower-case symbol subscribes under its canonical form again.** `subscribe/2`,
  `unsubscribe/2` and `update_symbols/2` now upper-case their symbols. The previous release
  made `Feed` drop a payload for a symbol it does not want. The venue delivers the
  canonical upper-case symbol, so a `btc-usd` subscription received nothing, where before
  it had received data. Measured 2026-09-28: `update_symbols(["btc-usd"])`, then a
  `BTC-USD` quote, and `coverage/1` was `%{}`. Case is the only difference normalised.

## [0.3.69] - 2026-09-28

### Fixed

- **A frame arriving after `unsubscribe/2` is no longer delivered or counted.** A venue
  keeps sending for a moment after an unsubscribe. Those frames used to reach the
  subscribers who had just asked to stop, and they re-entered delivery tracking, which
  `unsubscribe/2` had just pruned. A streaming route has no staleness window, so one late
  frame left `coverage/1` answering `:stream` for an unsubscribed symbol indefinitely.
  `Feed` now drops a payload whose symbol it no longer wants.
  On this venue that applies once the alias catalogue has loaded. Until then, an
  unmatched frame is still delivered under the venue's own id, because it may be a wanted
  symbol the venue renamed.

## [0.3.68] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.67] - 2026-09-28

### Added

- **`config :dp_exchange_coinbase, websocket_url: ...` overrides the endpoint a socket dials
  when no `:url` is passed.** The default is still the venue. It exists because this
  package's tier-1 test suite had been opening live connections to the venue on every run
  (measured 2026-09-27), from tests that never meant to reach it. `config/test.exs` now
  points it at loopback, and the suite opens no connection off the machine. It also works
  for a proxy. See `DpExchange.Coinbase.Socket`.

## [0.3.66] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.65] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.64] - 2026-09-28

### Changed

- **`decimal` may now resolve to 3.x** (`~> 2.0 or ~> 3.0`), alongside `dp_exchange_core`
  0.3.41, which widened the same way. Decimal 3.0 makes the mitigations for
  CVE-2026-32686 the default, so an input such as `1e1000000000` is rejected rather than
  materialised. This package's full suite, its REST mutation fuzz and its socket frame
  fuzz were run on 3.1.1 first, with numbers of more than 34 digits added to the fuzz
  values, since 3.x refuses to parse those. All pass with no raise and no hang.

## [0.3.63] - 2026-09-27

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.62] - 2026-09-27

### Fixed

- **A streaming facade call answers instead of exiting the caller's process.**
  `subscribe/2`, `unsubscribe/2`, `update_symbols/2`, `subscribe_notices/1`, `coverage/1`
  and `coverage_by_kind/1` called into `Feed` with a bare `GenServer.call/3`, which exits
  the caller when no `Feed` is running (`:noproc`) or when one is too busy to answer in
  its call budget (`:timeout`). Every one of these callbacks is specified to return a
  value. Measured 2026-09-27: with no Feed started, four of them exited :noproc here. They now answer `{:error, :feed_not_started}` (`:ok` for `unsubscribe/2`),
  `{:error, :feed_timeout}`, or `{:error, {:feed_exited, reason}}`, and the coverage calls
  answer an empty map.

## [0.3.61] - 2026-09-27

### Security

- **A failed frame send no longer logs or returns the frame, which can carry a signed JWT.**
  `send_frame/3` exits with `{reason, {module, :call, [pid, frame]}}`. `FrameSender`
  logged that whole tuple and returned it as `{:error, {:send_exit, reason}}`. So a socket
  that died while an authenticated `level2` or `user` subscribe was in flight put the
  subscribe frame, and the live JWT inside it, into the logs and into the error the caller
  reports. Only the inner reason is kept now: `{:send_exit, :noproc}`.

## [0.3.60] - 2026-09-27

### Security

- **The WebSocket now verifies the venue's TLS certificate.** websockex defaults to
  `insecure: true`, which is `verify: :verify_none`, and this package passed no TLS
  options. So its `wss://` connection accepted any certificate, from anyone able to sit
  on the network path, who then received everything sent after the upgrade, credentials
  included. Measured 2026-09-27: against a local TLS server with a certificate from a CA
  nothing trusts, the handshake completed and the upgrade request went out. The socket
  now defaults `:ssl_options` to `verify: :verify_peer`, the operating system's trust
  store (`:public_key.cacerts_get/0`) and HTTPS hostname matching. A caller may pass its
  own `:ssl_options`. This venue's live endpoints (`advanced-trade-ws.coinbase.com`) were checked the same day
  and verify under these options. HTTP requests were never affected, because Mint
  verifies by default.

## [0.3.59] - 2026-09-27

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.58] - 2026-09-27

### Fixed

- **The WebSocket opening handshake now has a deadline: `socket_connect_timeout` plus
  `socket_recv_timeout`.** websockex bounds each `recv` of the HTTP upgrade response
  separately, and every chunk restarts that timer. So a peer that trickled the response
  held a start open indefinitely, which blocked `Feed` inside a `handle_call/3` and queued
  every other consumer's call behind it. It could do the same to a reconnect, where the
  socket delivered nothing and its silence check could not run. Measured 2026-09-27
  against a local server sending one byte every 200 ms: still connecting at 12 s. The
  attempt now ends at the deadline with `%WebSockex.ConnError{original: :timeout}`, the
  error a timed-out `recv` already produced.
- **A malformed WebSocket close frame no longer crashes the socket.** websockex 0.5.1
  raised `CaseClauseError` on a close frame with an invalid status code, before
  `handle_disconnect/2` could run. `dp_exchange_webull` found this live, and its fix is now
  here as well. The frame now disconnects and reconnects like any other close.
- Both fixes come from `DpExchange.Coinbase.Vendor.WebSockex`, a private patched fork of
  websockex 0.5.1's process loop, carried from `dp_exchange_webull`. The `websockex`
  dependency is pinned `== 0.5.1`, up from `~> 0.4`, because the fork calls that
  release's internals.

## [0.3.57] - 2026-09-27

### Fixed

- **A REST response carrying a value of the wrong type no longer raises in the caller's
  process.** A mutation fuzz (2026-09-27) replaced every nested value of real response
  bodies with the wrong shape (`nil`, `true`, `[]`, `[%{}]`, a map, a string, numbers
  outside every range), one value at a time, across 29 endpoints. 255 of those mutations
  raised. Now each gets an answer that follows its endpoint's existing policy:
  - A list row that is not an object refuses the whole reply with
    `{:error, :unexpected_response_shape}`. This covers balances, positions, fills,
    candles, trades, the ticker, orders, portfolios and the trade-volume breakdown. Skipping
    the row would return a list with a silent gap in it.
  - The same applies to a non-object `order`, `pricebook` or `pricebooks` entry.
  - In the product catalogue (`get_symbols/1`, `list_instruments/1`,
    `get_market_overview/1`, `get_alias_map/1`), a row with no string `product_id` is
    skipped. A row that names no product cannot be traded or subscribed, so skipping it
    removes nothing a caller could use. Before, one bad row among hundreds took down the
    whole catalogue.
  - A fill whose `order_id` is a map or a list is refused, where before it was passed to
    `to_string/1` and raised. A fill whose `product_id` is not a string is refused as a
    missing symbol. On an order, a `product_id` that is not a string gives `symbol: nil`.
  - `place_order/3` and `close_position/3` handle `success: true` with an unreadable
    `success_response` the same way as an omitted `order_id`: the order is reported as
    accepted with `id: nil`. It is not reported as an error, because the order is live
    at the venue.
  - A `cancel_order/3` result row that is not an object is not treated as a result for
    the order that was asked about.

## [0.3.56] - 2026-09-27

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.55] - 2026-09-27

### Fixed

- **One bogus `sequence_num` dropped every message after it until the next reconnect.**
  The sequence check added in 0.3.51 ignores a message numbered at or below the last, as
  the venue advises for late messages. So after one wrongly high number, every genuine
  message was "late": measured at 100 of the next 100 dropped, each with its own notice.
  A genuine stream below a wrong baseline still counts up one at a time, which late
  messages do not. Five stale messages in a row, each one above the last, now re-base the
  sequence, with one `:sequence_reset` notice, and delivery resumes (99 of 103 delivered
  in the same scenario). A single late message is still dropped. Break-verified: the new
  test fails on the previous code.

## [0.3.54] - 2026-09-26

### Fixed

- **A frame with a non-string `product_id` crashed the socket.** `SymbolFormat` raises on
  anything but a string, and a raise in `handle_frame/2` takes the whole connection down,
  so one malformed ticker or `l2_data` event cost a reconnect. Found by mutating every
  value of real frames into wrong shapes. The ticker and both book clauses now require a
  string id and otherwise fall to their catch-alls, as an absent id already did.
  Break-verified: both new tests fail on the previous code.

## [0.3.53] - 2026-09-25

### Fixed

- **A half-open connection stayed "connected" indefinitely.** When a network path dies
  without either end being told, TCP notices only when it next sends, and a subscribed
  socket sends almost nothing, so a dead connection delivered nothing for as long as the
  OS timeouts allowed and was never reconnected. With `heartbeats` subscribed (0.3.52) the
  venue sends a frame every second, so each connection now checks every 15s. After 90s
  without any frame it raises a `:degraded` notice (`:silent_connection`) and closes,
  taking the ordinary disconnect-and-reconnect path. 90s is the top of the venue's own
  idle-close window, so this never reaps a healthy connection even if the heartbeat
  subscription were refused. The check is keyed to its connection and a stale one is not
  re-armed, so reconnects cannot stack check chains. Break-verified: two of the four new
  tests fail on the previous code.

## [0.3.52] - 2026-09-25

### Fixed

- **A quiet shard was closed by the venue every minute or so.** Coinbase closes a
  connection "within 60-90 seconds when no updates arrive", and publishes a `heartbeats`
  channel (no JWT) whose "Server pings every second so idle subscriptions stay open". `Socket`
  never subscribed to it, so a shard of illiquid products, often a `level2` shard, was
  closed from inactivity alone, reconnected and resubscribed, losing book continuity each
  time. Every connection now subscribes to `heartbeats` as soon as it is up, including
  after a reconnect. Break-verified: the new test fails on the previous code.

## [0.3.51] - 2026-09-25

### Fixed

- **A message the venue dropped mid-connection went unreported.** Every Coinbase
  WebSocket envelope carries `sequence_num`, which the venue's own schema describes as a
  "Per-connection message sequence number; use it to detect dropped or out-of-order
  messages", and its overview says the servers can drop messages although the transport is
  TCP. `Socket` read none of it, so a dropped `level2` delta left any book built from
  deltas silently wrong, with no notice. It now tracks the number per connection. A jump
  raises a `:data_quality` notice (`:sequence_gap`, with how many were lost). A message
  older than the last is ignored, as the venue advises, and reported as `:out_of_order`,
  because a stale delta applied after newer ones corrupts a book. `usage-rules.md` says
  to re-read the book on a gap, as on `:link_up`. Break-verified: two of the four new
  tests fail on the previous code.

## [0.3.50] - 2026-09-25

### Fixed

- **`get_trades/2` and `get_trade_history/2` returned the venue's order.** They are now
  oldest first by `:timestamp`, keeping the venue's order for equal timestamps, as
  `Core.Venue` now documents. Break-verified: the new test fails on the previous code.

## [0.3.49] - 2026-09-25

### Fixed

- **Five writes the venue cannot tell from a repeat were retried.** `Core.HttpClient`
  retries a 5xx or a transport error, and neither says whether the venue acted first.
  `transfer_internal/4` (`move_funds`) and `schedule_futures_sweep/2` retried could move
  the money again. `commit_conversion/3` and `replace_order/4` retried after taking effect
  come back refused, reporting a success as a failure. `create_portfolio/2` retried leaves
  a duplicate. None carries an idempotency key. They now go through `post_once/4`, which
  makes one attempt unless the caller explicitly raises `:retry_attempts`, as
  `Prime.claim_rewards/4` already did. `place_order/3` and `close_position/3` carry
  `client_order_id` and keep their retries. Break-verified: five of the six new tests
  fail on the previous code.

## [0.3.48] - 2026-09-24

### Documentation

- **`usage-rules.md` described reconnect recovery as timer-only.** It now says a reconnected
  shard is re-issued at once and that a reconnecting socket is not sent to, both shipped in
  0.3.45 and 0.3.46.

## [0.3.47] - 2026-09-24

### Fixed

- **A retired shard's socket was never closed.** `Feed` retires a shard when the universe
  shrinks past it (`drop_unwanted_shards/4`), or once a vanishing shard has released what
  it owed (`finalize_shard/4`, `maybe_finalize_vanished_shard/2`). All three sites deleted
  the entry and left the socket running: connected to the venue, reconnecting on every
  drop, and sending `:link_down`/`:link_up` notices to consumers for a connection nothing
  used. `get_socket/1` always opens a new socket, so each shrink-and-grow cycle left
  another connection behind. All three now go through `retire_shards/2`, which stops the
  socket (`:shutdown`) together with the entry. Break-verified: the new test fails on the
  previous code.

## [0.3.46] - 2026-09-24

### Fixed

- **A venue outage blocked `Feed` for most of every minute.** A reconnecting `Socket`
  sleeps its backoff and answers no `WebSockex.send_frame/2`, so each frame `Feed` sent it
  blocked `Feed` for the full 5s window, then counted as transient and was retried. The
  resubscribe tick queued one reconcile per shard 1s apart, and with every shard down at
  once these ran back to back, so a consumer call queued behind them exceeded its 15s
  timeout. `Feed` now keeps `down_links`, the shard sockets between their `:link_down` and
  `:reconnected` reports, and sends them nothing. Nothing is lost, because `:reconnected`
  re-issues the shard's whole membership. Break-verified: the new test fails on the
  previous code.

## [0.3.45] - 2026-09-24

### Fixed

- **A reconnected shard stayed silent for up to a minute.** WebSockex reconnects a shard's
  `Socket` in place, with no subscriptions, and `Feed` only re-issued shards on its
  resubscribe timer (60s by default). `Socket` now reports each re-connect
  (`{:dp_exchange, :coinbase, :reconnected, pid}`, the counterpart of the existing
  `:link_down` report, with the first connect excluded). `Feed` re-issues that one shard at
  once through the same `:resubscribe_shard` step a tick uses, so a stranded unsubscribe
  still goes first. It touches no other shard and does not re-arm the timer.
  Break-verified: the new socket and feed tests fail on the previous code.

## [0.3.44] - 2026-09-24

### Fixed

- **Seven endpoints raised on a `null` list.** `get_accounts/2`, `get_balances/2`,
  `get_trade_history/2`, `get_symbols/1`, `get_market_overview/1`, `list_instruments/1` and
  `get_historical_prices/4` each matched `%{"key" => list}` without `when is_list(list)`, so a
  `null` list got past the match and raised `Protocol.UndefinedError` further down. Each
  already had an `{:error, :unexpected_response_shape}` fall-through; the guard is what routes
  `null` to it, and `fetch_products/1` carrying three of them is why one guard covers three.

  Found by feeding every active facade callback a set of plausible-but-wrong bodies — `[]`,
  `null`, `{}`, an object whose list fields are all `null`, and `{"data": {}}` — and
  flagging any call that raised, or that answered with a wrapper as a row or a record with
  no identity. `Core.Venue`'s error discipline is that a facade answers and never raises in
  the caller's process. `response_shape_test.exs` pins each body that used to fail, driven
  through the facade, red against the previous code.

## [0.3.43] - 2026-09-23

### Fixed

- **One malformed ticker frame crashed the socket.** The `ticker` channel read
  `Enum.reduce(Map.get(event, "tickers", []), ...)` inline. `Map.get/3`'s default covers an
  ABSENT key and not a present `null`, so `"tickers": null` reached `Enum.reduce/3` and raised
  `Protocol.UndefinedError`; an entry in `events` that was not a map raised `BadMapError` from
  `Map.get/3` itself. Both measured, and both inside `handle_frame/2`, which runs in the socket
  process — so the connection went down on one frame, reconnected, and would go down again
  for as long as the venue kept sending that shape.

  The `l2_data` path beside it was already total — `decode_book_event/3` guards with
  `is_list/1` and ends in a catch-all — which is why only this channel could do it. The ticker
  path now has the same shape, `decode_ticker_event/3`, and an unusable event is dropped
  without costing the well-formed events in the same frame. Three tests, red against the
  previous code.

## [0.3.42] - 2026-09-23

### Fixed

- **A forwarded `nil` option was used as the value instead of meaning "not set".** This
  family forwards `opts` unchanged through every layer, so an option a caller's own caller
  never set arrives as `key: nil`, and `Keyword.get/3` substitutes its default only for an
  ABSENT key. `Core.Config.opt/3` exists for exactly this; these call sites predated it and
  now use it.

  The one that mattered most was **`:to`**, and its two halves failed in opposite
  directions. The real `Feed` put `nil` in its subscriber set, and `Core.Fanout.deliver/4`
  resolves `nil` the way it resolves any name nothing answers to — nobody — so
  `subscribe/2` answered `:ok` and **data never arrived**. The fake called `send(nil, _)`,
  which raises. A consumer's tier-1 tests could not have shown them the real behaviour even
  by accident: the fake crashed where the venue went quiet.

  **`:limiter`** returned `nil` from `DpExchange.Coinbase.Supervisor.limiter_name/1`: the limiter started
  unnamed while REST carried `limiter: nil` down to `Core.DefaultRateLimiter`, which resolved
  it to its own global default — a different limiter, usually not running, so calls failed
  closed against a venue limiter that was running the whole time.

  **`:name` was deliberately left alone.** There `nil` is not "unset" — it is OTP's own way
  to say "do not register this process", and this package's test support starts unnamed
  feeds with it. The first pass converted it too and several test files went red at once,
  which is how that was found; it is recorded so it is not tried again. `:credentials` is
  unchanged as well, since `nil` and `%{}` already end in the same `missing_credentials`
  refusal.

  Each changed call site is tested red-before, green-after: `forwarded_nil_test.exs` drives
  `Feed.subscribe/3` and `subscribe_notices/2` against a probe standing in for the feed
  process, so what is measured is exactly the client-side resolution that changed. Core's
  conformance suite gains assertion 27 for the fake half.

## [0.3.41] - 2026-09-23

### Fixed

- **Prime's staking writes retried three times with nothing the venue could dedupe on.**
  `stake_body/3` sent `idempotency_key` only when the caller passed one
  (`put_present`), while `request_opts/1` forwards `:retry_attempts` unchanged — so the
  `Core.HttpClient` default of 3 applied. A `stake_portfolio/5`, `unstake_portfolio/5`,
  `stake_wallet/6` or `unstake_wallet/6` that timed out on its first attempt was re-sent up
  to twice more, and **staking the same amount twice is not a retry, it is a second
  position.**

  A key is now always sent, generated when the caller gives none — the remedy the venue's own
  API supports, since this package was already sending that field whenever a caller supplied
  it. `Rest.place_order/3` had settled the identical question the identical way ("re-sending
  one returns the original order instead of placing a second"), and `dp_exchange_gemini`'s
  `withdraw/6` does it with `clientTransferId`. This was the sibling those two left open, on
  a money-moving path.

  **The test pinned the bug**, and its reasoning was half right, which is why it survived:
  "a key the caller cannot reproduce protects nothing on a retry it did not make". True of
  the CALLER's retry — a second `stake_portfolio/5` call is a second stake and should not be
  deduped. It is the wrong retry. `HttpClient` re-sends the identical body, and against a
  generated key those attempts carry the same value. The test reasoned about one retry path
  while the defect lived in the other. Note also that this file's `opts/2` helper pins
  `retry_attempts: 0` for every other test in it, which is why the real default was invisible
  here.

- **`claim_rewards/4` is now sent once.** Same class, different remedy: its body is whatever
  `opts[:body]` holds — opaque to this module — so injecting a key would be guessing at a
  schema this package does not own. It takes the approach `dp_exchange_gemini`'s `post_once/4`
  and `dp_exchange_schwab`'s order writes already use, via `Keyword.put_new/3` so a caller who
  knows the venue's field can supply it and take the retries back. Both directions are tested,
  with a staking call as the control — without it, "one request" could equally be a harness
  that never retries.

### Changed

- **One idempotency-key generator, not two.** `DpExchange.Coinbase.IdempotencyKey` now holds
  the v4 UUID both paths need — the venue names the same idea `client_order_id` on Advanced
  Trade and `idempotency_key` on Prime. Two copies inside one package is the shape
  `Core.Fanout`'s moduledoc records at five-package scale: a fix lands in one copy and not the
  other. `Rest.generate_client_order_id/0` delegates to it and is otherwise unchanged.

## [0.3.40] - 2026-09-15

### Fixed

- **`Fake.subscribe/2` replaced the live subscription instead of adding to it.** It was the
  identical line `update_symbols/2` carries — the two callbacks were byte-for-byte the same
  function — so a second `subscribe/2` silently dropped whatever the first had subscribed.

  The real facade unions (`wanted: MapSet.union(state.wanted, MapSet.new(symbols))` in
  `Feed`), and so does every other venue package in this family. A consumer's tier-1 tests
  against this fake therefore certified the opposite of what the venue does: subscribe twice,
  keep one symbol here and both there. That is precisely the "differently capable" divergence
  a fake exists not to have.

  `c:DpExchange.Core.Venue.subscribe/2`'s own doc does not state which it is, and it does not
  need to — the contract settles it by shape. `c:DpExchange.Core.Venue.update_symbols/2` exists to "change a live
  subscription's symbol set" and `c:DpExchange.Core.Venue.unsubscribe/2` to stop delivery for named symbols; neither
  has any purpose if `subscribe/2` already replaces, since a caller would just subscribe the
  new list. Two callbacks the contract distinguishes, implemented as one function, is the tell.

  Found by asking all five fakes the same three questions in order — subscribe, subscribe
  again, unsubscribe, replace — and four of the five answered differently from the fifth.
  Core's conformance suite gains assertion 26 so the next venue cannot reintroduce it.

## [0.3.39] - 2026-09-14

### Fixed

- **An order price or size could go onto the wire in scientific notation.**
  `Decimal.to_string/1` defaults to `:scientific`, and `to_string/1` on a `%Decimal{}`
  reaches that same default through `String.Chars` — so a value carrying an exponent was
  serialised as `"1.5E+2"` or `"1E-8"`. That is not a number this venue reads, and a
  different order if it read one at all.

  **An exponent is not exotic.** `Decimal.normalize/1` — the ordinary way to strip trailing
  zeros — turns `150.00` into `1.5E+2`, and anything below a millionth carries one by
  construction: `Decimal.new("0.00000001")` is `1E-8`. A caller normalising a price before
  placing an order is doing something entirely reasonable.

  Every money field now goes through a helper that asks for `:normal` explicitly, and the
  generic map-building helpers refuse a `%Decimal{}` before it can reach `String.Chars` at
  all — so a money field added to a payload later cannot reintroduce it.

  This was found in four of the five venue packages at once. Each of them already said
  `:normal` *somewhere* — in a conversion helper, a withdrawal amount, an option parameter —
  and none of them had said it on the order path, which is the one that spends money.

## [0.3.38] - 2026-09-14

### Added

- **A test pinning that a retried order carries the SAME idempotency key.** This venue's
  order writes retry — safely, because `client_order_id` is documented as an idempotency key
  and is generated here when the caller gives none, so a retry asks the venue to complete the
  same order rather than place another.

  That safety rests on the key being generated once, while the body is built, with the retry
  loop re-sending that body unchanged. **Nothing pinned it.** Move the generation inside the
  loop and every attempt becomes a distinct order, with the whole suite still green — the
  worst failure available here, arrived at by a change that looks like a refactor.

  Found while fixing `dp_exchange_schwab` and `dp_exchange_gemini`, whose order writes had no
  such key and were retrying anyway; they now send once. The rule across the family is not
  "never retry a write" but "never repeat an action the venue cannot tell apart from the
  first one", and this test is what makes this venue's half of it verifiable.

## [0.3.37] - 2026-09-14

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.36] - 2026-09-14

### Fixed

- **`get_orders/2` returned one page and let a caller reconcile against a prefix.** The
  venue paginates its order list with the same `cursor` / `has_next` envelope this module
  already walks for `get_balances/2` and `get_trade_history/2`, and this one stopped at the
  first page.

  It was documented — "**This returns one page.** The venue paginates with a cursor and this
  does not follow it" — and the same doc named the harm exactly: "a caller reconciling
  positions against a truncated order list would find a difference it could not explain."
  The statement was honest and the behaviour was still wrong. `get_balances/2`'s own doc
  settles the question for this venue: "a truncated balance list is the worst shape this
  family has: every number in it is real." An order list is the same shape.

  The walk is bounded like the other two and answers `{:error, :too_many_order_pages}`
  rather than looping inside a facade call. A response with no `has_next` and no `cursor`
  behaves exactly as before, so a venue that never paginated sees no change.

  **If you built your own cursor loop on top of this, it now returns the whole set** and
  your loop will see one page with nothing after it.


- **The pagination walks no longer build their result with `acc ++ page`.** `++` copies its
  left operand, so folding each page onto a growing accumulator is quadratic in the number
  of rows — the one thing a pagination walk is guaranteed to do a lot of. Pages are collected
  as pages and concatenated once.

  Measured: 50 pages of 250 rows went from 2.75 ms to 0.55 ms, and 50 pages of 49 rows —
  Coinbase's own default page size for `/accounts` — from 0.20 ms to 0.01 ms.

  `dp_exchange_robinhood`'s `walk/6` already did it this way and records why; the walkers
  here did not. Ordering is unchanged and is pinned by test.

- `usage-rules.md` now states that the three list endpoints follow the cursor, and that the
  page-bound errors are about this package's limit rather than about your account — retry
  with a narrower filter rather than reading them as "no data". None of this was in the
  consumer documentation before; it was only in the module docs, which are a different
  audience.

## [0.3.35] - 2026-09-14

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.34] - 2026-09-14

### Fixed

- **`to_exchange_symbol/1` no longer decorates a non-pair with this venue's separator.**
  `"AAPL"` came back `"AAPL-"` and `""` came back `"-"`, because this venue maps with
  `sep: "-"` and `CanonicalPair.to_exchange/2` joined `base <> sep <> quote` unconditionally.
  The fix is in `dp_exchange_core` 0.3.23 and the floor moves to match, so a consumer
  resolving an older core cannot silently get the old behaviour back.

  The string it produced was plausible, which is what made it expensive: it went into a
  request URL, the venue answered 404, and `classify/1` reported `{:refused, :not_listed}` —
  this package telling a caller the VENUE said their symbol is not listed, when what happened
  is that the normaliser invented a symbol the venue was never asked about.

- **The moduledoc promised a defensive boundary it does not provide, and the code is right.**
  It said any un-canonical form "gets normalised here rather than leaking upward — a
  lowercase `btc-usd`, or a separatorless form". A separatorless form is NOT normalised on
  this venue: `CanonicalPair` consults the quote list only for a mapping declaring `sep: ""`,
  so `"BTCUSD"` comes back uppercased and unsplit.

  The promise was removed rather than the behaviour changed. Guessing a split from a quote
  suffix is safe on a venue that only ever names pairs and unsafe in general — a bare ticker
  ending in a quote code (`PLUSD`) would silently become `PL-USD`, a different instrument —
  and an unrecognised symbol that collects nothing is the cheaper of the two failures.

- **`quote_conversion/5`, `commit_conversion/4` and `get_conversion/4` could return a
  `Conversion` with a `nil` id or a `nil` status.** Both are in `Types.Conversion`'s
  `@enforce_keys`, so its `new/1` refuses a `nil` in either — and nothing here calls `new/1`,
  every struct being built literally as across this family, so that check never ran.

  `conversion_status/1` answered `nil` for a word this package does not know. That instinct
  is right and its destination was wrong: the comment beside it says why it must not guess —
  "reporting a quote as settled is the failure this field exists to prevent" — and the
  contract offers the option that comment did not take. A conversion whose status cannot be
  read is not safely actionable by anyone, and a status Coinbase has newly added is exactly
  the thing that should be loud rather than `nil`. It answers
  `{:error, {:unknown_conversion_status, value}}` now, the same way `required_side/1` answers
  an unknown side.

  **Behaviour change for consumers**: a conversion carrying a status this package does not
  recognise was previously returned with `status: nil` and is now refused.

## [0.3.33] - 2026-09-14

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.32] - 2026-09-14

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.31] - 2026-09-14

### Fixed

- **A `Fill` could come back with a `nil` order id, symbol or side, and a `Portfolio` with a
  `nil` id.** `Types.Fill` names seven fields its `new/1` refuses a `nil` in; `to_fill/1`
  guarded three. `Types.Portfolio` names `:id`; `to_portfolio/1` guarded none. Nothing in
  this package calls `new/1` — every struct is built literally, as everywhere in this family
  — so the contract's own check never runs and each guard has to be written out, and these
  were not.

  The argument was already in this file, above `to_fill/1`, made for exactly two fields: a
  fill "reporting that some unstated amount traded at some unstated price is worse than no
  fill at all: it reconciles to nothing and says nothing about why". It is just as true of a
  fill that does not say which instrument, which side, or against which order — and an
  `order_id` of `""`, which the venue can send, passes every `nil` check a consumer might
  write while identifying no order at all.

  `dp_exchange_gemini`'s `to_fill/2` guards all five fields a row can be missing. This was
  the sibling that got three of them.

  An unreadable row now refuses the whole page rather than leaving a gap in it, which is the
  rule gemini's `to_fills/2` already states: a list with an entry silently missing reconciles
  to a smaller number and looks complete.

- **`get_order_book/2` returned the venue's row order, which the contract calls broken.**
  `Core.Types.OrderBook` says it in as many words: "a caller reading `hd(bids)` as the best
  bid is reading it correctly, and a venue package that returns venue-order without
  re-sorting has broken the contract even though every value in it is true." This path did
  exactly that, so `hd(bids)` could be any level the venue happened to list first.

  It was also this package disagreeing with itself. `Socket`'s `snapshot` frame has always
  sorted, the fake generates both sides best-first, and `usage-rules.md` tells consumers the
  snapshot arrives "sorted best-price-first, as the contract always promised". One path did
  not, and it was the one a consumer pulls on `:link_up` to re-establish a book.

  The old behaviour was defended in the `@doc` and pinned by a test: re-sorting "would hide a
  venue that sent a crossed or out-of-order book". That conflates two things. **Sorting
  cannot hide a crossed book** — crossed means the best bid is at or above the best ask,
  which is a fact about the prices rather than about the order the rows arrived in, and after
  sorting both bests sit at the head where it is easier to see. There is now a test asserting
  precisely that. What row order hid was the ordering a caller is entitled to rely on.

  `dp_exchange_schwab` had the identical defect with an identically-shaped ascending-bid
  fixture and fixed it on 2026-09-13; `dp_exchange_webull` and `dp_exchange_gemini` were
  swept then too. This was the sibling left open.

  **Consumers reading `book.bids`/`book.asks` from this call now get sorted sides.** Anything
  that had compensated by sorting for itself keeps working; anything relying on row order
  matching the venue's JSON does not, and was relying on something the contract never
  offered.

- **A venue timestamp outside the epoch range raised out of the decoder, and zero quietly
  became 1970.** The time helpers used `DateTime.from_unix!/2`, which handles neither case.

  **Out of range RAISES.** A venue moving a field from seconds to milliseconds, or from
  milliseconds to microseconds, is ordinary drift — and the value it sends is `invalid Unix
  time`, thrown out of the read rather than returned by it, where the function's own contract
  already offers `{:error, :missing_venue_timestamp}`.

  **Zero and negative do NOT raise.** They become 1970 and earlier, which is worse, because
  the result is a perfectly valid `DateTime` a caller cannot tell from the venue's own
  instant — and `0` is a common venue sentinel for "unknown". This package had already ruled
  that out in as many words for level timestamps ("an unreadable level timestamp does not
  become the epoch"); the rule now holds wherever an epoch is converted.

  Both answer `{:error, :missing_venue_timestamp}`. Tests cover each, and there were none for
  either path before.

## [0.3.30] - 2026-09-14

### Fixed

- **`usage-rules.md` promised consumers something the code does not do.** It said "When is
  `venue_time` `nil` on this venue? It never is ... a `nil` branch for this venue is dead
  code" — eight lines below its own code block saying `quote.venue_time # may be nil`.
  `get_top_of_book/2` reads `/best_bid_ask`, and a pricebook without a parseable `time`
  yields `venue_time: nil`; that is deliberate and has a test of its own ("an undated
  pricebook leaves venue_time nil rather than borrowing our clock"), and it is what
  `dp_exchange_robinhood` documents for the same call. A consumer who believed the promise
  and wrote no `nil` branch would have crashed on exactly that shape. The document is
  corrected, not the behaviour: refusing a value over a field the contract marks optional
  is the defect this family swept out of three other packages, not a fix.

## [0.3.29] - 2026-09-13

### Changed

- **Eight public facade functions were never called through the facade by any test, and now
  are.** `coinbase_test.exs`'s own comment states the failure mode it was written for — "a
  delegate wired to the wrong function would pass every Rest test" — and that was closed for
  the order surface and left open for the reads.

  Now covered: `get_top_of_book/2`, `get_order_book/2`, `get_trades/2`,
  `get_market_overview/1` and `list_instruments/1`, each exercised through
  `DpExchange.Coinbase` rather than `Rest`.

  Also the two untested cells of the staking 2x2. `stake` + portfolio and `unstake` + wallet
  were tested; `unstake` + portfolio and `stake` + wallet were not — and the operation atom
  is what picks between `stake_portfolio` and `unstake_portfolio`, so a transposed clause
  sends a redemption to the initiate path. Both numbers stay real, the call succeeds, and the
  account does the opposite of what the caller asked, on the one surface here that moves
  staked funds. Both transpositions were performed on purpose and both now fail.

  And `alive?/1`'s pid clause, which `coverage/1` and `coverage_by_kind/1` route through. Only
  the atom clause had ever run, so a consumer holding a pid from its own supervision tree
  took the untested path.

  No delegation was wrong. This is a coverage gap on the surface a consumer actually calls,
  found by reading which lines of `DpExchange.Coinbase` the suite never executes.

  **Most of what that report flags is an artifact and was not "fixed":** a multi-line
  `def ... \\ []` head is counted separately from its body and never runs, so fourteen
  entries — the whole order surface among them — were already covered. Each remaining
  candidate was confirmed by grepping the suite for a facade-qualified call before anything
  was written.

  `quantization/1` is deliberately left uncovered. The contract callback takes no options, so
  it passes `[]` and cannot be given a plug; testing it means either a live call, which tier 1
  forbids, or adding a `quantization/2` arity to the facade, which `usage-rules/adapter.md`
  says is "a Core change with a deliberate release behind it, not a local addition". Its
  behaviour is covered through the fake, and its limiter still defaults correctly — bare `[]`
  reaches `Keyword.put_new(:limiter, ...)` the same as any other call.

## [0.3.28] - 2026-09-13

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.27] - 2026-09-13

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.3.26] - 2026-09-13

_No consumer-facing changes to this package._ The release carried a `mix.lock` move
only: `dp_exchange_core` 0.3.10 → 0.3.13, which is what makes Core's assertion 25 (order
book ordering) run against this package's conformance suite. Nothing in `lib/` changed.

Backfilled by hand on 2026-09-13 after dp-exchange-coinbase issue #2: the heading was absent
from the published tarball because `## [Unreleased]` was empty at release time, and the
pipeline skipped the cut. **The 0.3.26 tarball on Hex cannot be changed and still has no
heading** — this entry makes the record complete from the next release onward, and the
pipeline no longer produces the gap.

## [0.3.25] - 2026-09-12

### Fixed

- **A position row the venue did not attribute to an instrument was reported as a position.**
  `Core.Types.Position` enforces `:symbol` and its `new/1` refuses a `nil` there, but this
  decoder builds the struct literally — as every decoder in this family does — so that check
  never ran and the symbol came through by key. A position naming no instrument cannot be
  sized, closed or reconciled by anyone: it is not a weaker claim about what is held, it is
  not a claim at all, and it sat in a list of real positions looking like one.

  One unattributable row now refuses the whole reply rather than being dropped. A position
  list with an entry silently missing reads as "you hold none of that instrument", which is a
  different and more dangerous claim than "this response could not be read".

- **A reconnect-timing test failed under load while the behaviour was correct.** It asserted
  the attempt-1 path returns in under 500ms, which is stricter than the claim needs — the
  claim is "no backoff was applied", and the smallest backoff is a full second, so any time
  under one proves it. Measured against that boundary now. Same shape as the rate-limiter
  bucket race and `Core.PollingFeed`'s poll-interval waits: a timing assertion that holds
  when the machine is quiet and inverts when it is not.

## [0.3.24] - 2026-09-12

### Fixed

- **A trade the venue did not identify came back as a print in the tape.** `to_trade/2`
  already refused an undated or unpriced print — `parse_time/1` and `required_decimal/2` on
  both numbers — and let the id through untouched. `Core.Types.Trade` enforces `:id` exactly
  as it enforces `:price`, `:quantity` and `:timestamp`, and its `new/1` refuses a `nil` in
  any of them; nothing here called `new/1`, so the check never ran for the one field that had
  no guard.

  A print nobody can identify cannot be deduplicated against, reconciled to a fill, or asked
  about again. An explicit `""` is refused for the same reason — it compares and logs like a
  real id while naming nothing.

  Found by checking this venue after fixing the same class in `dp_exchange_gemini`, where the
  id was worse: `to_string(nil)` made it `""` rather than leaving it `nil`.

## [0.3.23] - 2026-09-12

### Fixed

- **A fill could report an unstated quantity at an unstated price.** `to_fill/1` built
  `%Core.Types.Fill{}` literally and put `quantity` and `price` through bare `decimal/1`,
  which answers `nil` for an absent, empty, unparseable, NaN or Infinity value. `Fill` names
  both among the fields its `new/1` refuses a `nil` in, but nothing here called `new/1`, so
  that check never ran.

  A `Fill` is an execution record — the value a consumer reconciles money against — and one
  saying some unstated amount traded at some unstated price is worse than no fill at all: it
  reconciles to nothing and says nothing about why. `parse_time/1` already guarded the
  timestamp for exactly this reason; these are the other two fields that carry the execution
  itself.

  `fee` and `fee_currency` stay unguarded and are asserted to stay that way — neither is
  enforced, and a venue that did not state a commission has not stated one.

## [0.3.22] - 2026-09-12

### Changed

- **`usage-rules.md` documents the error shapes this package started returning this week.**
  Several calls that used to answer `{:ok, _}` with a value a consumer could not act on now
  refuse instead, and none of those refusals had reached the document a consuming agent
  actually reads. CLAUDE.md is explicit that `usage-rules.md` "is not optional and it is not
  the README", and shipping the behaviour without it left a consumer to discover the new
  shapes from a crash.

  A consumer matching only `{:ok, _}` needs no change. One that enumerates error reasons now
  has them, each with whether retrying is worth anything — which is the part that decides
  what a caller does next, and the part a bare list of atoms would leave out.

## [0.3.21] - 2026-09-12

### Fixed

- **`mix.lock` moved to `dp_exchange_core` 0.3.10.** It carries two conformance-suite
  consolidations and two test-isolation fixes in Core's own suite; for this package the
  effect is that every fake call the contract suite makes now builds its arguments through
  one builder, so this venue's `endpoint_opts` and `endpoint_symbols` reach all of them
  rather than only the call sites that happened to be wired. `mix.lock` is committed and CI
  honours it, so the pin allowing the newer Core was never the same thing as running it.

## [0.3.20] - 2026-09-12

### Fixed

- **Two conformance assertions were inert here, and are not any more.** Core's assertions 14
  (`get_top_of_book/2` returns a `TopOfBook` with a `DateTime` `observed_at` and no `price`
  field) and 23 (`Quote`/`OrderBook` carry the venue's own time or `nil`, never an unparsed
  stand-in) both called this package's fake with no credential — those endpoints are
  public-SHAPED, so a credential can only travel in `opts`, and nothing put one there. This
  package answered `{:error, {:missing_credentials, _}}` and the assertions' skip-on-refusal
  clause took that for an answer.

  Measured: with a fake deliberately returning `observed_at: nil` — the exact defect
  assertion 14 exists to catch — this package's contract suite passed clean against Core
  0.3.8. Against 0.3.9 it fails, on exactly the endpoints `capabilities/0` declares active.
  Locked forward accordingly; `mix.lock` is committed and CI honours it, so the pin allowing
  the newer Core was never the same thing as running it.

## [0.3.19] - 2026-09-12

### Fixed

- **`mix.lock` moved to `dp_exchange_core` 0.3.8, so assertion 24's refusal check runs
  here.** 0.3.8 stops that assertion accepting a refusal from an endpoint `capabilities/0`
  declares active — the clause that let three packages pass an assertion which never
  executed on them. The pin already allowed the new Core, but `mix.lock` is committed and CI
  runs `mix deps.get`, which honours it: "the pin allows it" and "CI resolves it" are
  different statements and only the second one decides what actually runs.

## [0.3.18] - 2026-09-12

### Fixed

- **`mix.lock` held `dp_exchange_core` at a version predating assertion 24, so the new
  conformance assertion never ran here.** The pin (`~> 0.3.3`) allows the newer Core, but
  `mix.lock` is committed and CI runs `mix deps.get`, which honours it — so "the pin allows
  it" and "CI resolves it" are different statements, and only the second one matters. Locked
  forward to `0.3.7` and verified by breaking this package's fake on purpose: the suite now
  fails where it previously stayed green.

## [0.3.17] - 2026-09-11

### Fixed

- **The socket reconnected with no delay, forever, against a venue that would not have it
  back.** `handle_disconnect/2` returned `{:reconnect, state}` unconditionally, and
  `websockex` supplies no delay of its own: `on_disconnect/5` in
  `deps/websockex/lib/websockex.ex` calls `open_connection/3` and, on failure, calls itself
  with `attempt + 1` — a synchronous loop with nothing between the turns. Verified in the
  dependency's source, not assumed.

  So any refusal that does not fix itself by being retried sooner — a credential the venue
  has stopped honouring, an IP it has started refusing, a maintenance window, a 503 — became
  a connect storm at full speed for as long as it lasted. CLAUDE.md's testing tiers already
  say what a venue does about traffic like that: "a venue that sees a package polling it on
  a timer will rate-limit or block". A reconnect storm is that, without the timer.

  `dp_exchange_schwab` was the only package in the family with reconnect backoff, and its
  moduledoc had described this exact hazard, in these exact terms, the whole time.

  **The attempt counter was in the argument all along.** This module used to state that it
  "keeps no attempt counter", and declined to emit `Core.Telemetry.link_reconnect_attempt/3`
  rather than invent one — refusing to invent was right, and the premise was wrong.
  `attempt_number` is a documented key of the `connection_status_map` that
  `handle_disconnect/2` already pattern-matches on, incremented by `websockex` for each
  consecutive failed reconnect and reset each time a live session drops. Backoff and
  telemetry now both run on it: attempt 1 still reconnects at once, every attempt after
  doubles from 1s, capped at 30s.

- **The backoff arithmetic crashed during a long storm — the one thing it existed to
  survive.** `min(base * round(:math.pow(2, n)), max)` raises `ArithmeticError` once the
  exponent passes 1023, because the float range ends at ~1.8e308, and clamping the *result*
  does not help when the raise happens while computing the argument to `min/2`. At the
  30-second cap that is roughly 8.5 hours of continuous failure — an ordinary overnight
  outage — and the crash lands inside `handle_disconnect/2`, where it reads as this socket's
  fault rather than the venue's. Now `Bitwise.bsl/2` with the exponent clamped before the
  shift: no ceiling, exact, and every clamped value gives the identical answer since the cap
  is already reached at exponent 5.

## [0.3.16] - 2026-09-11

### Fixed

- **A balance the venue did not attribute to an asset was returned as success.**
  `Core.Types.Balance`'s `new/1` refuses a `nil` in `:currency`, and this decoder never
  called `new/1` — it builds the struct literally, as all five venue packages do, 85 call
  sites between them — so the check never ran and the field came straight out of the venue's
  JSON by key. A renamed or absent key produced `%Balance{currency: nil}`: an amount
  attributable to no asset, inside `{:ok, balances}`, which a consumer cannot size, book or
  reconcile against. It is precisely the renamed-field scenario `Core.Types.Validate`'s
  moduledoc was written for, arriving through the one path that bypassed the constructor
  written to catch it.

  Such a row now refuses the whole reply rather than being emitted or silently dropped —
  dropping it would read as "you hold none of that asset", a different and more dangerous
  claim than "this response could not be read".

  **`:balance` is deliberately not guarded the same way.** `Core.Types.Balance` now states
  that it may honestly be `nil` while `:currency` may not, and the two are not the same kind
  of required: an unknown quantity is still a balance, an unattributable one is not.

## [0.3.15] - 2026-09-11

### Fixed

- **`subscribe_notices/2` could kill the caller for asking during trouble.** It was the one
  public call in `Feed` left on `GenServer.call/2`'s five-second default timeout. Every
  sibling call — `subscribe/3`, `unsubscribe/2`, `update_symbols/2`, `coverage/1` — is given
  `@call_timeout`, which is this package's own statement of how long the feed may
  legitimately take to answer on a busy mailbox.

  A consumer registers for notices at start-up, which is precisely when that mailbox is
  deepest: the transport is coming up, symbols are being resolved, and the handler itself may
  replay a notice to the newly-registered subscriber. A `GenServer.call/3` timeout exits in
  the **caller**, not in the feed — so the channel a host uses to hear that something is
  wrong was the one call that could take the host's calling process down for asking under
  exactly the conditions it exists to report.

  Now uses `@call_timeout` like every other call. The test blocks the feed's own process for
  six seconds — past the old default, nowhere near the new timeout — and asserts both that
  the call succeeds and that it genuinely queued behind the block, so it fails on the
  unfixed code rather than passing for free.

## [0.3.14] - 2026-09-11

### Fixed

- **`"NaN"` and `"Inf"` from a venue became real `Decimal` prices and flowed through
  untouched.** Every numeric field in this package funnels through a `decimal/1` helper whose
  binary clause uses `Decimal.parse/1` and requires the whole string be consumed — the
  family's established idiom, and the fix for a venue sending the literal `"null"` in a price
  field. **That guard is not sufficient on its own.** `"NaN"`, `"Inf"` and `"-Inf"` all parse
  *fully*, and case-insensitively: `"-nan"`, `"inf"` and `"Infinity"` too. Each one arrived as
  a well-formed `Decimal` and was admitted as a price.

  That is worse than the raise the parse replaced, because it fails a long way from the
  cause. Measured:

  - `Decimal.add(nan, 1)` is `NaN` — it poisons a consumer's arithmetic **silently**.
  - `Decimal.compare(nan, _)` **raises** `invalid_operation: operation on NaN` — in the
    consumer's own process, with a message naming `Decimal` rather than the venue that sent
    it, and a stacktrace pointing nowhere near this package.
  - An `Infinity` is quieter still: it never raises and compares greater than everything, so
    it silently wins every "is this the best price" test a consumer makes.

  **Found where it was fixed, not where it applied.** `dp_exchange_webull` hit this and
  guarded both of its own copies; the other four venues guarded **none at all — this one had 2**. Every
  copy in the family now rejects a non-finite value the same way it rejects an unparsable
  one — as absent, which is what a price that is not a number actually is.

  Tested per venue at the decode seam, and the tests were verified against the *unguarded*
  helper first: eight of ten fail without the check. They cover the lowercase and mixed
  spellings too, since a guard matching only the canonical `"NaN"` would let `"inf"` straight
  through.

## [0.3.13] - 2026-09-11

### Added

- **`script/check_doc_sources.sh` now reports the age and provenance of this package's own
  capability claims.** `capabilities/0` carries `measured_at` and `measured_against` because
  CLAUDE.md is explicit — *"Declare what you measured, not what you assume. If it was
  measured, say when and against what."* Both were populated and **nothing read them**: not
  the weekly checker, not a test, not a line of consumer documentation.

  That is the same shape as the `MANUAL` documentation rows before they were aged — a claim
  that quietly gets old while still reading as current. The check reports the age against the
  same `STALE_DAYS` threshold, and reports a missing `measured_against` as its own finding,
  because half the rule is not the rule.

  Reported, never enforced. A stale measurement is not a build failure; it is a venue nobody
  has re-checked, and only a person re-measuring can fix it.

- **`usage-rules.md` tells consumers those fields exist and what to do with them.** They ship
  inside the Hex tarball and are what a consuming agent reads, and none of the five mentioned
  provenance at all. The distinction worth acting on is not the date but
  `measured_against`: a figure measured live against the venue's API and one read off a
  documentation page and never probed are different kinds of claim, and this package's
  declarations contain both.

### Fixed

- **The first version of that check would have reported `MISSING` on every venue, forever.**
  It grepped for `measured_against: "…"` on one line. Every venue in this family states the
  field as a multi-line `<>` concatenation, because the honest answer is a paragraph — which
  documents, which endpoints, measured live or read from a page. A single-line grep matches
  none of them.

  Recorded rather than quietly corrected, because the same mistake was made twice in the same
  hour: the reading that produced the check also concluded `measured_against` was unset
  across the whole family, and came within one commit of replacing five accurate provenance
  statements — including this one's — with a flat "not probed against the live API". For
  `dp_exchange_gemini` that would have been **false**: its statement records timeframes and
  candle windows measured *live* against `api.gemini.com`. A checker that cannot see a value
  is not evidence the value is absent.

  The field is now detected by presence and reported as a `file:line` pointer rather than
  quoted. These statements run to a paragraph each and the clause that matters is rarely the
  first one, so an excerpt in a weekly notice would mislead more than it informs.

## [0.3.12] - 2026-09-11

### Fixed

- **The alias-catalogue fetch could wedge itself permanently, and then report `:pending`
  forever.** `state.alias_map_fetch` is what `start_alias_map_fetch/2` checks to refuse a
  second concurrent fetch. If a fetch never answers, that field stays set, **every later
  `:fetch_alias_map` tick is dropped**, and no retry happens again for the life of the feed —
  with `alias_map_status` reading `:pending` rather than `:failed`, so nothing reported it.
  Symbol aliasing silently stops working and falls back to the venue's own product id.

  Two ways in, both verified to wedge before the fix by driving them directly:

  **A task killed from outside.** `safely_fetch_alias_map/1` converts a raise or an `exit`
  inside the task into an ordinary error result, and its own comment says that keeps the
  fetch from being "pinned forever". It does — for those two. `Process.exit(pid, :kill)` is
  untrappable, so no `rescue` or `catch` runs. A `:DOWN` matched on the tracked ref now
  routes it through the ordinary retry ladder.

  **A task that simply never returns.** No `:DOWN` can catch this one: the process is
  perfectly alive, it just never answers, and only a timer can tell that apart from one about
  to succeed. `@alias_map_fetch_timeout_ms` (30 s, matching `Core.HttpClient`'s own request
  timeout, overridable as `:alias_map_fetch_timeout_ms`) now bounds it, kills the task and
  retries. `Core.PollingFeed` already bounds its own fetch exactly this way; this venue's did
  not. The real exposure is an **injected** `alias_map_source` — a consumer's function
  carries no timeout guarantee at all — which is why this exists rather than leaning on the
  HTTP layer's.

  Both are classified **transient**, against this module's default-to-permanent stance, and
  deliberately: a dead or slow process says nothing about the request or the venue, and one
  `Process.exit(task, :kill)` should not permanently disable aliasing. A problem that
  persists still exhausts `@max_alias_map_retries` and gives up loudly, landing on
  `:unavailable` — a status a consumer can actually see, unlike the `:pending` the wedge used
  to leave behind.

  Found while checking that the previous release's subscriber-`:DOWN` clause had not shadowed
  any existing monitor handling. It had not — but tracing what *else* sends this feed a
  `:DOWN` led straight here.

## [0.3.11] - 2026-09-11

### Fixed

- **A dead subscriber's pid was never removed, and the fan-out walked it on every message
  for the life of the feed.** `Core.Fanout.resolve/1` skipped a dead subscriber at send
  time, so no *events* accumulated for one — which is what the contract asks for, and it was
  true. What accumulated was the **pid**. Nothing monitored a subscriber or pruned one, so a
  supervised consumer that restarts left its old pid behind on every restart.

  That is linear cost on the hot path: `deliver/4` walks the whole set and calls
  `Process.alive?/1` per entry, per message. Measured in `dp_exchange_core` 0.3.3 —

  | dead pids in set | µs per fan-out |
  |---|---|
  | 0 | 0.095 |
  | 200 | 4.301 |
  | 1000 | 22.842 |

  — roughly **240×** at a thousand accumulated pids, inside the one process every
  subscriber's data flows through.

  Subscribers are now monitored, and a `:DOWN` drops the pid from every set it was in.

  **A registered name is deliberately not pruned.** A pid that has died is gone permanently,
  so removing it is always right. A name is not a process: `subscribe/2` accepts one
  precisely so a consumer can restart under it, and a monitor fires when the *current holder*
  dies. Pruning on that would silently unsubscribe a consumer whose supervisor is about to
  bring it straight back under the same name — data loss with nothing to notice it by, which
  is worse than the leak. A name cannot leak anyway: the set holds one atom however many
  restarts happen.

- **A flaky supervisor test, fixed at the third attempt.** "with credentials, the limiter is
  configured from the AUTHENTICATED ceiling" acquired the ceiling one token at a time and
  then asserted the next acquire failed. This is a token bucket that refills *continuously*
  — at `limit: 10, per_ms: 1_000` a token returns every 100 ms — so a loop spanning more than
  that under `--cover` left a refilled token for the final assertion. It failed about one run
  in seven against a limiter behaving exactly as designed.

  Collapsing the loop into one atomic weight-N reservation made the window smaller and did
  **not** close it: the refill happens between the drain returning and the next call
  arriving, so *any* assertion of the form "the bucket is empty now" races the clock. It
  still flaked, just more rarely — which is worse, because rarer looks like fixed.

  What is time-independent is the **shape** of the bucket rather than its level. A weight
  *above* the ceiling can never be satisfied however long you wait; a weight *at* the ceiling
  succeeds from a fresh one. Together they pin the ceiling exactly, which is what the test
  meant to assert all along. Twelve consecutive `--cover` runs clean.

## [0.3.10] - 2026-09-11

### Added

- **`check_doc_sources.sh` now checks whether its own manifest is COMPLETE.** Everything it
  did before verified the sources that were listed; nothing verified that the list covered
  what this package's `docs/reference/` actually cites. A checker whose coverage nobody
  audits reports "all sources resolve" while saying nothing about the sources it was never
  told about.

  The gap was real: `dp_exchange_gemini` cited 22 distinct URLs and listed 12, leaving two
  genuine vendor documentation pages — the WebSocket streams introduction that
  `websocket-api-replacement.md` names as its source, and one of the four API specifications
  `endpoint-inventory.md` diffs — unchecked by anything.

  Two classes, reported separately, because only one can be judged mechanically:

  **UNLISTED** — cited on a host the manifest already names as documentation. Same vendor,
  same docs site, different page: near-certainly a source that belongs in the manifest.

  **UNKNOWN** — cited on a host the manifest does not name at all. Deliberately **not**
  assumed to be documentation, because most are not: `api.gemini.com`,
  `api.sandbox.webull.com` and `api.schwabapi.com` are venue APIs, and adding one here would
  put a live venue into a **weekly scheduled fetch**. D7 is explicit that a venue seeing a
  package poll it on a timer will rate-limit or block. These are listed for a person to
  classify and never auto-added.

  Non-blocking, like the rest of the script: it prints and does not change the exit code. An
  unlisted page is a gap in evidence, not a broken build.

- **All three of this package's scheduled checkers were run by hand for the first time, and
  they pass.** Every one of them had never executed: they are scheduled weekly for Monday
  and landed on a Tuesday, so no cron had come around. A checker nobody has watched run is a
  checker nobody has proved works — and running these found the manifest-coverage gap above,
  which is not the defect any of them was written to catch.

  No vendor drift: every cited documentation source resolves exactly as recorded, and the
  committed endpoint inventories match the vendors' current indexes.

## [0.3.9] - 2026-09-11

### Changed

- **CI runs `mix test --cover --warnings-as-errors`.** `mix compile --warnings-as-errors`
  already covered `lib/`, but test files are compiled by `mix test`, which had no such flag
  — so a compile warning in a test file was permanent and green. Together the two now mean
  no warning survives anywhere in the build.

  The argument is not tidiness. A handful of permanent warnings is exactly the noise a
  genuinely wrong one hides behind. The gap was found by running
  `script/check_dependency_floor.sh` by hand — a checker scheduled weekly that had never
  once executed, because it landed on a Tuesday and its cron is Monday — and reading what
  scrolled past. `dp_exchange_core` 0.3.2 fixes five such warnings in the shared conformance
  suite, two of which were real defects that made every venue package noisy.

  Verified by injecting an unused function into a test file and confirming the run aborts: a
  gate nobody has watched fail is a gate nobody has proved.

## [0.3.8] - 2026-09-11

### Changed

- **`dp_exchange_core` floor raised to `~> 0.3.1`.** Core 0.3.0 deleted
  `Core.DataProvider` and `Core.FeedBehaviour` — two contracts with zero implementers, one
  of which was a **second, competing definition of the venue interface** carrying every
  shape this family has since fixed (prices as strings, providers as strings, balances with
  no timestamp, a single quote timestamp, `{:error, String.t()}` flattening the
  refusal/error distinction). A venue author who found it first would have built all of
  those, plausibly, and every one would have compiled.

  **No code changes here**: this package referenced neither module. The floor moves because
  a pin of `~> 0.2.8` would not resolve 0.3.x — the pin doing its job, not a problem to
  route around — and because staying behind would leave this package on a Core that still
  ships the contradicting contract.

  Resolved and compiled against before the pin was written, per the rule this file's own
  dependency comment already records: a floor is only correct once it has been *resolved*,
  never once it has been reasoned about.

## [0.3.7] - 2026-09-11

### Added

- **This package now emits the `[:dp_exchange, :link, …]` telemetry the contract has
  documented since it was written.** `Core.Telemetry` said these are the events "every venue
  package emits"; there was not one `:telemetry.execute/3` call anywhere in the family for
  as long as the spec existed. `:telemetry.attach/4` against a name nobody emits **succeeds**
  — so a consumer wired a dashboard to it, got no error, and saw an empty panel, which reads
  as a venue with no traffic rather than as an unimplemented spec.

  `:link, :up` and `:link, :down` on the connection transitions, and `:link, :event` per
  frame with its wire size. The request and rate-limit events come free with
  `dp_exchange_core` 0.2.8, since every venue's REST goes through `Core.HttpClient` and every
  metered call through `Core.DefaultRateLimiter`.

  **The metrics channel is alongside the notice channel, never instead of it.** A
  `Core.Notice` is a condition a consumer must ACT on; telemetry is aggregate and lossy by
  design. A consumer that alarmed on a telemetry gauge would be acting on a channel
  documented as droppable, and one that graphed notices would be graphing something it is
  meant to handle.

  Two details worth stating, because both are places a plausible-looking number would have
  been wrong:

  A frame is counted **whether or not it parses**. The question the event answers is "is the
  venue sending", and a frame this package could not read is still a frame the venue sent —
  counting only what parsed would make a decoder bug here look like a silent venue.

  There is **no `:link, :reconnect_attempt`** from this package. It reconnects immediately
  and keeps no attempt counter, so the only number it could report is `attempt: 1`, every
  time — which renders a reconnect loop as an endless series of first attempts. That is
  worse than no event. `dp_exchange_schwab` tracks `login_failures` and does emit it.

### Changed

- **`dp_exchange_core` floor raised to `~> 0.2.8`**, which is where `Core.Telemetry`'s
  emitter functions live. A venue calling `:telemetry.execute/3` directly would be naming
  events by hand in five places — five chances to write `:link_up` instead of
  `[:dp_exchange, :link, :up]`, with the drift invisible, since a wrong name emits
  successfully and simply never reaches a handler — and would be using a transitive
  dependency it never declared.

## [0.3.6] - 2026-09-11

### Added

- **Back-pressure: a slow subscriber no longer gets an unbounded mailbox.** `Core.Venue`'s
  `subscribe/2` doc promised this from the day the contract was written, and no venue in
  this family implemented any of it — every one fanned out with a bare `send/2` and had
  never looked at a subscriber's mailbox. A consumer that stalled accumulated a mailbox
  until the node died, with no notice, no log line, and `coverage/1` reporting perfect
  health throughout, because the feed genuinely was delivering.

  Past a bound (default 10,000 queued messages, `:max_queue_len` at start) this feed stops
  sending to that subscriber and emits a `:degraded` notice naming it, the queue length and
  the bound — and a second `severity: :info` notice when it catches up. The pair brackets
  exactly the window a consumer has to reconcile from the pull endpoints.

  Implemented in `dp_exchange_core` 0.2.6 as `Core.Fanout`, shared rather than written five
  times. Three properties worth stating, because they are what make dropping acceptable at
  all: another subscriber that is keeping up is unaffected; `coverage/1` does not change,
  because it reports what the *venue* delivered to this package and not what this package
  forwarded; and **notices are never subject to the bound**, since the notice saying a
  subscriber is being dropped must not be the first casualty of that same subscriber being
  dropped.

  See `usage-rules.md`, "A slow subscriber gets dropped, and told".

### Changed

- **`dp_exchange_core` floor raised to `~> 0.2.6`, and this one is hard.** `Feed` calls
  `Core.Fanout.max_queue_len!/2` at `init/1` and `Core.Fanout.deliver/4` on every payload.
  Against a lower Core this package does not misbehave, it fails to compile — which is the
  good outcome.

- **The pid-or-registered-name subscriber resolution moved to `Core.Fanout.resolve/1`.** All
  five venues had written it identically since DpCryptoManagement's issue #15; the data path
  and the notice path now share one definition, so they cannot drift into disagreeing about
  what counts as a reachable subscriber.

## [0.3.5] - 2026-09-10

## [0.3.4] - 2026-09-10

### Fixed

- **`coverage/1` kept answering `:stream` for symbols the dropped link had been delivering,
  and this package carried the written argument for why that was fine.** `socket.ex` said
  `delivering` is left alone because a symbol that was streaming is "reasonably still
  covered a moment ago" until the resubscribe timer revives it *"or its own staleness ages
  it out of whatever freshness a caller applies downstream"*. That last clause was the one
  holding the argument up, and it was false: `coverage/1` returns `%{symbol() => route()}`
  and exposes no timestamp, so there is no freshness a caller can apply. The comment
  deferred to a mechanism that does not exist.

  Meanwhile `handle_disconnect/2` returns `{:reconnect, state}`, so the socket *process*
  survives a transport drop and no `:EXIT` ever reaches `isolate_crashed_shard/5` — the one
  path that did clear delivery records. A reconnect that restored the socket while the venue
  silently failed to restore some symbols left those symbols reported as `:stream`
  indefinitely: the 325-subscribed/174-delivering incident this callback was written for.

  `Socket` now reports which link dropped — beside the `:link_down` notice, not inside it,
  because a socket pid is this package's wiring and has no business in a `Core.Notice` that
  fans out to consumers — and `Feed` narrows coverage to exactly that shard's symbols and
  that shard's channel's kind. A `level2` drop does not erase a symbol's still-healthy
  `ticker` quote, the same isolation a crash already got. The shard keeps its entry and its
  socket, because that socket is reconnecting rather than dead.

  `dp_exchange_core` 0.2.5 writes the rule into `Core.Venue`'s `coverage/1` doc — observation
  is scoped to the current transport session — and records why it cannot be carried by a
  conformance assertion. All four streaming venues in the family had this wrong in the same
  way and are fixed in the same batch.

- **No published version was attributable to a changelog entry (dp-exchange-core issue
  #32).** Every entry in this repository's `CHANGELOG.md` sat under `## [Unreleased]` — in
  the **published tarball**, since `CHANGELOG.md` ships inside it — so a consumer could not
  tell which version introduced a breaking change, or whether they had already taken one.

  That mapping is load-bearing here rather than cosmetic. This family signals a breaking
  change with a **minor bump**, and those changes are repeatedly a refusal tuple or struct
  gaining a field: invisible to the compiler, and invisible to a test that pins the old
  shape. The reporting consumer's written upgrade procedure is *"read `CHANGELOG.md` for a
  `### Changed — BREAKING` section, then grep for every clause matching the old shape"* —
  which needs version → change. Without it, `### Changed — BREAKING` says *that* the shape
  changed and never whether they already have it.

  They gave two incidents from the same three days, and the difference between them is the
  whole argument: `dp_exchange_gemini` 0.1.42's refusal-shape change was found **after
  shipping**, by reading a fix comment, while `dp_exchange_webull` 0.4.0's was caught
  **before** — because that entry happened to name the version in its prose.

  **Two halves, because fixing only one would have let it recur immediately:**

  - **Going forward**, the release pipeline cuts a `## [x.y.z] - YYYY-MM-DD` heading itself,
    in the publish job and **before `mix hex.publish`** — a heading added after the upload
    would describe a tarball nobody can read.
  - **Retroactively**, the accumulated block now sits under a `## [<version>] and earlier`
    heading. Attributing each of ~1,600 lines to the exact release that carried it is
    archaeology; this restores the one fact a consumer needs from it — that none of it is
    pending — which is what the reporter suggested.

  The issue measured five packages, from their `deps/`. `dp_exchange_schwab` has the same
  defect and is not one of their dependencies, so it could not appear in their table: six
  instances, all fixed here.

## [0.3.3] and earlier - 2026-09-10

**Everything below this line is published.** Entries were accumulated under
`[Unreleased]` from the first release to `0.3.3`, so no reader could tell shipped work
from pending — dp-exchange-core issue #32. Attributing each entry to the exact version
that carried it would be archaeology across hundreds of releases; this heading restores
the one fact a consumer actually needs from it, which is that none of it is pending.

Releases from here on cut their own `## [x.y.z]` heading at publish time, so this is
the last block that will ever need a range.

### Documentation

- **`usage-rules.md` now answers the question a consumer actually has after 0.2.0: when is
  `venue_time` `nil` here?** The migration note said what the fields mean; it did not say
  what this venue does with them, which is the part a caller writes a branch for.

  **Never**, on this venue: every `Quote` and `OrderBook` parses a time the venue sent and
  fails closed when it cannot, so a `nil` branch here is dead code.

### Changed — BREAKING

- **`Core.Types.Quote` and `Core.Types.OrderBook` no longer carry `:timestamp`.** They carry
  **`:venue_time`** (the venue's own, `nil` where the venue publishes none) and
  **`:observed_at`** (when this package read it, always present). Requires
  `dp_exchange_core ~> 0.2.1`; this package's own version takes a minor bump to signal it.

  `:timestamp` was documented as the venue's own and "never invented", and two packages in
  this family could not keep that promise, because the frames they decode carry no venue time
  at all. With one field their only options were to lie or drop real data, and they lied.

  **This venue always had a venue time to give**, on every `Quote` and `OrderBook` it
  builds, so `:venue_time` carries exactly what `:timestamp` did and `:observed_at` is new
  information rather than a replacement. Nothing this package reports became less precise.

  The full reasoning, the three options weighed and the consumer's own argument for this one
  are in `dp_exchange_core`'s
  `docs/design/closed/2026-09-09_venue-time-and-observed-time.md`, announced and answered as
  dp-exchange-core issue #31. `Trade`, `Fill`, `Balance` and `OrderBookDelta` are unchanged.

### Added

- **`:channels` — `level2` can be opted out of (issue #1).** `active_channels/1` hardcoded
  both channels and ignored its argument, so a consumer that reads quotes and routes
  order-book depth over REST had no way to decline the book and paid for it anyway.

  The measured cost, from the consumer who filed it: at 406 pairs and
  `@default_level2_pairs_per_socket` of 30, **14 `level2` sockets** opened and maintained on
  top of the 5 `ticker` shards actually read — and **1,577,001 `OrderBookDelta` frames**
  decoded and delivered in a single boot for a payload with no wired consumer. Ignoring them
  on receipt saved nothing: the sockets were open and the frames were parsed before delivery
  either way.

  ```elixir
  children = [{DpExchange.Coinbase, credentials: creds, channels: [:quotes]}]
  ```

  The vocabulary is `capabilities().streamable`'s data kinds rather than this venue's
  channel strings, because `streamable: [:quotes, :order_book]` is what a consumer reads to
  decide — and it already read as though either could be requested alone. **Omitting the
  option changes nothing**, which is why the whole existing suite passed untouched.

  Two deliberate limits: the option **narrows, never widens** — `level2` is authenticated
  here, so a credential-less feed still carries `ticker` alone whatever it asks for, rather
  than producing a doomed subscribe. And an **empty list is refused at `init/1`**, because a
  feed subscribing to nothing reports permanent zero coverage, which is indistinguishable
  from a venue outage. An unknown kind fails there too, rather than being silently dropped.

### Added

- **`script/check_endpoint_inventory.sh`** — diffs the vendor's published Advanced Trade
  REST endpoint pages against `docs/reference/coinbase/endpoints-enumerated.tsv` weekly,
  via `.github/workflows/inventory-check.yml`. One HTTP request: this venue publishes no
  Advanced Trade specification, but its `sitemap.xml` lists one page per endpoint, so the
  set of those pages *is* the index.

  Deliberately **not** re-deriving the enumerated file. That file's method — reading each
  page's own `pageMetadata.openapi` field — meant fetching 806 pages, which is a reasonable
  thing to do once by hand and a rude thing to do to a vendor every week.

  The mechanism is the one `dp_exchange_core`'s vendor-change design doc settled on: across
  five vendors a *changelog* diff caught nothing and an **index diff** was the only thing
  that ever fired. It has since found a rate-limit table on `developer.webull.com` that had
  existed for weeks behind a five-times-too-permissive ceiling, and a withdrawn WebSocket
  channel on `developer.gemini.com`. Run against this venue it reports **51 endpoint pages,
  unchanged** — a clean baseline, which is the other thing a check is for.

### Documentation

- **"The vendor's rate-limit page could not be located" was a statement about the
  searcher, not the vendor — and it is now corrected with a real search behind it.**
  `capabilities/0`'s ceiling provenance said the page could not be found. That was true of
  three URL guesses and false of Coinbase: `docs.cdp.coinbase.com/sitemap.xml` lists 2,357
  pages, **eleven** of which are rate-limit pages, and they were listed there the whole
  time.

  All **84** Advanced Trade documentation pages were then fetched and searched. **Exactly
  one** carries any rate-limit text: the WebSocket page, at *8 per second per IP* for
  connections and unauthenticated messages alike. So the honest claim is much stronger than
  the old one — **there is no published Advanced Trade REST limit** — and it is the claim
  worth re-testing when the docs change, rather than an admission of not having looked.

  The ceilings themselves are **unchanged and still rank 3**: inherited from the prior
  adapter, not doc-derived (there is no document) and not measured (measuring a rate
  ceiling means deliberately exceeding a third party's). New reference file
  `docs/reference/coinbase/rest-rate-limits.md` records the method and the negative result
  so the next reader can re-run it rather than re-guess it.

  **Why this was worth doing at all**: the identical sitemap search on
  `developer.webull.com` found a per-endpoint rate-limit table that had existed for weeks
  while this family declared a ceiling five times too permissive there, on a venue whose
  documented penalty is a temporary IP block. "We could not find it" earns a second look.

- **The 8-per-second-per-IP figure is now cited by URL and watched.** It is load-bearing —
  `Feed`'s `@shard_spacing_floor_ms` of 125 ms is derived straight from it — and it now
  names the page it comes from and has a row in `doc-sources.tsv`, so a change to it is
  caught by the weekly check rather than by someone re-reading the comment.

### Fixed

- **Reads now carry `@call_timeout` explicitly, exactly as writes already did.** `coverage/1`,
  `coverage_by_kind/1`, `status/1` and `wanted/1` took `GenServer.call/2`'s implicit five
  seconds while every write named a generous one — the same asymmetry that turned a bounded
  delay into a dead caller in issue #28. Second line of defence, never the fix: a read that
  has to queue behind something should wait for it, not die of it.

- **The alias-catalogue fetch blocked every read on this Feed — dp-exchange-core issue
  #28's failure, on this venue.** `handle_info(:fetch_alias_map, …)` read the venue's whole
  `/market/products` catalogue over HTTP **inline**, and with `Core.HttpClient`'s documented
  defaults (30_000 ms per attempt, 3 attempts) that blocked this GenServer for up to about
  **ninety seconds**. `coverage/1` and `coverage_by_kind/1` are plain `GenServer.call/2`s on
  the five-second default, so a health check landing during the fetch did not wait, it
  **exited**, taking a consumer that reads it from its own `handle_call/3` with it.

  **Found by sweeping for the class rather than by it failing here** — the #30 reporter
  named the shape ("work done in the process that owes a reply") while describing something
  else, and this family has paid for it three times already (#16, #23, #28).

  The fetch now runs in a task and its result arrives as a message. A second
  `:fetch_alias_map` tick while one is in flight is dropped rather than starting a second
  catalogue read: two would race to write `state.alias_map`, with the loser silently
  overwriting the winner, and would double a request this venue's limiter is sized for one
  of. Exceptions are converted inside the task, because `Task.async/1` links and an
  unconverted raise would arrive as an `{:EXIT, …}` with no clause for it — leaving the
  in-flight marker pinned and every later tick dropped forever.

### Documentation

- **`Credentials`' moduledoc now says that the redaction wrap lives in `child_spec/1`, and
  that bypassing `child_spec/1` bypasses it.** Requested by the consumer who verified the
  dp-exchange-core #29 fix and then went looking for their canary in their own supervisor's
  state — and found it. Their supervision code builds the child spec itself
  (`start: {__MODULE__, :start_feed, [module, opts, pairs]}`) for a legitimate reason: a
  `Core.PollingFeed`-shaped facade defaults `subscriber` to `self()`, which resolves to the
  *supervisor* when `start_link/1` is called from `init/1`, so a different delivery target
  can only be set at `start_link` time. On that path `child_spec/1` never runs, their
  supervisor stores the raw map, and OTP renders the live key on the next crash exactly as
  before. **Upgrading does not fix it, because nothing from this package is on that path.**

  No code change: `wrap/1` and `wrap_opt/1` were already public, which was all that path
  needed. What was missing was anyone saying so — the natural assumption, "upgraded,
  therefore redacted", is wrong there, and assertion 22 cannot see it because it asks about
  `child_spec/1`'s own rendering. `dp_exchange_core`'s `usage-rules/auth.md` carries the
  full version, including the reshaping case that bit them: a host mapping its own key
  names into a venue's and returning a bare map re-introduces the leak in its own code,
  downstream of anything a package can reach.

### Fixed

- **Credentials were written to the log in cleartext by any crash — dp-exchange-core issue
  #29.** A supervisor stores the `{module, :start_link, [opts]}` MFA its child spec names,
  and OTP writes that argument list through `inspect/1` into the `Start Call:` line of the
  report it logs on **any** child termination. `:credentials` arrived as a plain map, so
  every crash printed the live secret in full. It needs no unusual conditions, it lands in
  ordinary application logs — the artifact most likely to be shipped to an aggregator or
  attached to a bug report — and it defeats credential hygiene upstream of it: a consumer
  can hold the key encrypted at rest and still have it written out in the clear. The
  reporting consumer found live keys this way and nearly pasted them into a GitHub issue
  while reporting a different bug.

  `child_spec/1` now wraps `:credentials` with `DpExchange.Coinbase.Credentials.wrap_opt/1`, and
  **the placement is the fix**: wrapping in `start_link/1` or `init/1` does nothing,
  because by then the supervisor above has already captured the raw list. Redacting the
  value rather than setting the `:sensitive` process flag is deliberate — that flag
  suppresses the whole report, including the stack trace that made the unrelated bug
  diagnosable. This keeps the report and removes only the secret. `dp_exchange_core`'s
  conformance suite gains **assertion 22** for exactly this, so it cannot come back here or
  arrive in a new venue.

### Added

- **`script/check_doc_sources.sh` and `docs/reference/coinbase/doc-sources.tsv`** — a weekly,
  non-blocking check that every vendor documentation page this package cites still resolves
  the way it did when a person read it. It records status and redirect destination and does
  **not** follow redirects or diff content: a permanent redirect is itself the change notice
  (this family lost a streaming API to one, announced by nothing else), while content
  diffing a rendered docs site would be red every week for reasons that are never the reason
  we care about. Built after auditing what would have caught each way five vendors'
  documentation turned out to be wrong — across that whole sample a *changelog* diff caught
  nothing, and an *index* diff was the only mechanism that ever fired. It earned itself
  immediately: on its first run in `dp_exchange_webull` it caught a cited page that 404s, and
  pulling that thread found a rate ceiling five times too permissive against that venue's own
  per-endpoint table. Scheduled Mondays 09:20 UTC via
  `.github/workflows/doc-sources-check.yml`, never on push, never in the publish chain.
  Documentation sites only — never a venue API, which tier 2's never-on-a-schedule rule
  still forbids.

  Three pages are tracked here, including the candles endpoint behind the `FOUR_HOUR`
  incident — a width the venue served and the adapter silently substituted `1h` for.

### Changed

- **`@default_shard_spacing_ms`: `5_000` → `1_000` — closes
  `docs/design/ideas/shard-spacing-headroom.md`, moved to
  `docs/design/closed/2026-09-09_shard-spacing-headroom.md` with this outcome.** The old
  value was inherited, unexamined, from the reference fix this package replaced — never
  derived from anything about this venue, the same way `@pairs_per_socket` (100) still is.
  Coinbase's own Advanced Trade rate-limits page documents WebSocket connections at 8 per
  second per IP, converting directly to a floor of `ceil(1_000 / 8)` = `125`ms; `5_000`ms
  was roughly forty times more conservative than that floor required.

  `1_000`ms is one connection per second — an 8x margin under the documented floor, not the
  floor itself (`500`ms, a 4x margin, was also considered and set aside for the larger
  one). The extra margin beyond the documented rate alone is deliberate: Webull's shards
  crash-looped this same week once abandoned sessions accumulated against an undocumented
  five-connection ceiling on that venue, and Coinbase documents a rate, not a concurrency
  cap — no concurrency cap is documented for it either, but "no documented cap" is not "no
  cap." At `1_000`ms, only a handful of this module's own connects are ever simultaneously
  mid-handshake for the 406-symbol/19-shard scope `feed.ex`'s own moduledoc discusses,
  against roughly two dozen that would be in flight at once at the bare `125`ms floor.
  Reasoned entirely from Coinbase's own documented rate-limits page — no live probe was
  run, per this repo's own testing-tier rules for a pure connect-rate number that already
  converts to an exact floor with nothing left to bisect.

  All four call sites that read `shard_spacing_ms` were traced before choosing: the
  initial connect stagger and `retry_missing_shards/1`'s reopen stagger both open
  brand-new sockets, a direct fit for the documented floor; the unconditional 60-second
  resubscribe walk staggers frames onto already-open sockets, kept on the same number both
  because Coinbase's own rate-limits page states its 8/second/IP ceiling covers connects
  and messages together and because `Socket.subscribe/4` blocks the `Feed` `GenServer`
  regardless of what the venue does with the frame; `next_resubscribe_delay/1` is a
  derived floor that has to track whatever the resubscribe walk actually uses. One number
  continues to do all four jobs — see `feed.ex`'s own moduledoc, "one spacing, several
  jobs," for the full reasoning kept alongside the code.

  For the 406-symbol scope, boot-to-full-`level2`-coverage drops from 90 seconds at the
  old default to 18 seconds at this one (a fivefold improvement — the 90-second figure
  itself corrects an earlier moduledoc approximation, `(14 - 1) * shard_spacing_ms`, that
  omitted the 5 `ticker` shards staggered ahead of `level2` in the same sequence; the true
  span is `(shard_count - 1) * shard_spacing_ms` over all 19 touched shards, verified
  against `reshard/1`'s actual position math). **This is a behaviour change for any
  consumer that has not set `shard_spacing_ms` explicitly**: this feed now reaches full
  coverage noticeably faster after boot and after any event that reopens shards. Pass
  `shard_spacing_ms: 5_000` to keep the old, more conservative pacing.

### Fixed

- **`Auth.jwt/2`'s two-minute CDP token expiry (`now + 120`) had no citation anywhere** —
  correct, but unlabelled, in a file where every other numeric venue claim carries one.
  Found by a family-wide sweep for the `@pairs_per_socket`/`@shard_spacing_ms` defect
  class this package's own `Feed` moduledoc already documents. Coinbase's own JWT
  Authentication page states "your JWT is only valid for a period of 2 minutes," and
  separately that this is the SDK samples' *default* rather than a server-enforced
  ceiling — now `docs/reference/coinbase/jwt-auth.md`, cited from `Auth`'s own `@doc`.
  No value changed.

- **BREAKING: `capabilities/0` declared `has_staking: false` (the default — the field was
  never set) while `stake/3` and `unstake/3` were already `:experimental` and genuinely
  reach Coinbase Prime.** Found by `dp_exchange_core`'s conformance-coverage audit, which
  added a cross-check (`Capabilities.new/1`, assertion 2 in the shared suite) requiring
  `has_staking` to agree with the six staking endpoints it summarises — the same rule
  already applied to `supports_order_preview`/`supports_order_replace`. Against Core
  0.1.71 this package's own contract suite failed 23 of 42 tests, every one of them the
  same `ArgumentError` raised inside `capabilities/0` itself, not 23 independent defects.
  Confirmed rather than assumed which side was wrong: `DpExchange.Coinbase.Prime`'s nine
  endpoints are real paths against `api.prime.coinbase.com`, signed with Prime's own HMAC
  scheme, reached from `stake/3`, `unstake/3` and this module's own
  `query_transaction_validators/3`, `claim_rewards/4`, `staking_status/4`,
  `unstake_status/4` and `preview_unstake_wallet/6` — not documentation describing a
  capability nobody wired up. `has_staking` is now `true`, at the same `:experimental`
  maturity as the rest of this `:0.x` package: the paths are read from Prime's own
  documentation, not probed live — this repository holds no Prime credential, and D7 tier
  4 (money-moving) is answered in production by a consumer, never by a test here.
  `measured_against` says so explicitly. **This is a behaviour change for a consumer
  routing on `has_staking`**: it used to read `false` and now reads `true`, honestly,
  for a venue that has always been able to move money into and out of a staked position
  through this package. `get_staking_rates/1`, `get_staking_balances/1`,
  `get_staking_rewards/1` and `get_staking_history/1` stay `:unsupported` in
  `venue_does_not_serve/0` — that reasoning is about their own shape (no published rate
  schedule, a status endpoint naming one wallet rather than every position, a rewards
  claim being a write not a report, no history endpoint at either scope) and `has_staking`
  becoming `true` does not reopen it. The same defect class already fixed in
  `dp_exchange_gemini` (`has_staking: false`/`supports_margin: false` beside six staking
  and three margin endpoints already `:experimental`).

- **BREAKING: three defects in `level2`'s unsubscribe-before-subscribe reconcile, all
  found by re-tracing the mechanism as a whole rather than as the sequence of fixes that
  built it, none caught by the existing suite.** (1) A vanishing shard's stranded
  unsubscribe could be recorded and discarded in the same `reshard/1` call —
  `drop_unwanted_shards/3` dropped `state.pending_unsubscribes[key]` unconditionally for
  every shard no longer wanted, including one `strand_unsubscribe/7` had just populated
  moments earlier, or one an in-flight deferred reconcile would populate a moment later —
  silently contradicting the notice text's own promise that it would be "picked back up
  on the next unconditional resubscribe cycle." (2) An ORDINARY reconcile
  (`subscribe/2`, `unsubscribe/2`, `update_symbols/2`) never consulted
  `state.pending_unsubscribes` at all — only the 60-second `:resubscribe` tick did — so a
  shard carrying one unconfirmed release could accept a plain additive subscribe for an
  unrelated new symbol on the very next ordinary call, the "quiet overflow"
  DpCryptoManagement's own probe 2 describes, reached through the path this whole design
  exists to close. (3) `isolate_crashed_shard/5`'s reopen and an ordinary reconcile's own
  recovery of the same now-missing shard key could race: the deferred
  `{:open_shard, _, _}` handler always opened a fresh socket unconditionally, so whichever
  attempt's `put_in` ran last won `state.shards[key]`'s slot and the other's socket —
  still alive, still linked, still holding a live venue subscription — was leaked, never
  referenced by this module again. `drop_unwanted_shards/4` now only drops a vanishing
  shard whose release is confirmed clear; `reconcile_shard_in_place/8` folds
  `pending_unsubscribes` into what it treats as "current" on every reconcile, not only the
  60-second cycle; `handle_info({:open_shard, _, _}, _)` now no-ops if the key already
  exists rather than opening a second socket. Breaking in the narrow sense that a shard
  whose vanishing release is still pending, or whose newly-added symbol was withheld
  behind one, now behaves differently (correctly) than before — no public API changed.

- **A crash of `Feed` or `Socket` printed the CDP `api_key`/`api_secret` pair in
  cleartext, in OTP's own crash report.** Both processes hold `:credentials` for their
  entire lifetime — `Feed` to keep resharding and resubscribing, `Socket` to sign every
  authenticated `subscribe/4` — and both stored it as a bare map field in `GenServer`/
  `WebSockex` state. OTP's default crash report prints a process's state in full on
  termination; a plain map prints every key it holds, secrets included. Verified by
  crashing an equivalent process holding `%{api_key: "...", api_secret: "..."}` as a bare
  state field and reading the resulting log line back — the key pair came back in
  cleartext. `Process.flag(:sensitive, true)` was tried as an alternative and does not
  help: the same crash, with the flag set, printed the same cleartext state; it disables
  tracing, not crash-report formatting. Now both processes wrap the pair in
  `DpExchange.Coinbase.Credentials`, a struct whose `Inspect` is derived with `except:`
  naming both fields, at the point credentials enter state — nowhere else in either
  module changes, because a struct is a map and `Auth.jwt/2`'s
  `%{api_key: k, api_secret: s} = credentials` still binds the real values inside the one
  function that has to sign with them. Re-verified against a real crash of the new shape:
  the log line now reads `credentials: #DpExchange.Coinbase.Credentials<...>`. See
  `Credentials`'s moduledoc for the full mechanism, including why it also closes a second
  leak (a `FunctionClauseError`'s printed argument list goes through the same `Inspect`
  protocol as a crash report's state).

- **A shard's socket crashing took the whole `Feed` down with it, silently discarding
  every subscription this feed had ever been given.** `Socket.start_link/1` runs inside
  `Feed`'s own `handle_call`/`handle_info` (`get_socket/1`), which links every shard's
  socket to `Feed` the way `start_link` always does. `Feed` never called
  `Process.flag(:trap_exit, true)`, so an abnormal socket exit — a decode bug raising
  inside a WebSockex callback, or anything else that kills the socket pid — sent an
  untrappable `EXIT` signal along that link and crashed `Feed` too. `DpExchange.
  Coinbase.Supervisor` then restarted `Feed` from the *static* `opts` it was given at
  tree-start, which never carry a consumer's later `subscribe/2` calls: one shard's bug
  cost every symbol this feed was ever asked for, not just the shard that broke. Found by
  a 2026-09-07 supervision audit — proven by linking a real process into a running `Feed`
  the way `get_socket/1` does and killing it with `Process.exit(pid, :kill)` (not
  `:normal`, which a non-trapping process ignores), which crashed `Feed` before this fix
  and does not after.

  `Feed` now traps exits and isolates a crashed socket to the one shard it belonged to:
  only that shard's symbols lose coverage, only the `data_kind()` that shard's channel
  carries is cleared from `coverage/1`/`coverage_by_kind/1` (a `level2` crash no longer
  erases a symbol's still-healthy `ticker` quote), a `:link_down` `Core.Notice` reports
  the crash, and the shard reopens immediately rather than waiting out the next
  `:resubscribe` tick (up to 60s by default). Every other shard, on other sockets, is
  untouched.

- **BREAKING: `supported_order_types` and `supported_time_in_force` were both `[]` while
  `{:place_order, 3}` is `:experimental` and `Rest.order_configuration/1`'s own
  `@configurations` cross-product builds three order types across four time-in-force
  values.** `Capabilities.new/1` validates the *contents* of these lists but never that a
  venue with an active `place_order/3` declared anything, so two empty lists passed every
  check. Now `supported_order_types: [:market, :limit, :stop_limit]` and
  `supported_time_in_force: [:ioc, :fok, :gtc, :gtd]` — read directly off
  `@configurations`, not invented. `:stop` and `:post_only` are deliberately absent:
  the venue's cross-product has no `:stop` entry (only `:stop_limit`) and Advanced Trade's
  order endpoint has no post-only flag. Found by a cross-package audit;
  `dp_exchange_robinhood` defaulted the same two fields the same way for the same reason.

- **`child_spec/1` did not declare `type: :supervisor`, so OTP defaulted it to `:worker`**
  — which also defaults `:shutdown` to `5_000`ms instead of `:infinity`. A consumer
  terminating this child gave the whole nested tree (socket shards, rate limiter, and
  everything under them) only five seconds to shut down gracefully before `:kill`, rather
  than letting it unwind on its own terms. Invisible to any single-package review, and
  found only by diffing `child_spec/1` across all five venue packages against each other;
  `dp_exchange_schwab` was the only one that already declared it.

- **`get_top_of_book/2` answered a missing local credential with `{:refused, :missing_credentials}`** — in the real `Rest` client and in `Fake` alike — even though the credential never left this process and nothing at Coinbase ever saw a request to decline. `DpExchange.Core.Venue`'s own moduledoc reserves `:refused` for the venue's own permanent word about a request it actually received; a locally-detected precondition is an `:error`. Found by a cross-package audit: Gemini, Robinhood and Schwab's real facades already used `{:error, {:missing_credentials, venue}}` for this exact condition — this package and Schwab's `Fake` (see that package's own changelog) were the two hold-outs. Now `{:error, {:missing_credentials, :coinbase}}`, matching the rest of the family.

- **A credential that could not sign produced an unauthenticated request that was actually
  sent — on write endpoints, `place_order/3` included.** `Auth.rest_headers/4` was written
  as `Core.HttpClient`'s 4-arity auth hook, which may only return a header list and has no
  way to say "abort, do not send". So on a signing failure it returned the content-type
  header alone and documented that "the caller decides whether an unauthenticated request
  is acceptable". **No caller ever decided**: `Rest.request/5` and `Rest.json_request/5`
  both handed the result straight to `HttpClient.request/5` without checking whether an
  `Authorization` header came back.

  For a public market-data `GET` that was harmless — Coinbase serves those anonymously.
  For `json_request/5` there is no public path: every caller of it is a write, so a
  malformed `api_secret` turned a live order into an unauthenticated POST that the venue
  answered with an opaque `401`, which reads as a credential problem *at Coinbase* rather
  than a malformed key here. That is precisely the failure the function's own moduledoc
  existed to prevent, produced by the mechanism documenting it.

  `Auth.rest_headers/4` now returns `{:ok, headers} | {:error, reason}` and both request
  paths gate on it with `with`, the way every other venue package in this family already
  gated on its own `Auth.headers`. The `nil`-credentials branch is unchanged and is not
  this case: a call made deliberately without credentials still takes the public path.

  The test suite was green throughout, because the fixtures used an `api_secret` of
  `"-----BEGIN EC PRIVATE KEY-----"` — unparseable, and therefore never signing anything.
  Every fixture now carries a real 32-byte Ed25519 seed, so the suite exercises the
  signing path it was previously bypassing.

- **`Auth.jwt/2` raised `KeyError` on credentials it could not read**, rather than
  refusing by name. It read `credentials.api_key` unconditionally, so `nil`, `%{}` or a
  map assembled with a typo'd key crashed inside signing — reachable from every write
  endpoint through `Rest.json_request/5`, which carries no `nil` guard of its own, and
  from `Feed`'s unattended alias-map fetch. It now answers
  `{:error, {:missing_credentials, :coinbase}}`, the shape the other four venue packages
  in this family return for the same condition.

- **4xx statuses were recovered by searching the error message for `"404"`**, which was
  wrong in both directions. `Core.HttpClient`'s own moduledoc names that exact expression
  as the reason its `raw_status: true` option exists:

  - **False positive** — any 4xx whose *body* contained `"404"` (an order id, a price, an
    embedded vendor code) became `{:refused, :not_listed}`: permanent, never retried, for
    something that may have been transient.
  - **False negative** — a `400`, `401` or `403` contains no `"404"`, so a bad request or
    a **rejected credential** fell through to `{:error, message}` and read as
    possibly-transient. A rotated key was retried instead of refused.

  `Rest` now passes `raw_status: true` and matches the status exactly, as the other four
  venue packages already did. `404` remains `{:refused, :not_listed}`; `400`/`401`/`403`
  are now `{:refused, {:venue_error, status, message}}` carrying the venue's own words.

  One existing test asserted `{:error, _}` for a rejected credential while its own name —
  and `test_connection/2`'s moduledoc — both said refusal. Both were right; the assertion
  was pinning the bug.

### Changed

- **`capabilities/0` now declares `authenticated_streamable: [:order_book]`.** It was left
  at its `[]` default, which reads as "no streamed kind here needs a credential". That is
  not true: `Socket`'s `@authenticated_channels` names `level2`, and `Feed` subscribes
  `["ticker"]` without credentials and `["ticker", "level2"]` with them — so an anonymous
  consumer gets quotes and no book. A host asking whether it needed a credential before it
  could stream book data was told no, and would have learned otherwise from a book stream
  that never arrived.

### Added

- **`level2_pairs_per_socket` is now a supervision option**, not only the internal
  `@default_level2_pairs_per_socket` constant it defaults to:

  ```elixir
  children = [{DpExchange.Coinbase, credentials: my_credentials(), level2_pairs_per_socket: 25}]
  ```

  Default is unchanged — **30**, DpCryptoManagement's own live bisection against the real
  venue on 2026-09-06 (`n = 6/12/25/30` accepted, `n = 31/35/50/100` refused; adopted as
  the constant in `9139881`) — the measurement is not being re-opened, only made
  adjustable. A value below `1`, or a non-integer, fails `Feed.start_link/1` at start with
  an `ArgumentError` rather than being coerced. A value above `30` is honoured, not
  capped — with a `Logger.warning` naming the measured ceiling, its date, and the concrete
  risk: an oversized `level2` subscribe is refused by the venue WHOLESALE, losing that
  shard's entire coverage — and the socket SURVIVES the refusal (measured 2026-09-07, see
  the "corrected claim" entry below), which makes it quieter than a disconnect, not
  louder: no link-down, no reconnect, just a shard that silently never delivers.
  Capping it would have quietly defeated the option's own purpose, which is letting a
  consumer absorb a venue-side ceiling change without a package release; this repo has no
  way to verify such a change itself (tier-3, authenticated, live probing is out of scope
  for this repo — see the testing strategy). The default is deliberately **not** shrunk
  for headroom: `30` is the actual, located boundary, not a value merely bounded from
  below, and a consumer wanting margin below it can pass a smaller value themselves.
  `ticker`'s own 100-per-socket size gets no equivalent option — it has no known ceiling
  to tune against. See `feed.ex`'s own moduledoc, `"level2_pairs_per_socket — a
  supervision option"`, and `usage-rules.md` for the full reasoning
  (`DistortionPoint/dp-exchange-core` issue #22).

- **`shard_spacing_ms` is now a supervision option**, not only the internal
  `@default_shard_spacing_ms` constant it defaults to — the delay between opening each
  successive shard's socket, whichever channel it carries, and the same delay
  `reconcile_shard/7` now applies when reconciling several already-open shards in one
  `update_symbols/2` call:

  ```elixir
  children = [{DpExchange.Coinbase, credentials: my_credentials(), shard_spacing_ms: 1_000}]
  ```

  Default is unchanged — **5,000ms**, inherited from the reference fix this package
  replaced, the same way `@pairs_per_socket` (100) is. A negative value, or a
  non-integer, fails `Feed.start_link/1` at start with an `ArgumentError`, the same shape
  as `level2_pairs_per_socket`; `0` is NOT refused — `Process.send_after/3` accepts it
  without complaint, so there is nothing mathematically broken about it, only extreme (a
  connect burst, the exact hazard this whole file otherwise staggers to avoid).

  Coinbase's own Advanced Trade rate-limits page states WebSocket connections are limited
  to 8 per second per IP, which converts directly into a floor of `125`ms
  (`ceil(1_000 / 8)`) on this package's own connects. A value below that floor is
  honoured, not refused — this package cannot verify whether a faster pace is safe for a
  given consumer's own network position — but it logs a `Logger.warning` naming the
  documented floor, its source, and the concrete risk: connects tighter than the venue's
  own stated per-IP rate risk the connect-burst resets this package's own moduledoc opens
  with. See `feed.ex`'s own moduledoc, `"shard_spacing_ms — a supervision option"`, for
  the full reasoning, including why the 5,000ms default is left unmoved here even though
  it is roughly forty times more conservative than the documented floor requires
  (`docs/design/ideas/shard-spacing-headroom.md` records that as a non-blocking
  discovery, not acted on).

  This option exists first for this package's own test suite: five sharding tests in
  `feed_test.exs` existed to prove staggering happened and could previously only do that
  by waiting out the real production delay — 45 of the suite's roughly 51 seconds, across
  five tests. They now inject a small value and prove the same relative ordering and that
  a real delay was applied, rather than sleeping through the production default.

### Changed

- **BREAKING: `Socket` no longer maintains a `level2` order book. An `update` frame now
  delivers `dp_exchange_core`'s new `Types.OrderBookDelta`, not a full `Types.OrderBook`.**
  A consumer that used to receive a rebuilt `Types.OrderBook` on every `l2_data` frame —
  including a single-row `update` — now receives a `Types.OrderBook` only on `snapshot`
  (once per subscribe/resubscribe) and a `Types.OrderBookDelta` on every `update`: the
  venue's own changed rows, in the venue's own order, both sides interleaved exactly as
  the frame carried them, in a flat `levels :: [{side, price, quantity}]` list rather
  than split into `bid_levels`/`ask_levels`. **A consumer wanting a maintained book now
  builds and holds it itself.** This is not presented as a performance improvement — it
  is the removal of state this package was never supposed to hold. See
  `dp_exchange_core`'s `docs/design/closed/2026-09-06_stop-maintaining-books-in-packages.md`.

  **Why:** holding the book cost 65–110 ms per delta at the book size DpCryptoManagement
  measured live for `BTC-USD` (~22,800 bid / ~21,100 ask levels, issue #22), later
  optimised to ~6.6 ms — but that work ran on the same single-threaded process
  responsible for `WebSockex.send_frame/2`, so a socket busy rebuilding a book it was
  never asked to keep could not service its own sends, which is the `:send_timeout`
  behind issue #22. Maintaining state this package was not supposed to hold is what broke
  the connections it was supposed to keep; this change removes the work rather than
  making it faster a second time.

  **A `quantity` of zero still means the level ceased to exist, not a price of zero** —
  carried through completely unresolved now, since resolving it would itself be
  state-keeping.

  **Reconnect reconciliation is now the consumer's job, not this package's.** A dropped
  and resumed connection does not promise the deltas after it are contiguous with the
  deltas before it. `subscribe_notices/1`'s existing `:link_down`/`:link_up` pair
  brackets where a gap may fall; neither that notice nor anything else reconstructs a
  missing delta. The correct response to `:link_up` is to re-pull `get_order_book/2`
  (unaffected by this change) or accept the venue's own fresh `snapshot` on resubscribe —
  not to keep applying deltas across a gap. Coinbase's `level2` channel publishes no book
  sequence number, so `:sequence` on both types is always `nil` here.

  `Socket`'s `books` state, `apply_book_event/3`, `apply_book_row/2`, `update_level/4`,
  `remove_level/3`, `deliver_book/3` and `price_key/1` are all gone, along with
  `bench/order_book_resort.exs`, which benchmarked work that no longer exists.
  `Feed.payload_kind/1` now maps `%Types.OrderBookDelta{}` to `:order_book`, the same
  `data_kind()` a full `%Types.OrderBook{}` gets — `coverage_by_kind/1` answers "is book
  data arriving", not "in what shape", and the struct type itself already tells a caller
  which shape it is holding.

  **Also dropped, deliberately, as part of the same change:** the exact-scaled-integer
  precision check `price_key/1` used to enforce (refusing a price with more than 8
  decimal digits) existed only to support the `:gb_trees` ordering key that mechanism
  needed — it was never an independent business rule. Sorting a snapshot's own rows via
  `Decimal.compare/2` needs no such key and has no rounding step to guard against, so a
  price at any precision the venue sends now passes through unchanged, the same as every
  other decimal field this module decodes. Likewise, two numerically-equal,
  differently-scaled prices in one snapshot (`"1.5"` and `"1.50"`) are no longer folded
  into one last-write-wins level — that folding was an accidental side effect of the old
  map-keyed implementation's own key, never a documented venue behaviour (unlike the
  8-decimal `quote_increment` finding, this had no live measurement behind it), and
  silently choosing a winner between two rows is itself the kind of substitution this
  family refuses. Both rows now pass through as the venue sent them.

### Added

- **Five of Coinbase Prime's nine staking endpoints are now reachable from the facade
  — `dp_exchange_core`'s new "internal wiring" conformance assertion (assertion 16)
  caught them as built and never called from this package's own `lib/`.**
  `DpExchange.Coinbase.query_transaction_validators/3`, `staking_status/4`,
  `unstake_status/4`, `claim_rewards/4` and `preview_unstake_wallet/6` now delegate
  straight to the matching `DpExchange.Coinbase.Prime` function, the same pattern
  `stake/3` and `unstake/3` already used for the other four. None of these map onto a
  `dp_exchange_core.Venue` callback — `staking_status` answers a narrower question than
  `get_staking_balances/1` would, `claim_rewards` is a write where that callback wants a
  read, and `query_transaction_validators`/`preview_unstake_wallet` have no generic
  analogue at all — so they are Coinbase-specific facade functions, the same shape as
  the existing futures and portfolio extras (`list_futures_positions/1`,
  `get_portfolio_breakdown/3`, and friends). `venue_does_not_serve/0`'s own
  documentation already claimed these were "reachable as `Prime.X`"; that claim is now
  true through the facade as well, not only by reaching past it into an internal module.

- **`coverage_by_kind/1` implemented — Coinbase is the motivating case for
  `dp_exchange_core` 0.1.48's new optional callback.** `coverage/1` answers "is
  anything arriving for this symbol" by counting any payload at all, so a `level2`
  book update counted identically to a `ticker` quote. That blindness is not
  hypothetical: `level2` delivered upward of 11,000 frames across 406 subscribed
  symbols while `ticker` stayed dark on all but a handful, and `coverage/1` still
  answered `:stream` for all 406 — correct by its own definition, and exactly why
  DpCryptoManagement's issues #20 and #22 stayed unpinned for days.

  `Feed`'s `delivering` map now tracks `%{symbol => %{kind => timestamp}}` instead of a
  bare timestamp, keyed off which `Core.Types` struct actually arrived
  (`%Types.Quote{}` → `:quotes`, `%Types.OrderBook{}` → `:order_book`) — never off this
  venue's own channel names, which stay internal. `coverage_by_kind/1` on
  `DpExchange.Coinbase` and `DpExchange.Coinbase.Fake` both satisfy the union
  invariant `dp_exchange_core`'s conformance suite now checks whenever a venue exports
  this callback: the symbol keys across every kind exactly match `coverage/1`'s own
  keys, and every kind reported is one `capabilities().streamable` declares. The fake
  reports everything under `:quotes` only, honestly — `subscribe/2` never synthesises
  an order book, and claiming `:order_book` coverage it cannot back would be the
  "differently capable" divergence this fake's own moduledoc forbids.

  Bumped `dp_exchange_core` from `~> 0.1.36` to `~> 0.1.48` to pick up the callback.

- **`Fake` wired to `Core.FakeInjection` — DpCryptoManagement's issue #14.** Every
  function with a real success path (not an unconditional `Venue.not_supported()`) now
  checks a queued or always-set outcome first: `get_price/2`, `get_top_of_book/2`,
  `get_historical_prices/4`, `get_order_book/2`, `get_trades/2`, `quantization/1` and
  `close_position/3` support per-symbol targeting; every other real function (bulk
  reads, account/portfolio/conversion calls, order placement, cancel/get/list, previews
  and edits) supports whole-call injection. `subscribe/2`, `unsubscribe/2` and
  `update_symbols/2` are deliberately not wired — each takes a symbol list in one call,
  which whole-call injection cannot express partial failure for; neither is `coverage/1`
  or `subscribe_notices/1`, both local bookkeeping that always succeeds by construction.

  **No credential-bypass mode here.** Unlike `DpExchange.Robinhood.Fake` (the reference
  implementation), this fake has no central credential check to bypass — most functions
  never inspect `credentials` at all, an existing gap this wiring does not change.
  See `docs/design/2026-09-04_webull-sharding-and-fake-injection.md` §3.6/§3.7 in
  `dp-exchange-core`.

- **`get_market_overview/1` and `list_instruments/1` are implemented —
  DpCryptoManagement's issue #10.** Both sat behind `Venue.not_supported()`, one filed as
  a genuine venue absence (`@venue_does_not_serve`) with no per-item comment explaining
  why, against `get_symbols/1` already calling the exact bulk endpoint
  (`/products`/`/market/products`) that carries all of it. Live-verified: the response
  Coinbase actually returns names `price`, `price_percentage_change_24h`, `volume_24h`,
  `high_24h`, `low_24h`, `status` and `product_type` per product, and `get_symbols/1` kept
  only `product_id`. Both new functions read the same response `get_symbols/1` already
  fetches — via a shared `fetch_products/1` — rather than a second request.

### Removed

- **`Feed.pairs_per_socket/0` and `SymbolFormat.mapping/0` deleted — both were public
  getters over a module attribute with no caller anywhere in this package's own `lib/`,
  the other shape
  assertion 16 exists to catch.** `Feed`'s own moduledoc already says sharding details
  "never reach the facade" — `@pairs_per_socket` is consulted directly by `shards/1`,
  the function that actually shards, and stays; the accessor was consulted only by a
  test asserting the same number `shards/1`'s own tests already prove through behaviour.
  `SymbolFormat.mapping/0`'s doc claimed it existed "so the conformance suite can drive
  `CanonicalPair` with it," but `dp_exchange_core`'s conformance suite calls only
  `to_canonical_symbol/1` and `to_exchange_symbol/1` (the actual behaviour callbacks) —
  it never called `mapping/0`, and neither did anything else outside this package's own
  test suite. **Breaking**, for the two functions removed; neither was part of the
  `Venue` behaviour or documented as consumer-facing in `usage-rules.md`.

### Fixed

- **Corrected claim: a single oversized `level2` subscribe does not close the socket. It
  is refused wholesale, and the socket survives — which is worse to detect, not better.**
  Same issue #22. The `level2_pairs_per_socket` warning and
  `docs/reference/coinbase/level2-session-limit.md` used to leave this open: the
  2026-08-26 incident recorded the refusal closing the socket, but the 2026-09-07
  cumulative-overage probe (see the entry below) showed a refusal that did NOT close it —
  and nobody had re-run the *single*-oversized shape since 2026-08-26 to know whether that
  distinction mattered. **DpCryptoManagement ran it, 2026-09-07:** one socket,
  `Socket.subscribe/4` for `n = 30` (accepted, `books=30`), then `n = 60` and `n = 120`
  (both REFUSED — `rate_limited`, `books=0`, nothing delivering), in both ascending and
  largest-first order; `Process.alive?/1` stayed `true` through a 40-second drain after
  every refusal, no `:DOWN` on a monitor, either ordering.

  The refusal is wholesale (the whole shard's coverage is lost, not truncated to the
  first 30) and the socket survives (no disconnect at all) — the identical shape the
  cumulative-overage probe already showed, so the two readings this package could not
  choose between turn out to be the same behaviour. The 2026-08-26 incident record is
  kept, dated, as unexplained rather than overturned: this measurement could not
  reproduce it, and neither this package nor DpCryptoManagement knows why. **The risk is
  restated as more dangerous to notice, not less:** a closed socket announces itself
  through a disconnect and a reconnect; a refusal on a socket that stays alive announces
  nothing beyond the `:rate_limited` `Core.Notice` `Socket`'s `error_kind/1` already
  emits — liveness looks perfect, and the oversized shard simply never delivers.
  `coverage/1` / `coverage_by_kind/1` are the only things that reveal it, unchanged by
  this correction: both already report only symbols that actually delivered a payload.

  The consumer's first attempt at this probe hit a harness defect worth recording for
  future probing with this package's own `Socket`: tearing a socket down with
  `Process.exit(socket, :normal)` is ignored by a process not trapping exits, so
  "closed" sockets stayed alive and leaked into the next attempt's count; fixing that to
  `:kill` then killed the probe itself, because `Socket.start_link/1` links the socket to
  its caller — `Process.unlink/1` first was needed. Recorded, dated and attributed, in
  `docs/reference/coinbase/level2-session-limit.md`.

  `lib/dp_exchange/coinbase/feed.ex`'s moduledoc (the `level2_pairs_per_socket` section
  and its `validate_level2_pairs_per_socket!/1` warning text), `usage-rules.md`, and
  `docs/reference/coinbase/level2-session-limit.md` are all updated; no code behaviour
  changed, only the documented and logged claim. No new `Core.Notice` was added:
  `Socket`'s existing `:rate_limited` notice already names the venue's own refusal
  message verbatim, which already carries this specific cause — a second notice would
  duplicate one already firing.

- **`Socket` full-re-sorted BOTH sides of the maintained level2 book on EVERY `l2_data`
  frame, including an `update` changing a single price level** —
  `dp_exchange_core`'s `docs/design/2026-09-06_order-book-resort-cost.md`. Measured at
  the book size DpCryptoManagement reported live for `BTC-USD` (issue #22, ~22,800 bid
  / ~21,100 ask levels): one update frame cost 62–110 ms across repeated runs in this
  repo (`bench/order_book_resort.exs`) — a ceiling of roughly 9–16 book updates/second,
  maximum, on a socket a shard shares across up to 100 symbols. Stated as a hypothesis
  in the design, not a conclusion here: this is very likely a major part of why
  `ticker` starves whenever `level2` is delivering broadly in #22, since the
  single-threaded socket could never idle long enough to service the `ticker`
  subscribe inside `FrameSender`'s 5-second window — but that causal claim is only
  confirmed by this fix changing behaviour on their node, not by anything measured
  here.

  Each side's `%{Decimal => Decimal}` map is now a `:gb_trees` tree keyed by the price
  scaled to an exact integer (`10^8` — verified 2026-09-06 against Coinbase's own
  public `GET /api/v3/brokerage/market/products`: the smallest published
  `quote_increment` across all 931 products is `0.00000001`, 8 decimal places, and no
  product's own `price` field carries more precision than that either), carrying the
  original `Decimal` as the tree's value. Delivery is now an ordered traversal —
  `Enum.sort_by/3` no longer runs anywhere in the per-frame path. Measured against the
  same book size, repeated runs in this repo: the same one-update-frame cost fell to
  0.9–2.9 ms (roughly 345–1075 updates/second, maximum), and the isolated bids-only
  sort/traversal fell from 49–83 ms to 0.5–6.2 ms. Run
  `mix run bench/order_book_resort.exs` to reproduce on any machine.

  A price that cannot be represented exactly at that scale is refused and reported
  through the same `:data_quality` notice path as any other unparseable row, rather
  than rounded — no real Coinbase price has needed this path so far, but the family's
  own rule against silently substituting a nearby value applies here too. One
  behaviour is deliberately NOT identical to the map-keyed implementation: two
  numerically-equal, differently-scaled price strings (`"1.5"` and `"1.50"`) used to
  become two map entries — two "levels" at one price, because `%Decimal{}` structs
  compare unequal by field even when `Decimal.equal?/2` says they are the same number
  — and now collapse into one, last-write-wins. That was a latent defect in the
  map-keyed version, found and fixed here rather than a behaviour changed as a side
  effect; everything else observable — order, `Decimal` values, count, the
  `Core.Types.OrderBook` struct itself — is unchanged, and is asserted so against a
  reference reimplementation of the old approach in `socket_test.exs`.

- **The alias-map fetch added for issue #22 was throttled by the caller's OWN rate
  limiter at boot and never retried, disabling attribution for the life of the process —
  DpCryptoManagement's issue #26, a regression in a fix this package shipped.**
  `Feed`'s default `alias_map_source` called `Rest.get_alias_map/1` without
  `rate_limit_blocking: true`, so it went through fail-fast `check/3` instead of blocking
  `acquire/3`. The fetch is scheduled off the first `subscribe/3`, which for any real
  consumer **is** boot — the single most contended moment for their own limiter
  (universe discovery, catalogue reads and market overviews all landing at once) — so it
  was scheduled into exactly the window most likely to throttle it. One throttled call
  there, on code that never retried, was permanent: `state.alias_map` stayed `%{}` for
  the life of the process. Measured live: 406 pairs requested as `-USDC`, delivered as
  `-USD`, overlap 5 — `coverage_by_kind/1` and the consumer's own tracker each reporting
  a truthful, and wildly different, count, precisely the situation the issue #22 fix
  existed to end.

  **This is the third instance of one family-wide pattern** — `dp_exchange_robinhood`'s
  issue #16, this package's own issue #23 sweep, and now this: a background call with
  nothing waiting on it, failing instead of waiting, while `Core.HttpClient`'s own error
  message names the fix in its text ("callers that can wait should set
  `rate_limit_blocking: true`"). The issue #23 sweep audited every REST call site in this
  package and missed this one, because the alias-map fetch's own HTTP path was mistaken
  for its sibling WebSocket resubscribe path, which genuinely has no rate-limited replay
  to default. That recurrence is worth more than any one of the three individual fixes:
  the same shape of gap keeps landing at the one call site nobody thought to re-check.

  Three changes, all in `Feed`:

  1. `rate_limit_blocking: true` is now set unconditionally on the fetch, by a new
     `default_alias_map_source/2` that also forwards `:limiter`, `:plug`, `:timeout`,
     `:retry_attempts`, `:retry_delay` and `:weight` from `start_link/1`'s own `opts` —
     the same allowlist shape `Rest`'s own request pipeline uses.
  2. Blocking removes the self-throttle as a failure mode but not every failure: the
     limiter's own bounded wait can still time out. `transient_alias_map_failure?/1`
     classifies that one case as worth retrying — the identical request can reasonably
     succeed once the bucket has drained further — and treats everything else (an
     unrecognised response shape, a refused request, an unclassified reason) as
     permanent, matching `transient_subscribe_failure?/1`'s own default-to-permanent
     stance one section up. Retries are bounded (`@max_alias_map_retries`, backed off by
     `@alias_map_retry_delay_ms`, both overridable for a test's benefit) rather than
     looped forever.
  3. **The degraded-attribution notice was unreceivable by construction, also part of
     issue #26.** The fetch is scheduled from `subscribe/3`; a consumer calling
     `subscribe_notices/1` afterward — the ordinary sequence — could register only after
     the fetch had already failed and fanned out to zero subscribers. A notice
     announcing a *persistent* degraded state that can only ever fire in the one window
     before anyone could be listening is worse than no signal: it looks like a working
     alarm that never rings. Fixed by replay, not by moving the emission earlier (this
     file already learned that moving-the-window lesson once, with
     `next_resubscribe_delay/1`'s per-tick storm): `alias_map_status` and the reason that
     produced it now persist in state, and `subscribe_notices/1` replays the identical
     notice to a newly-registered subscriber whenever it finds the state already
     `:unavailable` — once per new registration, never on a timer, and never re-sent to a
     subscriber who already has it.

  New tests in `feed_test.exs` drive the real fetch pipeline end-to-end for the first
  fix — a real, named `Core.DefaultRateLimiter` with its sole token already spent, behind
  a fake `:plug` response, proving `rate_limit_blocking: true` actually reaches
  `Core.HttpClient` rather than merely surviving being typed into an allowlist — plus the
  transient-retries-and-succeeds, permanent-fails-once, bounded-exhaustion and
  late-notice-subscriber cases, all against the default `alias_map_source` codepath or a
  controlled stand-in, none against a guessed `Process.sleep/1` duration.

- **An empty `pricebooks` array from `/best_bid_ask` was read as the venue naming a
  product not listed, and there is no evidence this venue has ever said that this way —
  audited alongside DpCryptoManagement's issue #25 (`dp_exchange_robinhood`'s confirmed
  instance of the same substitution).** `get_top_of_book/2`'s `{"pricebooks" => []}` clause
  turned a 200 with an empty array into a permanent `{:refused, :not_listed}` — permanent
  because `Core.PollingFeed` reports a refusal once and never retries it.

  Probed live 2026-09-06 against the closely related, unauthenticated
  `/market/product_book` (same pricebook data, one product per call instead of a batch): a
  product this venue has never listed answers `404 {"error":"NOT_FOUND","error_details":
  "valid product_id is required"}`; a product it delisted but still recognises
  (`/market/products/{id}` still answers 200) answers a *different* `404
  {"error":"NOT_FOUND","error_details":"no pricebook found"}`. Neither is a 200 with an
  empty array, and no online product checked (923 listed, spanning the lowest-volume
  pairs) ever returned one either. This venue's own convention for "no book" is a
  distinguishable non-2xx statement. `/best_bid_ask` takes a *list* of `product_ids` and
  answers one pricebook per product it can — an ordinary batch-API shape is to omit an
  entry it cannot answer rather than fail the whole request, which collapses "never
  listed" and "listed but delisted" (two states the sibling endpoint tells apart) into one
  indistinguishable silence, and says nothing about a real, momentarily bookless product
  either.

  The empty-array clause now returns `{:error, :empty_result}` — retryable, the same shape
  a 500 already produces. A genuine venue statement (a 404, this venue's own convention)
  still reaches `{:refused, :not_listed}` through the existing `classify/1` path, which
  this change does not touch. New tests in `rest_test.exs` and `order_book_test.exs` cover
  both: an empty array is retried, and a genuine 404 is still refused.

- **A timed-out channel subscribe was logged and thrown away — no retry until the next
  60s tick reproduced the identical failure, DpCryptoManagement's issue #22.**
  `FrameSender`'s own moduledoc says the whole point of turning a `send_frame` exit into
  `{:error, :send_timeout}` is that a slow socket becomes "a failed batch, which a caller
  can report and retry" — the retry half of that design was never wired into `Feed`. A
  `level2` subscribe triggers a full per-symbol book snapshot; the socket is
  single-threaded and cannot service the next `send_frame` while decoding it, so firing
  `ticker`'s subscribe `@channel_spacing_ms` later still landed inside that window on a
  100-symbol shard and blew the hardcoded 5s send window. Dropped, forever, since nothing
  re-attempted it before the next resubscribe cycle recreated the same busy socket.

  Measured live across a real ~400-symbol consumer, five boots over roughly 5.5 hours —
  the exact inversion this predicts:

  | state | quotes (`ticker`) | order_book (`level2`) |
  |---|---|---|
  | broken (4 boots) | ~5 / 406 | ~406 / 406, 11,000+ frames |
  | healthy (1 boot) | 400 / 406 | 6 / 406 |

  When `level2` got through broadly, its opening snapshot burst starved `ticker`; when
  the venue refused most `level2` subscriptions outright (its own per-session stream
  limit — see the "sharded" section above), `ticker` had the socket to itself and got
  everything. A lone `:send_timeout` on a `ticker` subscribe was also observed directly
  in an earlier run.

  `{:error, :send_timeout}` and `{:error, {:send_exit, reason}}` are now retried —
  transient, since the identical request can reasonably succeed once a busy or briefly
  gone socket catches up. `{:error, {:credentials_required, channel}}` is not: no amount
  of waiting supplies a credential that was never given, and it fails loudly on the first
  attempt instead of looping. The backoff reuses `@channel_spacing_ms` rather than a
  second, independently guessed number for the same busy-socket wait, bounded to two
  retries (three attempts total) — the whole chain resolves in at most 24s, well inside
  even the 60s default resubscribe cycle, so it can never stack fresh frames against the
  unconditional re-issue. Exhausting the retries, and the permanent-error path, both now
  emit a `Core.Notice` of kind `:coverage_change` in addition to the existing log — a
  channel that never subscribed is exactly the invisible half-dead feed this issue is
  about, and a `Logger.warning` alone gave a consumer no facade-level way to see it. A
  socket that dies between attempts is re-checked, not assumed alive, and simply stops
  the chain rather than sending into a corpse.

  Deliberately unchanged: `@channels` order (`level2` before `ticker`) and
  `@channel_spacing_ms` itself. Subscribing the lighter channel first is a plausible
  additional fix, but it is unmeasured and changing two things at once would make the
  next measurement uninterpretable — raised separately with the consumer instead.

- **`:rate_limit_blocking` was unreachable on every REST call this package makes —
  family-wide gap, DpCryptoManagement's issue #23.** `Core.HttpClient.check_rate_limits/1`
  reads this option to choose `acquire/3` (wait for capacity) over fail-fast `check/3`,
  and its own error message on a self-inflicted throttle tells a caller to set it — but no
  caller could, on this venue: `Rest.request/5`, `Rest.json_request/5` and
  `Prime.request_opts/1` all stripped it from their forwarded-options allowlist before it
  ever reached `Core.HttpClient`. The same defect (`dp_exchange_webull`'s issue #23,
  `dp_exchange_robinhood`'s issue #16) audited across the rest of the family; this venue
  was one of four still carrying it.

  All three allowlists now forward `:rate_limit_blocking`, proven with a recording rate
  limiter that records which of `acquire/3` / `check/3` was actually called — not merely
  that the keyword survives the allowlist. **Not defaulted anywhere in this package**,
  unlike `dp_exchange_webull`'s `Feed` and `dp_exchange_robinhood`'s `Feed`: this venue's
  own periodic resubscribe (`DpExchange.Coinbase.Feed`'s unconditional 60s re-issue) sends
  WebSocket frames, not HTTP, so there is no rate-limited background replay here to justify
  choosing a default on a caller's behalf. A caller that wants blocking opts in explicitly.

- **A resubscribe interval shorter than one re-issue cycle wedged the feed — including
  the 60s DEFAULT, past twelve shards.** A cycle is not instantaneous: shards are
  staggered `@shard_spacing_ms` apart and each shard's channels `@channel_spacing_ms`
  apart, so the last frame goes out about `(shards - 1) * 5_000 + 8_000` ms after the
  tick. If the timer re-fired before that, cycles overlapped, frames queued behind each
  other, `WebSockex.send_frame/2` blew its window, and the `Feed` stopped answering calls
  entirely — `:sys.get_state/1` timing out. A wedged feed is strictly worse than a late
  resubscribe.

  Found by DpCryptoManagement while running the diagnostic added in the previous release
  (issue #22): they set `resubscribe_interval_ms: 5_000`, below the 8s channel spacing,
  and lost the run to it. They reported it against themselves rather than against the
  option, which is how it got looked at properly — because checking it showed **the same
  failure was reachable with no option set at all.** The 60s default is shorter than the
  cycle span from twelve shards (1,101 symbols at `@pairs_per_socket`) upward, so a large
  enough consumer would have walked into it on defaults alone. The knob exposed a limit
  the default already had.

  The next delay is now derived from the shard count that actually exists at each tick,
  never from the configured value alone, and an extension is **logged** rather than
  applied silently — a diagnostic knob whose value is quietly ignored is its own trap.
  Nothing changes for any interval that was already comfortable.

- **`get_top_of_book/2` could never work without credentials, and the facade said
  otherwise — family-wide defect sweep, Coinbase B1.** Unlike every sibling market-data
  reader in `Rest`, this one call is hardcoded to `/best_bid_ask` with no
  `/market/best_bid_ask` branch. Re-verified live 2026-09-05: authenticated is `401`, and
  the public path a caller would expect by analogy is `404` — there is no public form to
  fall back to, so inventing one would have been exactly the "nearby substitute" this
  family refuses. Fixed by checking for credentials up front and returning
  `{:refused, :missing_credentials}` before sending anything, rather than surfacing the
  venue's `401` as an opaque error. `DpExchange.Coinbase`'s moduledoc and
  `capabilities/0`'s `credential_benefit` comment both claimed "the same market data is
  served publicly" without qualification — true of every other endpoint, false of this
  one — and both now name the exception. `usage-rules.md` carried the identical claim and
  is corrected the same way, since it ships inside the Hex tarball and is what a
  consuming agent reads.

- **`apply_book_row/2` silently dropped a `level2` row it could not parse — family-wide
  defect sweep, Coinbase B2.** Every other decode-failure path in `Socket`
  (`deliver_ticker/3`, `deliver_book/3`) reports a `:data_quality` notice through
  `report_quality/2`; this one returned the maintained book unchanged with no signal,
  against the module's own stated discipline ("a payload that did not parse is reported,
  not swallowed and not fatal"). Concrete cost: `new_quantity: "0"` is how the venue
  signals level *removal*, so an unparseable quantity silently ignored could leave a
  stale price level in the maintained book indefinitely with nothing indicating why.
  `apply_book_row/3` now threads `state` through and reports a `:data_quality` notice for
  an unparseable `price_level`/`new_quantity` and for a row missing those keys entirely —
  the connection is still never torn down over one bad row.

- **`Socket.start_link/1` inherited WebSockex's own connect/recv timeouts by accident —
  family-wide defect sweep, Coinbase B4.** No `:socket_connect_timeout` or
  `:socket_recv_timeout` was set, so WebSockex supplied its own defaults — measured in
  the vendored dependency, `deps/websockex/lib/websockex/conn.ex:10-11`: `6_000` ms
  connect, `5_000` ms recv. That matters specifically because `Feed`'s `open_shard/5`
  synchronous branch calls `Socket.start_link/1` from **inside** a `handle_call/3`, and
  `Feed`'s own `@call_timeout` is `@frame_window_ms * 3` = `15_000` ms — a named, shared
  process, so every other consumer's `subscribe/2`, `unsubscribe/2`, `update_symbols/2`
  and `coverage/1` call queues behind that one call. The inherited defaults alone
  (`6_000 + 5_000 = 11_000` ms) would burn roughly three-quarters of that budget on the
  TCP connect and the handshake recv **alone**, against an unreachable or black-holing
  venue, before a single subscribe frame is sent. The margin was never chosen; it was
  whatever the dependency happened to default to.

  Fixed by setting both explicitly at `3_000` ms each (`6_000` ms total), chosen
  deliberately against `Feed`'s `15_000` ms budget — leaving roughly `9_000` ms of the
  same call for the socket to send at least one subscribe frame (capped at `Feed`'s own
  `5_000` ms `@frame_window_ms`) plus ordinary `GenServer` overhead. No failure
  semantics changed: `start_link/1` still returns `{:error, reason}` synchronously
  exactly as before, so the synchronous-primary-shard design is unchanged bit for bit —
  only the margin after a slow or absent venue does. A caller passing either key in
  `opts` still overrides it. The merge is factored into a small `@doc false`
  `connection_opts/1` so a regression test can pin both the defaults and the override
  precedence without opening a real socket.

- **The venue rewrites an aliased product id on delivery, and streaming passed the
  rewritten id straight through — DpCryptoManagement's issue #22.** Measured live
  2026-09-05 against `wss://advanced-trade-ws.coinbase.com`: subscribing `ticker` to
  `["XLM-USDC", "AVAX-USDC"]` — sent exactly as asked, both real, listed products —
  delivers every frame tagged `XLM-USD` and `AVAX-USD` instead; the venue's own
  subscription acknowledgement even echoes the rewritten names back
  (`"ticker" => ["XLM-USD", "AVAX-USD"]`), not the ones actually sent. This is the
  venue's own declared behaviour, not a guess: the same public, unauthenticated
  `/market/products` catalogue this package already reads for `get_symbols/1` and
  `list_instruments/1` names it directly — on this date, 112 of the first 114 USDC
  products carried a non-empty `alias` naming their `-USD` counterpart. On a settled
  DpCryptoManagement node running 0.1.17 with 406 pairs requested, this was the same
  defect wearing two faces: 174 of the 406 *requested* pairs delivered nothing under the
  name asked for, while 401 pairs *never requested* were decoded and stored under a name
  nobody subscribed.

  Fixed in `Feed`, not `Socket`: `Socket` still decodes and delivers under whatever
  `product_id` the venue actually sent, unchanged. `Feed.handle_info({:dp_exchange,
  :coinbase, payload}, state)` now resolves a delivered id against `Rest.get_alias_map/1`
  — the venue's own declared relationship, fetched **once**, asynchronously, the first
  time `subscribe/3` or `update_symbols/2` runs (never per frame, never per subscribe;
  see `Feed`'s moduledoc for why it is not read from `init/1` or inline in the
  triggering call) — and delivers under every name in `wanted` that names the same
  market: the caller's own requested name, and its alias where the caller subscribed to
  that instead. A caller subscribed to both receives both, from one delivered frame.
  `coverage/1` needed no code change to become honest, since it already reports
  whatever key delivery is recorded under.

  **A catalogue that cannot be fetched degrades rather than guesses.** A failed fetch
  delivers under the venue's own id — today's pre-fix behaviour — and reports exactly
  once, as a `:data_quality` notice naming the failure, that attribution is degraded and
  why. Munging `-USDC` into `-USD` was considered and rejected: it would be exactly the
  "nearby substitute" this family forbids, and wrong for any pair the venue does not
  alias — nothing here assumes the suffix relationship holds in general, and the fix
  reads only the venue's own `alias` field.

  Regression tests in `feed_test.exs` drive the proven mechanism directly — a subscribe
  to the alias form receiving frames tagged with the canonical form delivers under the
  alias form; `coverage/1` lists what was requested; both names subscribed both receive
  one delivered frame; a catalogue fetch failure delivers under the venue's id plus the
  degraded notice, never a guessed mapping; the fetch happens once regardless of how many
  subscribes or delivered frames follow — and `rest_test.exs` covers `get_alias_map/1`
  itself against a catalogue shaped like the live response captured while proving this.

- **`Supervisor`'s own rate limiter was configured from `public_ceiling` unconditionally,
  contradicting `capabilities/0`'s own documented promise that credentials buy the higher
  ceiling.** `capabilities/0` states outright: *"Pass credentials and this package uses
  the authenticated path, which has the higher ceiling."* `Rest`'s request paths honour
  that — but `Supervisor`'s `init/1` started `DefaultRateLimiter` from `caps.public_ceiling`
  (3 req/s) for every instance, credentialed or not, so a consumer supplying credentials
  got the documented 10 req/s from the venue and a third of that from this package's own
  throttle regardless — a mechanism silently disagreeing with the declaration it exists to
  encode, per this module's own moduledoc rule. `limits/1` now reads `opts[:credentials]`
  (the same opts `Feed` reads it from) and configures the bucket from
  `authenticated_ceiling` when a non-empty credential map was given, `public_ceiling`
  otherwise. New tests in `supervisor_test.exs` prove both ceilings actually reach the
  running limiter, and that an empty `%{}` does not buy the higher one.

- **A shard whose socket failed to open at all was silent at the facade — no
  `Core.Notice`, only a `Logger.warning` that never crosses it.** Every shard beyond the
  first opens asynchronously; when its `Socket.start_link/1` failed (a transient connect
  refusal, a timeout), `handle_info({:open_shard, _, _}, _)` logged and stopped, leaving
  those symbols silently absent from `coverage/1` with nothing telling a consumer why —
  the exact "silent half-dead feed" this module's own moduledoc is about, and worse than
  the channel-subscribe case one section up, which already got a `:coverage_change`
  notice for the identical shape of fact (subscribed intent that did not become
  delivery). Now emits one, through the same `notify_shard_open_failed/3` path.

  **Worse: a shard that failed to open had no automatic recovery path at all.** The
  unconditional `:resubscribe` tick only ever walked `state.shards` — a shard whose
  socket never opened is not a key in it, so the tick had nothing to re-issue for it, and
  the only thing that would ever reconsider it was a fresh `subscribe/3` or
  `update_symbols/2` call, which may never come for a consumer whose scope is stable
  after boot. `retry_missing_shards/1` closes this: on every `:resubscribe` tick, any
  shard `state.wanted` still implies but `state.shards` has no entry for is retried on
  the same unconditional cadence an already-open shard's subscriptions are re-issued on,
  staggered past them by the usual `@shard_spacing_ms`. New tests in `feed_test.exs`
  cover both: the notice on a failed open, and the tick recovering a shard that never
  opened.

- **Reconciling more than one ALREADY-OPEN shard in a single `update_symbols/2` call
  dropped the stagger between them — only a brand-new shard's connect was staggered.**
  `reshard/1` computes `position * @shard_spacing_ms` for every shard beyond the
  synchronous primary and hands it to `touch_shard/4`, but `reconcile_shard/6` (an
  existing, already-open shard) never received it — every already-open shard a single
  call touched had its `level2` subscribe scheduled at the identical instant regardless
  of position. This is not the connect burst `@shard_spacing_ms` was written against (no
  new socket opens here), but a related hazard: `Socket.subscribe/4` blocks THIS `Feed`
  process — via `FrameSender`, up to `WebSockex.send_frame/2`'s 5s window — for as long
  as its target socket takes to acknowledge, and several such messages landing in this
  process's single mailbox together serialise into back-to-back blocking sends, capable
  of stalling `coverage/1` and every other call to this `Feed` for as long as the
  slowest one takes. `reconcile_shard/7` now receives and applies the same `delay`
  `open_shard/5` already did. A new test in `feed_test.exs` proves it with two live
  sockets recording arrival time: touching two already-open shards in one call now
  delivers their first frames `@shard_spacing_ms` apart, not together.

- **`Fake`'s `get_top_of_book/2` ignored `opts[:credentials]` entirely,
  making the fake MORE capable than the real venue on the one call where that gap
  matters.** `Rest.get_top_of_book/2` refuses `{:refused, :missing_credentials}` before
  sending anything when given none — `/best_bid_ask` has no public form on this venue,
  confirmed live (`401` authenticated, `404` at the `/market/...` path a caller would
  expect). The fake answered `{:ok, %Types.TopOfBook{}}` regardless, so a consumer's test
  written without credentials would pass against the fake and refuse identically in
  production — precisely the silent "differently capable" divergence this module's own
  moduledoc says it exists to prevent (*"Six were loud... Three were silent, and those
  are the ones this is designed against"*). The fake now refuses the same way, gated on
  the same field. New tests in `fake_test.exs` and an updated one in
  `fake_injection_test.exs` (which previously called it with no credentials at all and
  got away with it) cover both branches.

- **`level2` and `ticker` shared one shard size, and the venue's own `level2` ceiling is
  well under it — DpCryptoManagement's issue #22 continuing, not reopened.** The `ticker`
  starvation fixed earlier in this file (the timed-out-subscribe retry entry above) is a
  separate, already-closed incident in the same file; this is a second, independent
  defect the sharding line above deliberately left unchanged pending a separate
  measurement ("Deliberately unchanged: `@channels` order... raised separately with the
  consumer instead"). That measurement is this entry.

  A consumer's real 406-symbol universe, on sixteen otherwise-healthy boots (0
  `send_timeout`, 406/406 `quotes` coverage): `shards/1` at the old shared
  `@pairs_per_socket` (100) split it `[100, 100, 100, 100, 6]`, and `level2`'s subscribe
  was refused on every 100-symbol shard — `"too many L2 streams requested in a single
  session"`, 5,099 times — while the six-symbol shard's was not.
  `coverage_by_kind/1` answered `order_book: 6` throughout: exactly the tail shard's own
  count, pinning the cause on shard size rather than the connection, the alias fix, or
  `ticker` (which has no such ceiling and was unaffected on the same boots).

  No Coinbase documentation states a per-session `level2` product ceiling — re-checked
  2026-09-06 against the Advanced Trade channels reference, connection overview and
  rate-limits page (which states an `8`-per-second-per-IP connect/message rate, not a
  subscription count), and the older Exchange product's separate rate-limits page (which
  states a different, inapplicable number: 10 duplicate subscriptions to the same
  product-channel pair, not the count of distinct products, and for a product this
  package does not speak). This package cannot narrow it by probing the venue either:
  `level2` is authenticated, and this repo's own testing strategy draws tier 3
  (authenticated, live) as needing credentials this repo must never hold — the same line
  that already keeps this repo off order placement.

  `level2` now gets its own shard grouping, at its own, independent size —
  `@level2_pairs_per_socket`, `6` — rather than sharing `@pairs_per_socket` (100, still
  `ticker`'s own size, unchanged) with `ticker`. `6` is not a rediscovered venue limit;
  it is the largest `level2` subscription size this package has direct evidence the venue
  accepts, taken from the production numbers above (100 refused four times out of four, 6
  accepted once out of one) rather than guessed at some unverified point between them.
  Every shard, either channel, now opens its own dedicated, single-channel socket — for
  the 406-symbol universe above, 5 `ticker` sockets (unchanged) plus 68 `level2` sockets
  (`ceil(406 / 6)`), 73 total against 5 before, affordable now that removing in-package
  `level2` book maintenance (the change above this one) cut per-frame decode cost roughly
  tenfold.

  Every new socket — either channel — is staggered on one `@shard_spacing_ms` sequence
  with every touched `ticker` shard ordered ahead of every touched `level2` shard, so
  `ticker`'s own boot-time coverage stays exactly as fast as before this change while
  `level2`'s far more numerous shards ramp in behind it — for the 406-symbol universe,
  roughly six minutes for the last `level2` shard, against a ceiling that previously never
  moved at all. `@channel_spacing_ms` — the wait between `level2` and `ticker` sharing one
  socket — is deleted along with the shared-socket design it existed for; no socket
  carries two channels any more, so the busy-decoding hazard it guarded against cannot
  occur. `@subscribe_retry_delay_ms` keeps its value (still `8_000`ms) on its own
  reasoning rather than borrowing from a constant that no longer exists.

  An adaptive shard size, driven down at runtime by the venue's own refusal so a wrong
  constant could never be silently wrong forever, was considered and not built:
  correctly telling a live shard's bookkeeping apart from a stale one the venue already
  emptied on refusal is real complexity with its own correctness risk (silently under- or
  double-subscribing a shard), and did not clear its bar against a fixed,
  evidence-grounded constant plus the safety net that already existed and needed no
  change — `Socket`'s `error_kind/1` already classifies "too many" as `:rate_limited` and
  reports it as a `Core.Notice` on every occurrence, and `coverage_by_kind/1` already
  never marks a symbol covered for `:order_book` on subscribed intent alone. Both are
  verified unchanged by this fix. If `6` is ever also refused, a consumer with
  `subscribe_notices/1` wired up hears about it exactly as loudly as any other refusal in
  this file, and lowering the constant is a one-line change rather than a runtime
  decision made silently.

  New tests in `feed_test.exs` pin the structural fix: a credentialed feed given a symbol
  count that fits in one `ticker` shard splits it into two `level2` shards, with the
  `ticker` shard chosen as the call's synchronous primary; a credential-less feed never
  opens a `level2`-keyed shard at all. The 12-shard resubscribe-floor test is now a
  13-shard one, and its expected numbers drop the deleted `@channel_spacing_ms` term —
  both mechanical consequences of this change, not new behaviour of their own.

- **`@level2_pairs_per_socket` was `6` — a conservative lower bound, correctly labelled as
  one — and the real boundary is now measured: `30`. Same issue #22, continuing.** `6` was
  never a rediscovered venue limit; it was the largest size this package had any positive
  evidence for at the time, with `100` (refused) as the nearest known failure and nothing
  in between actually tried. This package still cannot bisect a live, authenticated
  `level2` session itself — that is tier 3, a line this repo does not cross for any
  endpoint. **DpCryptoManagement can, and did**, on 2026-09-06 (issue #22): a fresh
  socket per attempt, never reused, against their real 406-symbol scope —
  `n = 6/12/25/30` accepted, `n = 31/35/50/100` refused, confirmed by interleaving two
  runs back to back and by a contamination check (re-running `n=6` and `n=30` immediately
  after a refusal run, both still accepted, ruling out probe-induced saturation as the
  cause). `30` is the largest value with positive evidence of acceptance, `31` the
  smallest with positive evidence of refusal — the boundary itself, not merely a
  known-good far below a known-bad. See `docs/reference/coinbase/level2-session-limit.md`
  for the full method and attribution.

  For DpCryptoManagement's 406-symbol universe this is 14 `level2` sockets instead of 68
  (19 total instead of 73) and roughly 70 seconds to full `order_book` coverage instead of
  about six minutes — the same staggered, `ticker`-first connect sequence as before, just
  markedly shorter because far fewer sockets need it.

  **A second question this raises got checked directly, not left open by omission.** The
  consumer's harness used a fresh socket per attempt *specifically* to keep cumulative
  session state out of its own result, which means it cannot say whether Coinbase's
  ceiling counts concurrently-held products or every distinct product a session has ever
  carried. Checked against this package's own code: `reconcile_shard/7` used to subscribe
  a shard's newly-added symbols onto whatever socket that shard already had open, and a
  `MapSet`'s enumeration order being a function of its current keys (not insertion order)
  means ordinary universe churn — not only a caller literally adding a symbol — routinely
  hands an already-open `level2` shard products it has never carried before. At `6` this
  had enormous headroom; at `30`, aimed at a now-exact boundary, it had none: the very
  first churn past a full shard could have pushed one socket's *lifetime* subscription
  count to 31 even though its concurrent membership never left 30. Fixed by replacing the
  socket instead of mutating it whenever a `level2` shard's membership would grow
  (`reconcile_shard/7`'s `"level2"` clause, `replace_level2_shard/7`,
  `terminate_socket/1`) — a shard that only loses symbols keeps its existing socket, since
  removal cannot grow that count, and `ticker` is unaffected, since it has no known
  ceiling to protect. This makes "should never be over the ceiling" hold unconditionally,
  concurrently and cumulatively, per socket, regardless of which of Coinbase's two
  possible countings turns out to be real.

  **One axis is still genuinely open and was not fixed here.** The unconditional
  60-second resubscribe re-issues a shard's unchanged symbols to its already-subscribed
  socket forever, which would feed an *attempt-counted* ceiling if Coinbase has one — this
  is the same open question `Feed`'s `@default_resubscribe_interval_ms` comment already
  named before this investigation, and this investigation did not close it. Two specific
  probes that would are recorded in `docs/reference/coinbase/level2-session-limit.md`,
  for whichever party next holds the credential to run them.

  **DpCryptoManagement also reported a refusal that was not always a clean gate** — some
  oversized subscribes delivered 1,300+ books alongside their `rate_limited` notice rather
  than refusing outright, once even at `n=31`, the smallest over-the-boundary value. This
  does not move the boundary (every `n ≥ 31` refused, every `n ≤ 30` did not) and has no
  explanation from either party; it is recorded, dated and attributed, as an unexplained
  venue characteristic in `docs/reference/coinbase/level2-session-limit.md`, not
  rationalised into a theory neither party has evidence for. This package should never
  itself trigger it — every `level2` subscribe it sends carries at most 30 symbols by
  construction, before and after this fix — and `coverage/1` / `coverage_by_kind/1` need
  no change to stay honest if it ever does: both are built entirely from symbols that
  actually delivered a payload, and a `Core.Notice` never touches that bookkeeping.

  New tests in `feed_test.exs` pin both the number and the fix: `35` symbols (rather than
  `10`) now produces two `level2` shards at `30`/socket; a `level2` shard engineered to be
  missing symbols its own fresh chunking would include is replaced — old socket killed,
  new one recorded, target set intact — while one only losing symbols keeps its existing
  socket; `ticker` given the identical setup keeps mutating in place; the deferred
  (non-primary-shard) replace path is driven directly, including the stale-message guard
  and a replacement socket that fails to open.

- **The socket-replacement fix directly above is superseded: the question it hedged
  against is now measured, and the hedge was more expensive than the answer required.**
  Same issue #22, continuing. `9139881` replaced a growing `level2` shard's socket outright
  because this package could not tell whether Coinbase's per-session ceiling counted
  concurrently-held products or every distinct product a session had ever carried — a real
  open question at the time, and a full reconnect (fresh snapshot, coverage gap) was the
  cost of not guessing wrong either way.

  **DpCryptoManagement answered it directly, 2026-09-07: three probes, each on ONE socket,
  using raw `Socket.subscribe/4` — deliberately not `Feed`/`update_symbols/2`, so the
  result is evidence about the venue's own accounting, not this package's dedup.** The same
  30 products re-sent ~60s apart 14 times (~13 minutes): all accepted, `books=0` on every
  repeat — repeats do not accumulate, which also directly answers the "attempt-counting"
  open question from the previous entry (the unconditional 60-second resubscribe does not
  feed a cumulative counter, at any shard size). A different 30 products on the same
  socket without unsubscribing the first batch: `cumulative=60` — REFUSED, but the socket
  stayed alive and the first batch kept delivering (27/30 still ticking); only the second,
  unreleased batch was rejected. Four batches of 30, each unsubscribing the previous batch
  first: all four accepted, fresh snapshot each time — 120 distinct products through one
  socket, never more than 30 live at once. **The ceiling is 30 CONCURRENT products per
  session, not 30 over a session's lifetime**, and `unsubscribe` releases budget the venue
  actually honours.

  `reconcile_shard/7`'s `"level2"` clause and `replace_level2_shard/7` are gone.
  `reconcile_shard_in_place/7` now handles both channels, all three shapes a shard's
  membership can change (only losses, only gains, both), on the shard's EXISTING socket:
  `removed` is unsubscribed before `added` is subscribed, and the subscribe never goes out
  until the unsubscribe has returned `:ok` (retried on a transient send failure with the
  same bounded backoff a channel subscribe already gets — `attempt_channel_reconcile/6`,
  `handle_unsubscribe_failure/8` — with `added` withheld, not sent anyway, if the retries
  exhaust). The order is load-bearing: probe 3 above works BECAUSE the departing batch's
  slots were freed before the arriving batch was requested; probe 2 is the identical
  operation in the other order and was refused, quietly — the socket stayed alive and
  already-flowing symbols were unaffected, with only the newly-requested ones silently
  missing. Shrinking before growing keeps a socket's transient concurrent count bounded by
  `max(length(current), length(wanted))`, never more than `level2_pairs_per_socket`,
  including mid-reconcile, not only at rest.

  **What guarantee this package actually has is stated plainly, not assumed generous.**
  `Socket.subscribe/4` and `Socket.unsubscribe/3` both block on `FrameSender`'s synchronous
  `WebSockex.send_frame/2` call, so ordering the two calls in code orders the two frames on
  the wire; TCP delivers one connection's bytes in the order they were written, and nothing
  in any probe has ever shown Coinbase reordering two frames on one connection. But
  `Socket.unsubscribe/3`'s `:ok` means the frame was handed to the connection, never that
  the venue has finished releasing the departing slots — this protocol gives no
  acknowledgement frame for an unsubscribe to wait on. This package relies on frame order,
  not a confirmed venue-side state transition, and says so in `feed.ex`'s own moduledoc
  ("unsubscribe before subscribe") rather than rounding the guarantee up. One gap stays
  open and disclosed: a permanently stranded unsubscribe (every retry exhausted) is not
  itself retried by the next resubscribe cycle, which only re-issues a plain `subscribe` —
  closing that would need a cross-cycle retry ledger judged not to clear its own complexity
  bar against how narrow the gap is.

  `docs/reference/coinbase/level2-session-limit.md` records all three probes, dated and
  attributed, and marks the cumulative-vs-concurrent and attempt-counting questions
  resolved. **One thing is explicitly NOT resolved and is recorded as open, not decided
  either way:** the `level2_pairs_per_socket` warning and the reference doc both used to
  state that an oversized subscribe "closes the socket and loses that shard's entire
  coverage" — probe 2 above shows a *cumulative* overage refusal that did NOT close the
  socket. The original 2026-08-26 incident recorded socket closure for what may be a
  different case (a *single* oversized subscribe, not cumulative overage), and the
  consumer has offered to test the single-oversized case specifically; until that runs,
  both observations are stated and the conflict is left open, and the warning text states
  the worse of the two outcomes as the risk to plan for rather than asserting it as
  certain. *(That test ran the same day — see the "Corrected claim" entry above this
  section for the result: refused wholesale, socket survives, same as probe 2.)*

  New tests in `feed_test.exs` replace the socket-replacement suite: a growing `level2`
  shard reconciles on its existing socket (never replaced, never killed); a shard that
  both loses and gains sends the unsubscribe frame before the subscribe frame, on both the
  synchronous (primary-shard) and deferred (async) reconcile paths; a shard reconciling
  losses and gains together never reports more live products than its own shard size at
  any point a fake venue-tracking socket observes, including mid-reconcile; a transient
  unsubscribe failure is retried and the subscribe stays withheld until it succeeds; an
  unsubscribe that exhausts its retries withholds the subscribe entirely and reports a
  `:coverage_change` notice naming both the departing and withheld-arriving counts.

- **The fix directly above left its own gap: a permanently stranded unsubscribe was
  dropped from this package's own bookkeeping, not merely from the venue.** Traced by
  the coordinator against the actual code, not taken on the summary above's word:
  `reconcile_shard_in_place/7` recorded `state.shards[key].symbols = wanted`
  unconditionally on both its sync and deferred clauses, regardless of whether the
  underlying unsubscribe ever succeeded. The WITHHELD `added` side already recovered —
  the 60-second cycle re-issues `state.shards[key].symbols`, which is `wanted` — but the
  STRANDED `removed` side did not: nothing re-issued the unsubscribe, and this module's
  own bookkeeping had already stopped tracking it as owed. Left alone this degrades into
  the exact failure this whole file exists to prevent — the venue's live count sitting at
  `old ∪ wanted`, eventually exceeding the shard's cap, refusing every later subscribe for
  that shard quietly (DpCryptoManagement's own probe 2 — socket alive, existing symbols
  still flowing, new ones silently absent) — and the `added` recovery makes it WORSE, not
  better, by continuing to push subscribes into a budget the stranded slots guarantee
  cannot fit.

  Closed using the machinery already there, per the coordinator's own instruction, not a
  new subsystem: `state.pending_unsubscribes` (`%{{channel, index} => [symbol, ...]}`) is
  written by `strand_unsubscribe/7` whenever a reconcile gives up on releasing some
  `removed` symbols — the synchronous clause's single failed attempt (no retry chain of
  its own, so it strands immediately) and the deferred clause's exhausted retry chain
  alike — and read back by `handle_info(:resubscribe, _)` on the identical unconditional
  cadence `retry_missing_shards/1` already uses to recover a shard whose socket never
  opened at all; that function's own comment states the governing principle this reuses
  word for word. Each tick now sends `{:channel_reconcile, key, socket, channel, pending,
  symbols, credentials}` per shard — the shard's own pending entry as `removed`, its WHOLE
  current membership (not a delta) as `added` — through the SAME `attempt_channel_reconcile/6`
  an ordinary reconcile already runs, so the retried release precedes that shard's
  resubscribe on the same tick for the identical reason it precedes one anywhere else in
  this file. For the ordinary case (nothing pending) this costs nothing beyond what a
  plain `Socket.subscribe/4` already cost, since `unsubscribe_step/3` short-circuits an
  empty list without sending anything.

  `clear_pending_unsubscribe/3` removes only the symbols a successful send actually
  covered (`pending -- removed`, not the whole key), so an unrelated, still-outstanding
  stranding on the same shard survives a different one clearing. `strand_unsubscribe/7`
  is symmetric — it merges, never overwrites. `drop_unwanted_shards/3` now also drops a
  shard's pending entry the moment the shard itself is dropped, since
  `handle_info(:resubscribe, _)` walks `Map.keys(state.shards)` specifically and would
  otherwise retry nothing for a key that no longer exists there — this is what keeps
  `state.pending_unsubscribes` bounded by currently-open shards carrying an unresolved
  stranding, not by this module's all-time history of failures. A symbol churned out
  (stranding it) and back into the same shard before the next tick is not a hazard either:
  `added` is always the shard's whole current membership, so the same reconcile's own
  subscribe puts it right back if still wanted, in order, costing at most one redundant
  frame pair.

  **What was deliberately not built, and why, argued rather than assumed:** correlating a
  stranding to a specific socket's own reconnect. A reconnect gets a fresh venue session,
  releasing every stranded slot on the old one whether this package notices or not — but
  `Socket` holds no shard-correlating identity in its `:link_up`/`:link_down` notices by
  design (its own moduledoc: "`Socket` holds no book to key by anything"), and WebSockex's
  reconnect keeps the same pid, so pid identity cannot substitute. Building that
  correlation would widen `Socket`'s own contract for a case whose cost, left alone, is
  bounded: a stale entry retried against a fresh session sends one wasted `unsubscribe`
  (assumed idempotent-safe against an unsubscribed symbol, consistent with but not
  independently measured against this family's stated subscribe-idempotency assumption —
  labelled a gap, not hidden as a certainty) and is immediately followed, same reconcile,
  by a subscribe of the shard's whole current membership — self-correcting the same tick,
  never leaving the shard short a wanted symbol.

  **`transient_frame_failure?/1`'s real reach, stated rather than assumed generous:**
  `Socket.unsubscribe/3` builds no JWT and checks no credentials, so it has no analogue of
  a subscribe's `{:credentials_required, channel}` — its only two possible failure shapes,
  `:send_timeout` and `{:send_exit, reason}`, are both already classified transient. The
  non-transient `cond` branch in `handle_unsubscribe_failure/8` therefore does not fire
  against the real venue today; "permanently stranded" is reached, in practice, only by
  EXHAUSTING the bounded retry chain against a socket that keeps failing to send without
  ever actually dying (`Process.alive?/1` staying `true` throughout — a genuinely dead
  socket short-circuits every reconcile path before reaching this branch, matching every
  other dead-socket guard in this module). The non-transient branch is kept anyway, wired
  to identical behaviour, for the same "do not assume a shape that happens to hold today"
  reason `handle_subscribe_failure/6` keeps its own — a two-branch `cond` reusing one
  existing helper, not new machinery for a case argued, not merely assumed, to be
  effectively unreachable.

  New tests in `feed_test.exs`: the resubscribe tick retries a shard's pending unsubscribe
  before it resubscribes and a successful retry clears it; a retry that also fails leaves
  the entry in place for the next cycle; a synchronous (primary-shard) unsubscribe failure
  is stranded rather than dropped; dropping a shard entirely also drops its own pending
  entry.

### Documentation

- **CLAUDE.md claimed this package parses Coinbase's `cb-after` / `cb-before`
  rate-limit headers; it deliberately does not, and never has.** Those are pagination
  cursors, not rate-limit data, and Coinbase publishes no `x-ratelimit-*` or
  `retry-after` either — measured live 2026-08-28. A prior adapter's parser keyed off
  the cursor headers and returned three hardcoded constants labelled as measurements
  (`remaining: 100`, `limit: 100`, a reset time one minute out); porting it would have
  been exactly the fabrication this family refuses — recorded in
  `docs/reference/coinbase/reconciliation.md` §5.5, which CLAUDE.md's own claim
  contradicted. Corrected to state what actually happens: nothing is parsed, and
  `Core.HttpClient`'s generic parser correctly answers `nil`.

- **`docs/reference/coinbase/endpoint-inventory.md` still listed `/best_bid_ask` and
  `/product_book` as not implemented — family-wide defect sweep, Coinbase B3.** Both were
  implemented and declared `:experimental` in `capabilities/0` well before this release;
  the note was never updated when they shipped, which is part of why B1's missing
  public/private branch on `/best_bid_ask` went unnoticed. Both endpoints are now marked
  `✓` in the endpoint list, the stale "absent" note is corrected, and the newly measured
  fact from B1 is recorded where this file's other live measurements live: `/best_bid_ask`
  has no public form, verified live 2026-09-05, unlike `/product_book`, whose
  `market/product_book` twin is real and public.

- **`usage-rules.md`'s "Streaming" section never said which symbol a delivered frame
  carries, and never mentioned `resubscribe_interval_ms` at all — family-wide defect
  sweep, Coinbase B5.** Both are consumer-facing behaviour a subscribing agent needs to
  act on correctly, and this file — the one that ships inside the Hex tarball and is not
  the README — was silent on both. The alias-attribution fix above changes what symbol
  arrives on every streamed frame; `resubscribe_interval_ms` has been a real `Feed`
  option, forwarded straight through from `{DpExchange.Coinbase, resubscribe_interval_ms:
  ms}`, since the resubscribe-wedge fix above added it, and neither fact was checkable
  from the shipped docs. Added two sections: one stating a delivered frame is tagged
  with the symbol the caller subscribed to, never the venue's rewritten alias, including
  the degraded-attribution fallback and its `:data_quality` notice; one documenting
  `resubscribe_interval_ms`'s 60,000 ms default, how to set it, and that a value below
  one full re-issue cycle for the current shard count is silently clamped to the
  computed floor and logged rather than honoured.

- **README's endpoint counts were stale.** It read "46 are declared `:experimental` and
  41 `:unsupported`" with "38" of those the venue's own absence. Run against the real
  `capabilities/0` (`mix run -e`, 2026-09-05): **48 `:experimental`, 39 `:unsupported`**,
  of which **37** are `venue_does_not_serve/0` (the other 2 are `@not_ported`,
  `get_funding/2` and `get_contract_stats/2`). Corrected to the measured numbers rather
  than re-guessed.

- **`frame_sender.ex`'s moduledoc claimed `WebSockex.send_frame/2` has "no way to
  override" its 5-second timeout.** The vendored websockex 0.5.1 exposes `send_frame/3`
  with a timeout argument, so the claim was wrong. `FrameSender.send/3` still calls the
  2-arg form, so nothing about the actual timeout behaviour changes here — see the design
  doc's deferred section for why a longer timeout is a decision for later, not a
  drive-by alongside this correction.

- **Every `ticker` frame from the real venue failed to decode — 0 `Quote`s delivered,
  ever, against live Coinbase, for the entire life of this package.** Surfaced while
  chasing DpCryptoManagement's issue #22: a live test against 60 non-aliased, canonical
  `-USD` symbols captured 500+ consecutive `data_quality` notices and zero `Quote`s in a
  20-second window. `build_quote/2` read `ticker["time"]` — a field that does not exist
  on the row. Confirmed against Coinbase's own CDP API reference for the `ticker`
  channel, independently, twice: the timestamp lives on the *message envelope*
  (`"timestamp"`, one per frame), never on the individual `tickers` row. Every hand-built
  test fixture in this package — including the ones ported from the host adapter's own
  test suite (`baseline_test.exs`, "Phase 5.7") — encoded the identical wrong assumption,
  which is why this passed every test ever written against it and only ever failed
  against a genuine live socket. `dispatch/2` now reads the envelope's own `timestamp`
  and threads it down to `build_quote/3`; the per-row field is gone.

  Applied the same fix to `l2_data`/`OrderBook`, which had a related but different
  defect: `deliver_book/2` didn't read *any* venue timestamp — it substituted
  `DateTime.utc_now/0` unconditionally, which is the exact substitution this file's own
  moduledoc already named as wrong for the ticker path (`Core.Types.Quote`'s "never
  substitute now" principle) while doing it anyway one function down. `deliver_book/3`
  now reads the same envelope `timestamp` and fails closed if it's absent, same as
  `build_quote/3` — the maintained book state still updates either way, only the
  outgoing delivery is withheld.

  **Does not, on its own, explain why `level2`/`OrderBook` delivered zero data in any of
  the three live tests run while chasing #22** — the old `DateTime.utc_now/0` fallback
  always succeeded, so this was never why level2 was silent there. That remains open.

- **A `level2` capacity refusal from the venue was reported as `:credentials_rejected`
  — DpCryptoManagement's issue #22, filed as a suspected regression of #20.** Coinbase
  answers both a genuine auth failure and "too many L2 streams requested in a single
  session" through the identical `{"type":"error","message":...}` frame shape.
  `Socket.dispatch/2` collapsed both into `:credentials_rejected` — the shape the
  original stub-token incident produced — which sent a consumer that finally wired
  `subscribe_notices/1` looking for a broken credential that was never broken. Now
  classified by message content: a capacity refusal reports `:rate_limited`, Core's own
  kind for pressure rather than identity: everything else keeps the original
  `:credentials_rejected` behavior.

  **This does not, on its own, explain or fix why 4 of 5 shards deliver nothing.** #20's
  fix addressed a genuine, confirmed bug (an unstaggered connect burst) but issue #22's
  live evidence — the refusal persisting unchanged across 15+ minutes and two clean
  restarts, with every socket healthy and connected — describes a *permanent* per-shard
  rejection, not the *transient* reset #20 targeted. Whether Coinbase enforces `level2`
  session capacity per account rather than per connection, which would make multi-socket
  sharding for this channel fundamentally incompatible with this venue regardless of
  spacing, is not something this repository can verify without live credentials. Left
  open pending that evidence.

- **A scope wide enough to need three or more shards opened them all in the same
  instant instead of staggered, and 60-second resubscribes re-issued the same burst
  every minute — DpCryptoManagement's issue #20, a real ~406-symbol/5-shard production
  scope where 4 of 5 shards (400 symbols) never delivered a single tick while the fifth
  did.** `reshard/1` scheduled every shard past the synchronous first one with the
  *same* fixed `@shard_spacing_ms` delay rather than one increasing per shard, so all of
  them opened together — exactly the connect burst this module's own moduledoc already
  named as the failure the venue answers with resets. Only a suite exercising three or
  more shards could have caught it; the existing test only ever covered two (one
  synchronous, one staggered), where a single fixed delay is indistinguishable from a
  correct one. Fixed by scheduling each shard's turn `position * @shard_spacing_ms`
  after the one before it, applied to both the initial open and the unconditional
  60-second resubscribe. A regression test now exercises three shards.

- **`Feed.fan_out/2` crashed on a subscriber registered by name — DpCryptoManagement's
  issue #15.** `subscribe/2`'s `to:` option accepts any value, and `fan_out/2` called
  `Process.alive?/1` on it directly — which only accepts a pid and raises on anything
  else. A consumer registering itself under a name (ordinary OTP practice) and handing
  that name to `to:` crash-looped the whole `Feed` GenServer on every delivery. Fixed by
  resolving a subscriber (pid or name) to a pid first, treating an unregistered name the
  same as a dead pid: silently skipped, never a crash.

- **`feed_test.exs`'s own fake sockets never answered `WebSockex.send_frame/2`'s
  internal `:gen.call`, silently turning several tests into a real, load-dependent race
  against two independent ~5-second timeouts** (WebSockex's own hardcoded one and
  `:sys.get_state/1,2`'s default) rather than a fast, deterministic assertion — the
  file's slowest tests ran 5–15 real seconds each and occasionally lost the race outright
  under load from the rest of the suite. Not flakiness to route around: traced to a
  root cause and fixed there. One fake now replies immediately per `:gen`'s own reply
  protocol (removing the stall entirely); the other, which intentionally models a socket
  whose frames fail, now fails **immediately** rather than by never replying. Full
  `feed_test.exs` run time: ~45s → ~3s.

- **`to_order/1` read both `Order.quantity` and `Order.filled_quantity` from the same
  venue field — DpCryptoManagement's issue #12.** `order["filled_size"]` populated both,
  so a fetched order's `remaining_quantity` (quantity minus filled) was always zero, even
  for a genuinely open, partially-filled order — a correctness bug for anything
  reconciling open-order state. `quantity` now reads the venue's own record of what was
  requested, from `order_configuration`'s leaf `base_size` — the same field
  `closing_configuration/1` already reads for a closing order's size, on the same
  response envelope. A quote-sized market order's leaf carries `quote_size` instead, with
  no rate here to convert it, so `quantity` is `nil` rather than a guess in that case.

### Added

- **`level2` is subscribed and decoded — `streamable` gains `:order_book`.** The channel
  was recognised and had working auth machinery since an earlier release but was never
  actually requested; `capabilities/0` said `[:quotes]` while the code that would have
  served `:order_book` sat unused. `Socket` now maintains a real per-symbol book —
  snapshot then patched by `update` deltas, `new_quantity: "0"` removing a level — and
  delivers `Core.Types.OrderBook` sorted best-price-first on every change, matching this
  family's existing convention (see Schwab's book services) of emitting on every venue
  frame rather than throttling client-side.

- **Sharded — this venue's whole subscription no longer runs on one socket.** Measured
  2026-08-27 against a live ~400-symbol universe: a `level2` subscribe over the venue's
  real per-session limit gets `"too many L2 streams requested in a single session"` and
  the socket closes, a total data gap rather than degraded coverage — 355 of 405 pairs
  went stale, 1,480 refusals in one log window. `Feed` now opens one socket per 100
  symbols (the number from that incident, carried over rather than re-derived), spaced
  to avoid a connect burst, `level2` subscribed before `ticker` on each and the two
  spaced apart so a snapshot decode in progress does not turn a `ticker` subscribe into
  a `send_timeout`.

- **A reconnect now resubscribes.** WebSockex reconnects a dropped socket on its own and
  leaves it subscribed to nothing — silently, since a connected socket receiving
  nothing looks the same as a quiet market. `Feed` re-issues every shard's current
  subscriptions on a 60-second timer, unconditionally; the reference implementation this
  replaces lost a venue's entire coverage to exactly this gap for roughly forty minutes
  before anyone noticed the chart had gone flat.

- **`level2` is skipped for a credential-less subscriber rather than failing loudly for
  no reason.** It requires a credential and `ticker` does not; a caller with no
  credentials only ever wanted the public channel, and sending a doomed authenticated
  subscribe would either surface `credentials_required` as this call's synchronous
  result — masking that `ticker` works fine — or cost a wire round trip to learn what
  the credential's absence already answers.

### Documentation

- **The `:unsupported` list is now split.** `venue_does_not_serve/0` names the 38 endpoints
  that are Coinbase's own absence — staking reads, the one-step convert, funding rails,
  option chains, watchlists — each with the source and date behind it; three
  (`get_funding/2`, `get_contract_stats/2`, `list_instruments/1`) stay under `@not_ported`
  because they are the venue's surface and this package's backlog, not the venue's gap.
  Robinhood found four callbacks mislabelled the other way; this pass checks Coinbase's own
  list rather than assume it was filed correctly the first time.
- **`README.md` states what the contract covers** — 46 of 87 callbacks `:experimental`, and
  points at `negative-claims.md` for every absence's source.
- **`docs/reference/coinbase/endpoint-inventory.md`'s counts refreshed.** It read "everything
  authenticated is absent" until this release, which had been true at capture and stopped
  being true as this package grew — the vendor-side numbers had not moved, this package's
  coverage of them had, and the section conflated the two.

### Documentation

- **Every negative this package makes is audited** —
  `docs/reference/coinbase/negative-claims.md`, twelve claims with the source and date
  consulted for each. Nine hold; **three were wrong**, and all three for the same reason:
  each was a true statement about one endpoint restated as a claim about the venue.

  `supports_order_preview: false` and `supports_order_replace: false` were assumed without
  reading the list the endpoints are on — the second mattered more, because it told a caller
  to cancel and re-place, opening a window in which no order is live. And
  `get_trade_volume/2`'s "Advanced Trade does not aggregate" was read off
  `/products/volume-summary`, which is *market* volume and a different question.

  The check that would have caught all three is the one the table now enforces: **name the
  endpoint you looked at, and the date.**

- **`usage-rules.md` gains the surface this release added** — the two accounts a futures
  position is margined from, Prime's separate host and credential triple, convert's absent
  expiry, portfolios as addresses, and the fee/volume pair.

- **`AGENTS.md` gains a pointer** to this package's own `usage-rules.md`, so a reader who
  opens the generated file knows where the package's rules actually are.

### Changed

- **Core dependency moves to `~> 0.1.36`**, and `place_orders/3` is declared **absent with
  the reason**: this venue places one order per request. A batch is one request the venue
  accepts or rejects as a unit, and a caller placing several here calls `place_order/3`
  several times and reconciles the outcomes itself.

### Added

- **Key permissions and the server clock** — `get_roles/1`, `get_server_time/1` and a
  `test_connection/2` that is no longer declared absent.

  **`can_transfer` is a separate permission from `can_trade`**, and a key routinely holds one
  and not the other. Asking is cheaper than discovering a missing one from a refused
  withdrawal. The response also names **the portfolio the key is scoped to**, which is where
  a caller finds out whose balance it has been reading.

  **`test_connection/2` asks two different questions and picks by what it was given.**
  Without credentials it reads the public clock — reachability alone. With them it reads the
  key's permissions, which fails if the key is wrong and answers what the key can do if it is
  right. An unreachable venue and an unaccepted key are different problems.

  `get_server_time/1` returns the venue's own map **undiffed**. The difference a caller cares
  about is against its own clock at the moment it asked, and computing it inside the package
  would hide the round trip in the number. It is worth reading at all because this venue's
  JWT window is two minutes: a host clock further out than that produces authentication
  failures that look like a credential problem.

- **Convert, portfolios and the transaction summary** — the last ten Advanced Trade
  endpoints in the coverage plan's Phase 11.

  **Convert is the facade's only two-step operation, and Advanced Trade states no expiry at
  all.** `expires_at` is `nil`, which means "not stated" and never "open-ended": a caller
  committing a lapsed quote can be filled at the *current* rate rather than refused, which is
  the dangerous outcome because the operation looks like it succeeded and every number is
  real. `commit_conversion/2` and even `get_conversion/2` **re-ask for both accounts** — the
  venue's own rule, unusual for a read — and this package fills neither in: a conversion
  committed against accounts the caller did not name happens between the wrong two balances.
  A status this package does not know maps to `nil`, never the nearest one.

  **A portfolio is an address, not a value.** `list_portfolios/1` returns them,
  `get_portfolio_breakdown/3` returns what is *inside* one — a different and much larger
  answer — and `create_account/1` and `rename_account/3` reach the portfolio endpoints,
  because Advanced Trade has no notion of creating an *account*. **Deleted portfolios stay in
  the listing**: the venue keeps them because old orders still name their ids, and filtering
  them out would make a historical id look like one that never existed.

  **`get_trade_volume/2` was declared absent on a claim that was wrong.** This package held
  that "Advanced Trade does not aggregate" the account's own volume; the transaction summary
  does, in `volume_breakdown` per volume type with `advanced_trade_only_volume` and
  `coinbase_pro_volume` beside it. The claim had been made from the *market* volume
  endpoint's absence, which answers a different question. The two account totals ride
  alongside the breakdown rather than being folded in: the venue documents the first as
  non-inclusive of the second, so adding either to the breakdown double counts.

  `get_fees/2` carries **both** `fee_tier` and `fee_tier_without_promotion` — they differ
  while a promotion is running, and it can end between two calls — and keeps the tax's
  `INCLUSIVE`/`EXCLUSIVE` flag, because the same rate quoted either way is a different amount
  of money.

- **US derivatives — the nine CFM endpoints.** `get_positions/1` and
  `list_futures_positions/1`, `get_futures_position/3`, `get_futures_balance_summary/2`,
  the three sweep calls, and the three intraday-margin calls.

  **Two accounts, and the balance summary names both.** Futures margin from an account held
  with Coinbase Financial Markets; spot sits in one held with Coinbase Inc. `cfm_usd_balance`
  is the first, `cbi_usd_balance` the second, `total_usd_balance` the pair — and a caller
  sizing a futures position against the total is sizing against money that is not there.
  Every amount keeps its `currency`; flattening it off is how two currencies get added.

  **`:realised_pnl` is `nil` on a `Types.Position` from this venue, and that is not an
  omission.** Coinbase publishes `daily_realized_pnl` — what the position realised *today* —
  and no lifetime figure. Putting a daily number in a field that means the position's answers
  a different question under the same name: a caller summing it across reads counts one day
  repeatedly. The daily figure is not discarded — `list_futures_positions/1` returns the
  venue's own row, where it keeps its own name, along with `expiration_time`, which
  `Types.Position` has no place for either because a future expires and a perpetual does not.

  **A sweep is scheduled, not settled.** `schedule_futures_sweep/2` queues a move out of the
  futures account and `list_futures_sweeps/2` reports the queue; a listed sweep has not
  happened. **Omitting the amount sweeps every available excess dollar** — the venue's
  documented default, stated here because a caller reading a missing amount as "nothing"
  would move the lot. `cancel_futures_sweep/2` cancels *the* pending sweep and takes no id.

  **`INTRADAY_MARGIN_SETTING_UNSPECIFIED` is not `_STANDARD`.** It is the venue declining to
  say, and mapping it to the safer-sounding value would assert a setting the account may not
  have. The venue's own strings are returned and required on the way in, with no default:
  `UNSPECIFIED` is a value in the enum, and choosing it for a caller would set the account to
  something it did not ask for.

  `get_current_margin_window/2` carries both kill-switch flags. An account that believes it
  is on intraday margin while the switch is enabled has more leverage in its plan than in its
  account.

  `supported_instrument_types` gains `:future`. `:perp` stays absent: Advanced Trade's
  perpetuals are the INTX endpoints, which are `APPROVED-SKIP` as deprecated, and declaring a
  surface this package does not reach would be a claim about the venue standing in for one
  about the package.

- **Coinbase Prime custodial staking** — `DpExchange.Coinbase.Prime`, all nine endpoints,
  with `stake/3` and `unstake/3` now live on the facade.

  **A different product, host and signing scheme.** Everything else in this package talks to
  `api.coinbase.com/api/v3/brokerage` and signs a CDP JWT; Prime talks to
  `api.prime.coinbase.com/v1` and signs an HMAC under an access key, a passphrase and a
  signing key that Advanced Trade neither issues nor accepts. Two of the three credentials
  is `{:error, :missing_prime_credentials}` rather than a request that is signed and wrong.

  **These are not the CDP Staking API.** Those seven are on-chain: they take a wallet
  address and return **unsigned transactions for the caller to sign and broadcast**.
  Reaching them through `stake/3` would be this family's recurring failure at its most
  expensive — a caller believing it had staked while holding a transaction nobody sent.

  **Two scopes, and this package picks neither for you.** Prime publishes every staking
  operation across a portfolio and again on one wallet, and the two are not interchangeable:
  a portfolio-scoped unstake redeems across every wallet in the portfolio. `stake/3` and
  `unstake/3` follow only what the caller said — a `:wallet_id` means the wallet, its
  absence means the portfolio — and `opts[:portfolio_id]` is required, refused as
  `{:error, :missing_portfolio}` before a request is made.

  Four callbacks stay declared **absent with the reason**: Prime publishes no rate schedule
  and no staking history at either scope; `staking/status` names one wallet and is not
  "every staked position, one per asset" (reachable as `Prime.staking_status/4`); and
  `claim_rewards` is a write that moves accrued rewards, not a report of what accrued.

  **Nothing here has been run against Prime.** The paths are read from the vendor's pages on
  2026-08-31 — thirteen pages, nine endpoints, four pairs documenting one path under two
  names — and the signing scheme from Prime's authentication documentation. This repository
  holds no Prime credential and money-moving endpoints are answered in production, not by a
  test here. Responses come back as the venue's own maps for the same reason: a
  `Types.StakingBalance` built from an unverified field name is a plausible number in the
  wrong field.

- **Payment methods and the internal move**: `list_payment_methods/2`,
  `get_payment_method/3` (`GET /payment_methods`, `GET /payment_methods/{id}`) and
  `transfer_internal/4` (`POST /portfolios/move_funds`).

  **A payment method's flags disagree with each other.** Each row carries `verified`,
  `allow_deposit` and `allow_withdraw`, and a method verified for deposit is routinely not
  verified for withdrawal. Rows stay the venue's own maps and no "usable" boolean is
  synthesised from them — collapsing the flags is what makes a caller move fiat through a
  method the venue refuses.

  **`get_payment_method/3` is the read; the listing is a snapshot.** A method's state
  changes without the account doing anything, and selecting the row out of an earlier
  listing answers with whatever was true when that listing was taken.

  **`transfer_internal/4` moves nothing off Coinbase** — no chain, no address, no network
  fee. Both portfolio uuids are required and neither is defaulted: a move missing either is
  `{:error, :missing_portfolio}` before a request is made, because the alternative is
  shifting funds between portfolios the caller never named. The amount is sent in full
  notation, since `Decimal.to_string/1`'s scientific form is not a number this venue reads.

### Changed

- **Core dependency moves to `~> 0.1.33`**, and with it twelve callbacks are now declared
  rather than missing. Nine are declared **absent with the reason**, checked against the
  venue's own reference on 2026-09-01: Advanced Trade publishes no allowlist
  (`request_approved_address/4`, `remove_approved_address/3`), no networks list
  (`list_networks/2`), no fiat registration (`add_payment_method/2`), no fee promotions
  (`list_fee_promos/1`), no FX publication (`get_fx_rate/3`), no notional valuation
  (`get_notional_balances/3`) and no custody product (`list_custody_fees/2`).

  **`get_transactions/2` is absent for a different reason worth stating.**
  `/transaction_summary` exists and is *not* it: that endpoint reports what the account
  traded in a window and what it cost, not an enumeration of deposits, fees and
  adjustments. Returning it here would have answered a different question while looking
  like this one.

- **`quantization/1` — what the venue will actually accept**, and `Rest.get_product/2` for
  the whole record. Both were `:unsupported`.

  **The venue names four increments and they are not interchangeable.** `quote_increment`
  bounds the *price* and `base_increment` the *quantity*; a caller rounding a price to the
  base increment produces an order the venue rejects on a field it did not name. Both
  minima are carried too — `base_min_size` is units and `quote_min_size` is cash, and a
  market order sized in cash is bounded by the second where a limit order in units is
  bounded by the first.

  `status` is the venue's own word, unmapped: a boolean would lose the difference between a
  product that is paused and one that is gone.

- **`get_symbols/1` reads the authenticated catalogue when a credential is present.** Third
  and last of the public/private path corrections — the book, the candles and now the
  product list were all reading `/market/…` regardless.

- **`get_trades/2` — the public tape.** `get_price/2` already reads this payload and keeps
  only the newest print, because a `Quote` has room for one price; the rest were discarded
  at the boundary. This returns them.

  Not `get_trade_history/2`, which is the credential's own fills. `broken` is `false` on
  every print — the ticker publishes no bust flag, and a venue with nothing busted reports
  nothing busted.

- **`get_historical_prices/4` reads the authenticated candles path when a credential is
  present.** The venue publishes the same candles twice — `/market/products/…` public and
  `/products/…` for a credential — and this always called the public one, so a caller
  holding a credential was silently forgoing whatever the authenticated view adds. Same
  correction as the product book.

- **`get_order_book/2` — depth, which this package declared `:unsupported`.**
  `GET /product_book` for a credential and `/market/product_book` without one — the venue
  publishes the same book twice, and reading the public one while holding a credential
  would silently forgo whatever the authenticated view adds. The venue's `limit` and
  `aggregation_price_increment` are passed
  through.

  **Both sides come back as the venue ordered them.** Re-sorting would hide a venue that
  sent a crossed or out-of-order book, which is exactly the thing worth seeing.

  **A book the venue did not date is refused.** A depth snapshot carrying the client's clock
  cannot be told apart from a current one, and a stale book read as current is the most
  expensive wrong number here. `sequence` stays `nil` — the endpoint publishes none, and a
  caller must not learn to detect stream gaps from a REST book.

### Fixed
- **`get_top_of_book/2` now carries the sizes.** It read `/products/{id}/ticker`, which
  publishes `best_bid` and `best_ask` and nothing about how much is there — so `bid_size`
  and `ask_size` were `nil` on every response.

  That `nil` was honest and it was avoidable: the venue publishes `/best_bid_ask`, whose
  pricebook carries the size at each level. **A price without a size is half a top of
  book** — a caller sizing against the best bid needs to know whether there is 0.01 there
  or 40, and `nil` gave it no way to ask.

  An empty side is still `nil` rather than zero: one side of a book can genuinely be empty,
  and zero would claim someone is quoting nothing at a price of nothing.

- **`get_trade_history/2` — past fills.**

  **`trade_type` is not decoration.** Regular fills carry `FILL`; the venue also emits
  `REVERSAL`, `CORRECTION` and `SYNTHETIC` for adjusted ones, and a reversal is not a trade
  that happened. `Core.Types.Fill` has no field to say which is which, so summing a mixed
  list produces a position and a cost basis that are both wrong and both plausible. This
  returns **only `FILL` rows by default**, and `opts[:trade_types]` widens it — returning
  all four under a type that cannot distinguish them would be a substitution, and refusing
  them entirely would hide corrections the venue made.

  A fill the venue did not date is **refused**, not stamped with the local clock: a fill is
  an event at a moment, and a client timestamp places it wrongly in a history while looking
  entirely reasonable.

  `fee_currency` is `nil` rather than the pair's quote guessed from the symbol — a fee can
  be charged in a third asset and often is. `UNKNOWN_LIQUIDITY_INDICATOR` maps to `nil`,
  because neither `:maker` nor `:taker` is an honest answer to the venue saying it does not
  know.

  Filters go to the venue rather than being applied to the page it returned, and the walk
  follows `cursor` to a page bound.

- **`get_balances/2` and `get_accounts/2`.** The package could not say what the credential
  holds.

  **The venue reports `available_balance` and `hold` and no total.** The total here is
  their sum — arithmetic on two numbers the venue stated, not an estimate — and it is `nil`
  when either is missing rather than the other one alone. "Available 1.25, total unknown"
  and "total equals available" are different claims, and a consumer sizing against the
  second when the first is true trades against money that is held.

  **The endpoint pages, at 49 by default and 250 at most, and this follows the cursor.** A
  caller reading one page holds some of its balances with nothing to say which are missing,
  and every number on that page is real — which is what makes stopping there worse than
  failing. `@max_account_pages` bounds it, so a server that always says `has_next` errors
  rather than looping inside a facade call.

  `get_accounts/2` is separate because an account is more than a number: a caller routing an
  order needs the uuid and the platform, and a caller sizing one needs the balance.
  Collapsing them would lose the first. `opts[:uuid]` reads the single-account endpoint.

  `:timestamp` is when the request was made — a balance has no venue event time.

- **`convert/4` and `get_trade_volume/2` (Core 0.1.22) are declared unsupported, with the
  reasons checked.** Advanced Trade's convert is the **two-step** form —
  `POST /convert/quote`, `POST /convert/trade/{id}`, `GET /convert/trade/{id}` — which is
  `quote_conversion/4` and friends, scheduled separately. The one-step `POST /conversions`
  belongs to the **Exchange** API, a different product this package does not reach.
  `/products/volume-summary` is market volume and lives there too; `get_trade_volume/2`
  asks what *this account* traded, which Advanced Trade does not aggregate.

- **`preview_replace/4` and `close_position/3`.** Two documented endpoints this package had
  no facade for.

  `POST /orders/edit_preview` prices an amendment before it is made. It is not
  `preview_order/3` with an order id: the venue prices the amendment against the resting
  order's own state, including whatever of it has already filled, and its response carries
  `average_filled_price` and `order_margin_total` — numbers a fresh order does not have.
  It takes the same `:price` / `:quantity` change set `replace_order/4` does and refuses
  anything else before the request.

  `POST /orders/close_position` flattens a position by having the venue place the closing
  order. **The returned `Order` carries no side.** The venue never states one, and it
  worked the side out from a position this package did not read — filling in `:sell`
  because closing is usually selling is wrong exactly where it matters, on a short. The
  order type, time in force and size *are* read, from the `order_configuration` the venue
  echoes back, and a configuration key this package does not recognise leaves them `nil`
  rather than picking the nearest.

### Fixed

- **`cancel_all_orders/2` is declared unsupported, with the reason checked.**
  `POST /orders/batch_cancel` takes an explicit `order_ids` list — it is the endpoint
  `cancel_order/3` already uses, one id at a time. There is no "cancel everything" call
  here, and assembling one from `get_orders/2` plus a batch would be N partial outcomes
  with no way to reach an order that appeared between the listing and the cancel.

- **BREAKING: `get_historical_prices/4` returns `Core.Types.Candle`. It was returning
  `Quote`s with `price: close`.**

  The venue sends open, high, low and close for every bar. Three of them were discarded
  here, at the boundary, where no caller could see it happen — and everything that came out
  was a real number, so nothing looked wrong. A caller reading `price` was holding one
  corner of a bar with no way to learn it.

  **This is the same defect the coverage plan's 2.10 found in Schwab**, with the same
  reasoning behind it, still live here after that one was fixed. The fake had it too: it
  returned `get_price/2`'s `Quote`, so the suite agreed with the bug it existed to catch.

  Bars now carry all four prices and `:opened_at` — the venue's own bucket start, used
  as-is. A bar the venue did not date is refused with `:missing_venue_timestamp` rather
  than stamped with the local clock, which would place it wrongly while looking right.

### Fixed
- **This package claimed the venue has no order preview and no atomic replace. It has
  both.** `supports_order_preview` and `supports_order_replace` were declared `false` on
  those claims, and neither was checked against the venue's reference. Coinbase publishes
  `POST /orders/preview` and `POST /orders/edit`; both flags are now `true` and both
  endpoints are implemented.

  The replace claim was the worse of the two. Its moduledoc called
  `supports_order_replace: false` "a claim about **risk** rather than convenience", because
  cancel-then-replace opens a window in which no order is live. The risk was real and the
  claim was wrong: **the package was describing a hazard it was creating by not implementing
  the endpoint that avoids it.**

### Added
- **`preview_order/3`** builds the same `order_configuration` as `place_order/3`, so a
  preview is a preview of the order that would actually be sent. **A `200` carrying a
  populated `errs` is a refusal** — returning it as a successful preview would tell a caller
  its order is fine when the venue has already said otherwise. A `warning` is passed through
  and does *not* make it a refusal.
- **`replace_order/4`** edits price or size in place. **Any other change is refused rather
  than dropped**: a caller trying to change the side is describing a different order, and
  editing only the price would leave it holding one it did not ask for. The venue's edit
  response carries no order body, so the order is **read back** rather than reconstructed
  from the request — reporting what was asked for as though the venue had confirmed it is
  the mistake this whole contract is written against.

### Added
- **`cancel_order/3`, `get_order/3`, `get_orders/2`.** The order lifecycle, where there was
  none.

  **Cancellation is a batch endpoint that refuses per order.** `POST /orders/batch_cancel`
  answers with a `results` array carrying its own `success` and `failure_reason` per id, so
  a `200` says nothing about whether anything was cancelled. A batch of one is still a
  batch. An order already filled comes back as a **refusal**, not an `:ok` — "I cancelled
  it" and "it was not there to cancel" are different facts, and a caller retrying on the
  second is chasing nothing.

  **`CANCEL_QUEUED` maps to `:open`, not `:cancelled`.** An order accepted for cancellation
  is still live until the venue says otherwise; reporting it gone invites a second order for
  the same exposure.

  **A status, side, order type or time-in-force this package does not recognise is `nil`,
  never the nearest atom.** A venue adding a word later produces an absent field rather than
  a plausible wrong one.

  `get_orders/2` filters at the venue rather than in this package — a client-side filter
  over one page would silently drop matching orders sitting on the next. **It returns one
  page and does not follow the cursor**, which is stated rather than left for a caller to
  discover while reconciling.
- **`place_order/3`.** This venue could not place an order; it can now.

  Coinbase names the order type and the time-in-force in a **single key** —
  `limit_limit_gtc`, `market_market_ioc`, `stop_limit_stop_limit_gtd` — and the set of names
  is sparse. There is no `limit_limit_ioc`, no `market_market_gtc`.

  **A pair the venue does not name is refused before the request is sent.** Sending
  `{:limit, :ioc}` as `limit_limit_fok` would place an order that fills-or-kills where the
  caller asked for immediate-or-cancel, and every field in the request would look right.

  Three further refusals rather than defaults: a limit without a price, a stop-limit without
  a stop price, and a market order sized in neither base nor quote. `post_only` is omitted
  when unset rather than sent as `false`, because silence is not a decision to take
  liquidity.

  A `200` carrying `success: false` is a **refusal**, not a placed order.

  `client_order_id` is the venue's idempotency key: a caller's own is passed through, and a
  v4 UUID is generated from the VM's CSPRNG when absent.

### Added
- `DeprecatedEndpointsTest` — fails the build if any code path constructs one of Coinbase's
  six vendor-deprecated INTX endpoints. They are absent today; nothing kept them absent.
- `docs/reference/coinbase/endpoints-enumerated.tsv` and a rewritten inventory: the documented
  surface is **712 REST operations and 46 socket channels**, enumerated endpoint by endpoint
  from all 806 reference pages, replacing a page count. **Deribit alone was recorded as 37 and
  is 115** — Coinbase renders it as twelve sibling trees with no `deribit` in their paths.
- Prime's custodial staking enumerated: **13 documentation pages, 9 endpoints**, four pairs
  being duplicate pages for one path.

### Added
- Repo scaffold from the DpExchange standard; extraction pinned to the host's
  `553fa787` with its working-tree state recorded, since the Coinbase subtree was dirty
  at extraction time.
