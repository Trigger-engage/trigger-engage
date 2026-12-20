# Changelog

All notable changes to TriggerEngage are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project aims to follow
semantic versioning once it reaches 1.0. Dates are ISO-8601.

## [Unreleased]

### Added

- **A/B tests on broadcasts.** A draft broadcast can send 2–4 versions of its message (subject,
  preheader, body), each to a weighted share of the segment. The split is exact and stored per
  recipient, so retries keep each person's version. The delivery report shows sent, delivered,
  opened and clicked per version and marks the leader by open or click rate. Needs
  `php artisan migrate`. See [A/B testing](https://github.com/Trigger-engage/server/blob/main/docs/guides/ab-testing.md#broadcasts).
- **Test on part of the audience, then send the winner.** An A/B broadcast can go to a test group
  first (1–99% of the audience) and hold everyone else back. Send the winning version to them from
  the delivery report, or let it go automatically after a set number of hours (driven by
  `engage:tick`; with no clear leader nothing is sent and a person picks). The MCP draft tools take
  `ab_test`, and `send_broadcast_winner` sends the winner. Needs `php artisan migrate`.
- **Broadcast goals and trustworthy results.** A broadcast can name an event that counts as
  success within 1–30 days (e.g. `session_booked`), counted per A/B version or as one line on an
  untested broadcast. A/B results now say whether the gap can be trusted (too early / not clear /
  clear at 95% confidence), count unsubscribes per version, and link to each version's messages.
  The composer estimates the smallest gap a test can detect, warns that Apple Mail inflates open
  rates, sends a test of any version, and finally exposes the push notification title. The MCP
  draft tools can set versions and goals. Needs `php artisan migrate`.

- **The Boltplane logo.** TriggerEngage has a real mark: a send-dart whose fold-crease is a
  lightning bolt — an event fires, a message flies. It replaces the TE slab monogram across
  the website (nav and footer lockups, comparison badges, favicon, app icons, and the social
  og-image).
- **Brand kit page.** `triggerengage.com/brand.html` documents the mark, tile, lockups,
  colour palette, and typography, with downloadable SVG/PNG assets under
  `website/assets/brand/`. Linked from the homepage footer.
- **Expo push channel.** A second push driver alongside OneSignal, for teams shipping React
  Native apps with Expo. Connect it under **Channels → Push → Expo**; no project ID is
  required (the push token names the project), and an access token is only needed when the
  Expo project enforces one.
- **Device-token addressing.** Expo is addressed by device token rather than by user alias, so
  profiles carry their tokens on the `expo_push_tokens` attribute (a list; `expo_push_token`
  is accepted for a single device). One send fans out to every token on the profile. Values
  that are not Expo tokens are ignored, and a profile with no usable token is skipped without
  creating a message.
- **Receipt polling.** Expo publishes no delivery webhook, so `engage:tick` now queues
  `PollExpoPushReceipts` per workspace to drain the ticket ids recorded on each send and
  settle messages as `delivered` or `failed`. The scheduler must be running for Expo pushes to
  progress past `sent`.

### Notes

- A partial fan-out failure still counts as `sent` — one unreachable device does not hide a
  delivered one; the rejected tokens are recorded on the message's error field. Only a
  rejection of every token fails the message.
- A `DeviceNotRegistered` response prunes that token from the profile instead of suppressing
  the person. Suppression is a permanent, channel-wide gate, and a reinstall issues a fresh
  token — suppressing would mute someone who is reachable again.
- Expo retains receipts for roughly 24 hours; messages older than that stop being polled and
  keep the last state that could be confirmed (`sent`).

## [0.6.0] — Segment management parity — 2026-07-18

Segment management catches up with the features teams expect from hosted platforms.

### Added

- **Nested rule groups.** Rule segments now compose AND/OR groups up to three levels deep
  (`{kind: "group", match, conditions}`), so audiences like *city is Lagos AND (premium OR
  student)* are expressible in the builder via a recursive **+ Group** editor.
- **Event count conditions.** Behaviour conditions accept `count_operator` (`gte`/`lte`/`eq`)
  + `count` to match people who performed an event *at least / at most / exactly* N times in
  the window, not just did/did-not.
- **Segment-membership conditions.** `{kind: "segment", segment_id, in}` rules match members
  (or non-members) of another segment, evaluated against materialized membership so chained
  references always terminate; self-reference is rejected.
- **Audience preview.** The rule builder's *Preview audience* button estimates the match count
  and shows sample profiles before saving (`POST /segments/preview`, nothing persisted).
- **CSV import & export.** Manual segments accept CSV uploads (match by `external_id`/`email`,
  optional create-missing, 5000-row cap, membership source `import`); every segment's member
  list streams out as CSV.
- **Duplicate segment.** One click copies rules/type/description ("Name (copy)"); rule copies
  recompute immediately, manual copies snapshot the membership.
- **Segment-triggered journeys.** Confirmed membership changes emit `segment_entered` /
  `segment_left` events (payload: segment id, public id, name), and trigger nodes accept
  optional payload **filters** so an automation can start only for one segment. Entering
  All people (profile creation) is deliberately not recorded.
- **Segment filter journey step.** A `segment` node branches on current materialized
  membership (*is in* / *is not in*); the builder step compiles non-matching people to exit.
- **Broadcast from a segment.** The segment card's *Broadcast* link and the Manage page's
  *Create broadcast to this segment* button open the broadcast form with that audience
  preselected (`/broadcasts?segment=<id>`, workspace-scoped).

### Notes

- No schema changes. Existing flat rule shapes remain valid; the validator normalizes old and
  new shapes identically. Deploy the server before authoring nested rules.

## [0.5.0] — Customer.io parity — 2026-07-11

Four capabilities closing the biggest gaps against hosted lifecycle-messaging platforms.

### Added

- **Rule-based (behavioural) segments.** A new segment type with a boolean rule over
  attributes and event behaviour (e.g. *booked but not attended in 30 days*, *inactive
  14 days*, *premium plan*) that recomputes itself — incrementally per person on events and
  profile edits, and on a periodic scheduler sweep for time-based drift. A rule builder on
  the Segments page, editable after creation. See [Segments](https://github.com/Trigger-engage/server/blob/main/docs/guides/segments.md).
- **A/B testing.** A `split` journey node that routes each person to one of 2–4 weighted
  message variants (deterministic per person, so retries never reshuffle), converging back to
  the journey. Live per-variant entered / converted / rate results on the automation editor.
  See [A/B testing](https://github.com/Trigger-engage/server/blob/main/docs/guides/ab-testing.md).
- **Anonymous → identified merge.** Track events and profiles against a device/session
  `anonymous_id` before signup; on identify, the anonymous history (events, messages, runs,
  suppressions, segment memberships, attributes) is folded into the known person. The SDK
  `identify()` and `event()` gained an optional `anonymousId` argument (backward compatible).
  See [Anonymous → identified](https://github.com/Trigger-engage/server/blob/main/docs/guides/anonymous-identity.md).
- **Analytics dashboard.** A time-series Analytics page: message volume (sent vs delivered),
  delivery funnel, runs/day, events/day, per-channel breakdown, and period-over-period deltas
  over a 7/14/30/90-day window. See [Analytics](https://github.com/Trigger-engage/server/blob/main/docs/guides/analytics.md).
- Documentation set: monorepo README, docs index, concepts, HTTP API reference, and per-feature
  guides.

### Notes

- Migrations add `people.anonymous_id` (and make `external_id` nullable),
  `event_occurrences.anonymous_id`, and `segments.rules` / `segments.recomputed_at`. Deploy the
  server before the clients that use the new SDK arguments.

## [0.4.0] — Dogfood — planned

Point the Mytherapist.ng backend at TriggerEngage behind `CustomerIoService`, run in shadow
mode alongside Customer.io, compare, and cut over. See [PRODUCTION.md](https://github.com/Trigger-engage/server/blob/main/PRODUCTION.md).

## [0.38.0] — Dual-mode distribution

- The same server code runs standalone **or** as the `trigger-engage/server` Composer package,
  with isolated migrations, configurable routes and prefixes, host authorization gate, published
  UI assets, and direct in-process SDK dispatch.

## [0.37.0] — Customer profiles

- Searchable People UI, typed property editor, API/SDK property mutation, profile activity and
  segment context, and legacy `attributes` compatibility.

## [0.36.0] — Content authoring

- Visual email composer with a lossless HTML/Liquid escape hatch, reusable formatting controls,
  one-click variable insertion, and exact server-rendered preview.

## [0.35.0] — Audiences

- Manual and event-driven segments, SDK membership operations, snapshot-based segment
  broadcasts, queued per-recipient delivery, and campaign reporting.

## [0.3.0] — Production hardening

- Suppressions and signed unsubscribe links, customizable branded template editor with exact
  preview, responsive management shell, batch/backfill API, inbound delivery webhooks, channel
  connection testing, and a metrics dashboard.

## [0.2.0] — The canvas

- React Flow journey builder, branch nodes, versioned publishing, SMS (Termii) and push
  (OneSignal) channels, and per-run timeline views.

## [0.1.0] — Engine core — 2026-07-10

- Founding milestone: schema, ingestion API, Laravel SDK with a test fake, email channel
  (SMTP + ZeptoMail), the durable automation engine (trigger → delay → email) with idempotent
  ingestion and no-double-send guarantees, workspaces, and API keys.

[0.5.0]: https://github.com/Trigger-engage/server/blob/main/PROGRESS.md
[0.1.0]: https://github.com/Trigger-engage/server/blob/main/PROGRESS.md
