# bitdrift Instrumentation Guide

**Version 1.5**: POC criteria moved to [poc-criteria.md](poc-criteria.md); adds SC-13..SC-20, PRE-7..PRE-9 and REQ rows to the step mapping.

**Version 1.4** — adds a mandatory post-instrumentation iteration: first discover and validate the sessions, events, spans, network traffic, and crashes the app actually sends (Step 19), then build a substantial portfolio of crash workflows, operational workflows, and dashboards from that observed data (Step 20).

**Version 1.2** — paired screen views with spans: Steps 4 and 10 instrument the same journey elements, Step 9 adds a cold-start span waterfall, and a [worked example](examples/journey-span-instrumentation.md) collects the traps. (1.1 added the account-side evaluation portion: crash-reporter cross-linking, crash/CUJ workflows and dashboards, and an evaluation readout.)

A platform-neutral, step-by-step guide for instrumenting **any** mobile app with the bitdrift Capture SDK — **by prompting an AI coding agent**. Each step is a ready-to-use prompt. Steps 1–18 drive the **bd-instrumentation** skill to do the actual app-code work (write the call sites, wire the build, and recommend verification); Step 19 discovers and validates incoming account data with **bd-cli**; Step 20 creates server-side workflows and dashboards with **bd-cli** and **bd-cuj**; Step 21 writes up the result and touches neither. You don't write the code; you run the prompts in order and the skills handle the platform-specific details on Android, iOS, or React Native.

Choose a scope before starting: **local-only** runs Steps 1–18 and does not require
account-side discovery, workflows, or dashboards; **full-poc** runs Steps 1–21 and requires
explicit authorization and authenticated account access. Builds and tests are
recommended evidence, not mandatory for every prompt. If you cannot or do not want
to build, ask the agent to mark build checks `DEFERRED` and complete static/runtime
checks instead; it must not claim a deferred build passed.

Each step also lists the bitdrift feature it **unlocks** and the relevant **docs**, so you know what each prompt buys you.

The order is tuned for a proof-of-concept: stand up the SDK (1–3), then light up the timeline with the highest-value signals first — screen views, user identity, and network (4–6) — before layering on logs, performance, and operational features (7–18). This follows bitdrift's [Integration first steps](https://docs.bitdrift.io/product/first-steps). The post-instrumentation iteration then separates **observing the data contract** (Step 19) from **creating account-side artifacts** (Step 20), followed by an evidence-backed evaluation readout (Step 21). Steps 4–18 are independent of each other, so run only the prompts you need, in any order that suits your app.

> **Steps 4 and 10 are a pair.** Screen views define the journey; spans time it. Run Step 4 and the funnel tells you *where* users drop off; run Step 10 against the same list of screens and it also tells you *how long each step took*. The default is to span every journey element, not one hand-picked flow — see the [pairing rule](#10a-the-pairing-rule) in Step 10.

> **The prompts are platform-neutral.** Run the same prompt whether the target is Android, iOS, or React Native — the skill detects the platform and applies the right APIs. See [Platform notes](#platform-notes) at the bottom for per-platform specifics the skill handles for you.

> **Prefer to run this unattended?** This guide is the *human* reference — you read it and paste prompts in order. For a fully autonomous run (no human in the loop), use the companion **[AGENT_INSTRUMENTATION_GUIDE.md](AGENT_INSTRUMENTATION_GUIDE.md)** runbook, which adds a halt-on-failure preflight, a default for every decision point, and verification gates an agent can check by itself. Point your agent at that file and say *"execute this runbook."*

> **Mapping to your POC.** Every step below lists the **POC criteria** it satisfies (`SC-n`, `PRE-n`). [poc-criteria.md](poc-criteria.md) defines every ID; the [POC coverage matrix](#poc-success-criteria-coverage) at the bottom shows the step(s) that cover each one. If you're working from your own POC scope document, map its rows to these IDs.

---

## Setup — install the skills first

These prompts assume your agent (Cursor, Codex, Copilot, or any skills-compatible agent) has bitdrift's skills installed:

- **bd-instrumentation** — installs and instruments the Capture SDK; detects the platform and whether the SDK is already present, then does a fresh install or extends an existing integration. This is the skill Steps 1–18 drive.
- **bd-docs** — fetches live bitdrift documentation at query time.
- **bd-post-instrumentation** — runs the read-only Step 19 discovery/data-contract gate: representative sessions, exact matcher values, Timeline evidence, and Issue/crash shape. It hands off without making account changes.
- **bd-observability-portfolio** — runs the authorized Step 20 workflow/dashboard portfolio: crash workflows, focused operational workflows, alerts, and curated dashboards, built from Step 19's catalog.
- **bd-cli** — provides the CLI syntax, live schemas, and account operations that both post-instrumentation skills use. Its **IssueMatch recipes** write and deploy server-side crash-classification scripts (Ripsaw, formerly called BDRL).
- **bd-cuj** — provides the Critical User Journey stack used by `bd-observability-portfolio` for one validated journey.

Install and authenticate the `bd` CLI (macOS, Homebrew):

```bash
brew tap bitdriftlabs/bd
brew install bd
bd auth   # browser login; for CI/automation use --api-key <key> or the BD_API_KEY env var
```

Then install the skills with [skills.sh](https://skills.sh/) (requires `node`/`npm`):

```bash
npx skills add bitdriftlabs/bd-skills
# update later with: npx skills update --all
```

The skills follow the [agentskills.io](https://agentskills.io/) open standard. See the [CLI Quickstart](https://docs.bitdrift.io/cli/quickstart) and [Agent Skills docs](https://docs.bitdrift.io/product/skills/overview).

If you have the cli and skills installed make sure to update them both before using them with `brew upgrade` and a reinstall of the skills. Additionally you should authenticate the CLI to your account with `bd auth` before beginning.

> **Tip:** you can run several steps at once — e.g. *"install the bitdrift Capture SDK in this app, then add screen tracking and network monitoring"* — and the skill sequences the work. The single-step prompts below are the reference for what's available.

---

## 1. Add the dependency

> **Prompt:** *"Install the bitdrift Capture SDK and build-tool plugin in this app."*

The skill adds the SDK dependency and the build plugin (which handles automatic network instrumentation and symbol/mapping uploads).

**Unlocks:** Everything. No other step works without this.

**POC criteria:** PRE-0 (current bitdrift SDK required) — the foundation every other criterion builds on.

**Docs:** [SDK Quickstart](https://docs.bitdrift.io/sdk/quickstart)

---

## 2. Start the Logger

> **Prompt:** *"Initialize the bitdrift logger at app startup, as early as possible in the launch path."*

The skill starts the logger with your SDK key and a session strategy (Step 3), before any other SDK call.

**Ask for the `startResult` callback and check `getSdkStatus()`.** Since SDK 0.23.0, `start(...)` takes an optional `startResult` callback that reports either the logger instance or an initialization error, and `getSdkStatus()` returns a point-in-time snapshot — initialization state (`NotStarted` / `Loaded` / `Running` / `Disabled`), last handshake time, last config-delivery time. Wire both during a POC. Without them, a wrong SDK key or a blocked egress path looks identical to "the app just isn't logging yet," and you find out via an empty dashboard 20 minutes later instead of at the call site.

**Know what the default `Configuration` turns on.** `enableFatalIssueReporting` defaults to **true** (crash/ANR capture with no extra work) and `sessionReplayConfiguration` defaults to **enabled** — see [Step 17](#17-session-replay-wireframe--on-by-default), which is a decision to *confirm or disable*, not one to enable. `sleepMode` defaults to disabled; set it to enabled only if you want the SDK to start in minimal-activity mode.

**Unlocks:** Instant Insights dashboards (app launches, crashes, network, resources), the session Timeline, and all automatic instrumentation (memory pressure, battery, orientation changes, slow frames, thermal state) — collected immediately after start.

**POC criteria:** SC-3 (Crash Detection — automatic crash capture with full session context), SC-4 (Memory Monitoring — continuous memory tracking), SC-6 (Session Management — log-everything-on-device), SC-10 (Visual Performance — slow-frame/jank & responsiveness capture). All four are automatic once the logger starts; no extra call sites needed.

**Docs:** [Configuration](https://docs.bitdrift.io/sdk/features/configuration), [Automatic Instrumentation](https://docs.bitdrift.io/sdk/features/automatic-instrumentation)

**Android implementation note:** In current Kotlin artifacts, the fixed strategy is
constructed as `SessionStrategy.Fixed()` (not `SessionStrategy.Fixed`); confirm the
signature against the installed SDK before compiling. The Android `startResult` failure
value is an SDK error value, not necessarily a `Throwable`, so log or stringify it rather
than passing it to a throwable-only logging overload.

---

## 3. Confirm session strategy

> **Prompt:** *"Use a fixed session strategy for the bitdrift logger."* (or *"…switch to an activity-based session strategy with a 30-minute inactivity timeout."*)

A **fixed** strategy starts a fresh session on every launch — simplest to reason about, ideal for demos and verification. Choose **activity-based** if sessions should persist across process restarts and rotate only after inactivity.

**Unlocks:** Correct session grouping in Timeline.

**POC criteria:** SC-6 (Session Management — full session data available on-demand for a selected device).

**Docs:** [Session Management](https://docs.bitdrift.io/sdk/features/session-management)

---

## 4. Instrument screen views (and pair them with load spans)

> **Prompt:** *"Add bitdrift screen-view tracking for every screen, using a centralized navigation listener where the framework supports one. Then list every screen name the app now emits — this list is the input to Step 10."*

The skill logs a stable, snake_case screen name on each navigation (the label that becomes a Sankey node), preferring a centralized listener so both user and programmatic navigation are captured.

Since SDK 0.22.15, `logScreenView` also captures an up-to-date Session Replay wireframe at the moment of the call — so good screen-view coverage improves [Step 17](#17-session-replay-wireframe--on-by-default) for free.

**Capture the screen-name list, don't just implement it.** That list is the contract Step 10 is verified against — one `<screen>_screen_load` span per screen — and it's also what Step 19's funnel matchers must be checked against. Getting it written down here is what stops a funnel step from naming a screen the app never emits (see [examples/cuj-funnel-pitfalls.md](examples/cuj-funnel-pitfalls.md)).

**Unlocks:** User Journey (Sankey) diagram in Instant Insights — the foundation for funnel analysis. Paired with [Step 10](#10-span-every-element-of-the-user-journey), per-step duration percentiles for the same journey.

**POC criteria:** PRE-1 (Screen Names — app currently lacks them), SC-7 (Insights & Visualization — Sankey/journey dashboards).

**Docs:** [Automatic Instrumentation → Screen Views](https://docs.bitdrift.io/sdk/features/automatic-instrumentation)

---

## 5. Identify users with Entity ID

> **Prompt:** *"Set the bitdrift entity ID at the user identity boundary (e.g. on login)."*

The skill sets the entity ID when the user is known. The value is hashed; plaintext is never stored.

The API is `setEntityId` (Android) / `setEntityID` (iOS) as of SDK 0.23.0 — it was renamed from `registerOpaqueEntityId`/`registerOpaqueEntityID` and is no longer experimental, so older snippets will not compile. Pair it with `clearEntityId` / `clearEntityID` (SDK 0.23.7+) at logout, or the previous user's identity stays attached to the next person to use the device — see [Step 13](#13-new-session-on-user-logout-or-journey-reset).

**Unlocks:** The Entities feature — search any entity by name to see all their sessions, crashes, devices, and last location; queue a recording with **Record Next Online**; bookmark entities to share with your team.

**POC criteria:** PRE-6 (Entities — `Logger.setEntityID`), SC-11 (Customer Support — pick any individual user to support/monitor), SC-5 (Debugging — retrieve a specific user's session via Record Next Online).

**Docs:** [Entity ID (SDK)](https://docs.bitdrift.io/sdk/features/entity-id), [Entities (product)](https://docs.bitdrift.io/product/entities)

---

## 6. Capture network traffic

> **Prompt:** *"Enable bitdrift network capture on every HTTP client in this app, and add path templates for any routes with dynamic segments."*

The skill attaches the network integration to each HTTP client and collapses high-cardinality paths.

**Unlocks:** Network tab in Instant Insights (p50/p95 latency, error rate, throughput by endpoint), and network events on the Timeline alongside logs and screen views.

> ⚠️ **Trace-propagation headers are on by default.** Once network capture is active the SDK injects a distributed-tracing header into instrumented outgoing requests — W3C `traceparent` by default, with `b3-single`, `b3-multi`, Datadog (`x-datadog-*`) and `none` also available. The mode is a **server-side runtime variable** (`client_config.trace.propagation_mode`), so it changes with no app release. Raise this before a POC build reaches a real backend: an unexpected header can trip strict CORS preflight, a WAF, or a CDN cache key. iOS exposes `isTracingActive` if you need to check at runtime.

**Excluding noisy endpoints is also server-side.** `client_config.network.request_ignore_match_paths` and `client_config.network.request_ignore_match_headers` (both CSV) drop matching requests without an app change — the right tool for a third-party analytics endpoint that would otherwise dominate the Network tab. Path templates (below) are for *cardinality*; these are for *exclusion*.

**Android plugin specifics.** `automaticOkHttpInstrumentation` defaults to **false** — it must be explicitly enabled in the `bitdrift { instrumentation { } }` DSL. Its mode defaults to `PROXY`, which preserves any `EventListener.Factory` the app already sets (`OVERWRITE` replaces it). **Never combine the plugin's auto-instrumentation with a manual `CaptureOkHttpEventListenerFactory`** — both attach a listener, so every request is logged twice and every metric doubles.

> ⚠️ **High-cardinality paths are required, not optional.** When a path embeds a dynamic segment (user ID, product ID, UUID), every request becomes a distinct value. The dashboard groups metrics by path and enforces **cardinality limits** (~1,000 group-by dimensions / ~30 min, 20,000 total) — exceed them and metrics are **silently dropped**. The prompt above tells the skill to add a stable path template to every dynamic route.

**POC criteria:** SC-2 (Network Monitoring — unsampled HTTP latency/error-rate/throughput per endpoint), PRE-4 (Networking — wrap okhttp/URLSession; custom networking is handled in Step 10), SC-12 (Web views — if the app embeds WebViews, the same network integration extends to them, though WebView instrumentation is **experimental / early-access on both platforms**: Android via the Capture Gradle plugin, iOS as of SDK 0.23.11. On Android it takes **three** things, and missing any one fails silently: the plugin applied with `automaticWebViewInstrumentation = true`, a non-null `WebViewConfiguration` passed to `Logger.start` (without it the injected bytecode short-circuits to a no-op), **and** the individual capture flags — `capturePageViews`, `captureWebVitals`, `captureNetworkRequests`, `captureConsoleLogs`, `captureUserInteractions`, `captureErrors`, `captureNavigationEvents`, `captureLongTasks` — which each default to **false**, so a bare `WebViewConfiguration()` captures nothing. The skill confirms the current API via bd-docs before enabling it, and will stop rather than guess if the docs don't cover it).

**Docs:** [HTTP Traffic Logs](https://docs.bitdrift.io/sdk/features/http-traffic-logs), [Workflow cardinality limits](https://docs.bitdrift.io/product/workflows/actions)

---

## 7. Emit structured custom logs

> **Prompt:** *"Add structured bitdrift logs for the key events in this app (e.g. checkout started, payment failed) — use a stable event name as the message and put variable data in fields."*

The skill emits logs with stable event-name messages and field-based variable data (never interpolated into the message), at the right level (info for business events, warning for degraded state, error for failures), capturing stack traces for caught exceptions.

**Unlocks:** Workflow matching, custom metrics (count, rate, histogram of any field), Timeline breadcrumbs, alert triggers.

**POC criteria:** SC-8 (Log Forwarding & Integration — synthetic logs/metrics from events), SC-7 (Insights & Visualization — custom-metric dashboards). For forwarding an *existing* logging framework see Step 14; for *analytics/beacon* events see Step 15.

**Docs:** [Custom Logs](https://docs.bitdrift.io/sdk/features/custom-logs)

---

## 8. Attach global fields

> **Prompt:** *"Attach bitdrift global fields for session-wide context (e.g. app variant, user tier), and set/remove them as that context changes."*

The skill adds fields that attach to every subsequent log, including a field provider for values that must survive a process restart.

> `user_id` is a special field: when set, it appears in the Timeline session header.

**Unlocks:** Dashboard filtering and slicing by any global field (e.g. isolate a release cohort by `app_variant`).

**POC criteria:** SC-7 (Insights & Visualization — slice dashboards by any dimension), SC-11 (Customer Support — `user_id` in the Timeline session header), PRE-8 (Custom & Global Fields: cohort dimensions set as fields).

**Docs:** [Fields](https://docs.bitdrift.io/sdk/features/fields)

---

## 9. Report app launch TTI + cold-start span waterfall

> **Prompt:** *"Add bitdrift app-launch TTI reporting — capture process start early and report the time to first interactive frame."*

The skill captures the start timestamp in the launch path and reports the elapsed time once the first frame is drawn (once per logger start).

> **Prompt:** *"Break app cold start into a bitdrift span waterfall: a root `app_cold_start` span back-dated to the real process-start time, with child spans for SDK init, first render, and state restore. Keep the existing TTI report as well."*

TTI is one opaque number — it tells you launch got slower, not what got slower. The waterfall splits it into `app_cold_start.sdk_init` (logger start plus identity/field setup), `app_cold_start.scene_render` (the UI framework standing up the first window), and `app_cold_start.state_restore` (your own startup bookkeeping), each nested under the root via the parent span ID so one launch renders as a single waterfall in the Timeline. Keep the TTI report too: it's the population-level chart, and the waterfall is the diagnosis.

> ⚠️ **Custom times are both-or-neither.** Back-dating the root span means supplying a custom **start *and* end** time. Supply only one and the SDK silently tracks the span on system time instead — the span still emits, the chart still fills, and the number is just wrong. Child phases that need no back-dating should pass neither.

> ⚠️ **Clock domain.** A back-dated span start time must be in the clock domain the SDK expects — an **epoch** timestamp. The natural source for launch timing on Android is `SystemClock.uptimeMillis()`, which is monotonic-since-boot; passing it straight through stamps the span's start log in 1970. Convert first. On iOS the trap is the mirror image: a `Date()` captured in a stored static initialises lazily, at the moment TTI is *computed* rather than at launch, and yields ~0. Read process start from the kernel instead.

> **First-launch caveat, worth knowing before you demo.** On the very first launch after a fresh install, `sdk_init` emits but never reaches its chart, while the other phases from the same launch do. It's config timing, not a bug: `sdk_init` ends a few hundred milliseconds into the process, before the on-device workflow engine has fetched and applied its config, so nothing can match it yet. The later phases end well after. From the second launch on, config is cached and `sdk_init` lands normally. The span is in the Timeline waterfall either way — only the chart is affected.

**Unlocks:** App Launch TTI chart in Instant Insights → UX (p50/p95/p99 across your population), plus per-phase launch histograms that say *which part* of launch regressed.

**POC criteria:** SC-1 (Event Tracking — unsampled p50/p90/p99, here for app launch and each of its phases), SC-7 (Insights & Visualization — UX dashboards).

**Worked example:** [examples/journey-span-instrumentation.md](examples/journey-span-instrumentation.md) — §1 for the phase breakdown, §2.5 for the clock-domain trap.

**Docs:** [Automatic Instrumentation → TTI](https://docs.bitdrift.io/sdk/features/automatic-instrumentation)

**Android implementation note:** `Logger.logAppLaunchTTI` currently accepts Kotlin's
`kotlin.time.Duration`, so convert elapsed milliseconds with
`elapsedMs.milliseconds` (and import `kotlin.time.Duration.Companion.milliseconds`).

---

## 10. Span every element of the user journey

> **Prompt:** *"Add a bitdrift span for every element of the user journey: one `<screen>_screen_load` span per screen instrumented in Step 4, and one `journey.<phase>` span per phase of the critical flow, nested under a parent journey span via the parent-span ID. Add a small span-helper file if the SDK's own `trackSpan` can't express parenting, async work, or cancellation on this platform. Then show me a table of screen names against span names and flag anything unpaired."*

Each span emits a start and an end log carrying `_duration_ms`, and children nest under parents to form a Timeline waterfall.

### 10a. The pairing rule

> **Every screen name emitted in Step 4 gets a `<screen>_screen_load` span. Every named phase of the journey instrumented for Step 19 gets a `journey.<phase>` span. Steps 4 and 10 are verified against each other — a screen with no span, or a span naming a screen that is never logged, is a defect.**

This is a change from spanning one hand-picked flow, and the reason is that a single span gives you a number while a set of them tells you when the number is a lie. In the worked example, five unrelated screen spans reporting an *identical* duration is what exposed a total backend outage the app's own error handling had hidden.

Naming: stable `snake_case`, dot-separated for children (`app_cold_start.sdk_init`, `score_products.similarity_pass`). Use **identical span names on every platform** so one chart can compare iOS and Android by filtering on a `platform` global field ([Step 8](#8-attach-global-fields)); different names per platform means two charts you can never put side by side.

Beyond screens and phases, span whatever the app's own hot paths are — custom networking (PRE-4), a heavy compute pass, and — subject to the volume note below — per-row image loads or I/O that runs on every transition.

**Span volume.** There is no documented per-app or per-session emission ceiling and no span-count budget — the SDK uploads nothing by default, so emitting is cheap by design. The ~20 spans this step yields on a typical app is nowhere near any documented limit. Four numbers do constrain you, and only the high-frequency spans above get near them:

- **A span is two logs** — a start and an end sharing one span ID. Double it wherever a log count matters.
- **Record Session streams up to 100,000 logs** per capture (configurable per action). At two logs a span, a per-row or per-transition span is what exhausts this, not twenty named ones.
- **The ring buffer is byte-bounded** — 5 MiB disk / 2 MiB RAM by default, oldest-evicted. More logs per session buys a *shorter retained window*, not an error.
- **Cardinality limits bite on group-by fields, not span counts** — 500 client dimensions per aggregation interval. A span carrying a high-cardinality field is the risk; twenty span names are not.

Under backpressure the SDK **drops logs rather than blocking**, so over-spanning degrades data silently rather than slowing the app. Prefer a sampled or aggregate span to a per-row one.

### 10b. Span hygiene — check every span against this list

Each of these produces a chart that is wrong or empty without producing an error:

1. **The span wraps the try/catch, not the reverse.** A swallowing catch inside the span records SUCCESS on a failed operation — and typically a *fast* one, so the p50 improves when the app breaks.
2. **Cancellation maps to CANCELED, not FAILURE.** On Android this is the common case, not an edge case: `LaunchedEffect(key)` cancels on ordinary scrolling.
3. **No broad `catch (Exception)` inside a span body** — in Kotlin that swallows `CancellationException` before the wrapper sees it, undoing rule 2.
4. **No bare `return` inside a span closure** — it exits the closure, not the caller. Return a signal the caller checks after the span closes.
5. **Custom start times are in the SDK's clock domain** (epoch, not monotonic uptime — see [Step 9](#9-report-app-launch-tti--cold-start-span-waterfall)).
6. **Children pass an explicit parent span ID.** Never an ambient/global span-context stack — concurrent screen loads will attribute spans to the wrong parent.
7. **Every span name is reachable in the app's default configuration** — not only behind a non-default journey mode or an off-by-default feature flag. If it is gated, provide a headless toggle and document it next to the chart.
8. **Chart metadata is set at creation**: `y_axis.unit = MILLISECONDS`, a `TimeSeriesMetadata.title` on every series (without one the UI falls back to the raw aggregated action ID — an opaque hash), and `_result != canceled` filtering where cancellation is routine.

### 10c. Add a helper, don't call `trackSpan` raw

The SDK's own track-span wrapper is enough for a synchronous one-off, but not for a journey. Three gaps, all of which bite here:

1. **No parent forwarding** — `startSpan` accepts a parent ID; the wrapper doesn't pass one, so nothing wrapped in it can nest under a journey span.
2. **Not async/suspend-capable** — essentially every screen-load and journey-phase span wraps suspending or `async` work.
3. **Cancellation → FAILURE** — rule 2 above.

A small per-platform bridge file fixes hygiene rules 2, 3 and 5 once instead of at twenty call sites. **React Native has no span API at all** — there, the equivalent is paired start/end logs correlated by a `_span_id` field with `_duration_ms` / `_result` / `parent_span_id` on the end log, which is the same data shape the dashboard queries. Confirm the current API surface via **bd-docs** before writing call sites.

**Unlocks:** Spans waterfall in the Timeline; per-screen and per-phase p50/p90/p99 histograms across your whole user base, unsampled, by querying `_duration_ms` in Workflows.

**POC criteria:** SC-1 (Event Tracking — precise p50/p90/p99 without sampling bias — *this is the primary step for SC-1*, and the default now covers every journey step rather than the 2–3 flows SC-1's test plan asks for), PRE-4 (Networking — wrap **custom** networking that isn't okhttp/URLSession in spans), SC-13 (Critical User Journeys: per-step latency percentiles), PRE-7 (Custom Spans: spans time journey steps and other custom work).

**Worked example:** [examples/journey-span-instrumentation.md](examples/journey-span-instrumentation.md) — the eight traps in full, with the code that hits them.

**Docs:** [Spans (SDK)](https://docs.bitdrift.io/sdk/features/spans), [Spans Visualization](https://docs.bitdrift.io/product/timeline/spans-visualization)

---

## 11. Implement device identification for support

> **Prompt:** *"Add a bitdrift support affordance — surface a temporary device code / session URL in the app and a support-mode toggle that tags logs."*

The skill surfaces a short-lived device code or session URL and adds a toggle that attaches a `supportlog` field so support can filter to one device.

**Unlocks:** Support teams pull any user's session in real time without shipping debug builds. Works in production.

**POC criteria:** SC-5 (Debugging — ad-hoc/on-demand session capture for a user-reported issue), SC-11 (Customer Support — support any individual user).

**Docs:** [Device](https://docs.bitdrift.io/sdk/features/device)

---

## 12. Upload symbol files for readable crash stacks

> **Prompt:** *"Wire up bitdrift symbol/mapping upload for release builds."* (driven via **bd-cli**)

The skill configures the build plugin to upload mappings/symbols after a release build, or sets up a manual `bd debug-files …` upload.

> The API key used for uploads is your **SDK key** (Admin → SDK Keys), not a separate API key.

**Unlocks:** Human-readable stack traces in the Issues view.

**POC criteria:** SC-3 (Crash Detection — readable crash stacks alongside the full session timeline; pairs with the automatic crash capture from Step 2), PRE-9 (Symbol & Mapping Upload: runs in CI for every release build).

**Docs:** [Issues & Crashes → Uploading Debug Information Files](https://docs.bitdrift.io/sdk/features/fatal-issues)

---

## 13. New session on user logout or journey reset

> **Prompt:** *"Start a new bitdrift session on logout / journey reset, and re-apply the global fields afterward."*

The skill starts a new session at the right boundary and re-applies global fields (they're session-scoped and not carried across a new session).

**On logout specifically, clear the entity ID too** (`clearEntityId` / `clearEntityID`, SDK 0.23.7+). A new session alone does not detach the previous user — without the clear, the next person to use the device inherits their identity in Entities, which is both wrong and a privacy problem. Global fields carrying user context (`user_id`, tier, cohort) need removing on the same boundary.

**Unlocks:** Clean per-user Timeline entries.

**POC criteria:** SC-6 (Session Management — clean session boundaries so on-demand session retrieval maps to one user).

**Docs:** [Session Management](https://docs.bitdrift.io/sdk/features/session-management)

---

## 14. Forward your existing log framework

> **Prompt:** *"Forward this app's existing logging framework (e.g. Timber / CocoaLumberjack / console) into bitdrift."*

The skill bridges your existing logger into bitdrift so those logs land in the Timeline with no change to existing call sites. If the app already has rich logging, run this early.

**Unlocks:** All existing debug logs become searchable in Timeline and usable as Workflow match conditions.

**POC criteria:** PRE-3 (Logging — wrap existing Timber/SwiftyBeaver/CocoaLumberjack), SC-8 (Log Forwarding & Integration — capture existing logs without re-instrumenting call sites).

**Docs:** [Integrations](https://docs.bitdrift.io/sdk/integrations)

---

## 15. Forward analytics / beacon events

> **Prompt:** *"Forward this app's existing analytics/beacon events (e.g. Amplitude, a custom event client) into bitdrift at the single submission point, with the event name as the message and event properties as fields."*

The skill hooks the app's central analytics dispatch point and mirrors each event into bitdrift, so product/usage events land on the Timeline and feed Workflows — without touching every call site. This differs from Step 7 (new structured logs you author) and Step 14 (a logging framework like Timber): here you are bridging an existing **analytics** pipeline.

**Unlocks:** Product-usage analytics in bitdrift (funnels, event rates, behavior metrics) correlated with logs, network, and crashes in one Timeline.

**POC criteria:** PRE-2 (User analytics — forward "beacon" events that track user behavior/product usage), SC-8 (Log Forwarding & Integration), SC-7 (Insights & Visualization).

**Docs:** [Integrations](https://docs.bitdrift.io/sdk/integrations), [Custom Logs](https://docs.bitdrift.io/sdk/features/custom-logs)

---

## 16. Record feature flag exposures

> **Prompt:** *"Record bitdrift feature-flag exposures at the moment of divergence — when a flag value actually affects what the user sees or does."*

The skill records the variant a user is exposed to at the point the flag changes behavior (not at app start), so flag state can be correlated with crashes, performance, and journeys.

**Unlocks:** Slice any metric, crash, or funnel by feature-flag variant; spot regressions tied to a rollout.

**POC criteria:** PRE-5 (Feature flags — forward feature-flag exposures for product-feature visibility), SC-7 (Insights & Visualization), SC-15 (Release & Experiment Regression: exposures let Step 20 attribute a regression to a variant).

**Docs:** [Fields](https://docs.bitdrift.io/sdk/features/fields) — confirm the exact feature-flag exposure API for your SDK version via **bd-docs** (search `feature flag exposure`).

---

## 17. Session replay (wireframe) — on by default

> ⚠️ **Nothing to switch on — replay ships enabled, and that is the intended state.** On both platforms the default `Configuration` sets `sessionReplayConfiguration` to a live configuration object, not `nil`/`null`. If Step 2 started the logger with a default configuration, **replay is already running** and no further work is needed. Turning it off is the only action that takes code, and it should happen only when someone explicitly asks for it.

> **Prompt:** *"Confirm whether bitdrift wireframe session replay is enabled on this build, and tell me the configuration in force."* — or, to turn it off — *"Disable bitdrift session replay by passing a null session-replay configuration at logger start."*

Replay is lightweight and wireframe-based — no screenshots, no video — and reconstructs the user experience while preserving device performance.

If a customer does ask to disable it — an uncleared privacy review, or a performance budget the POC must not exceed — use the second prompt above and record the decision. That is a customer call, not one to make on their behalf: leaving replay on is the default for a reason, since SC-9 is one of the criteria most POCs are judged on and its cost is expected to be low — though "low" is a number Step 17 asks you to actually measure, not assume. Note that [Step 4](#4-instrument-screen-views-and-pair-them-with-load-spans)'s `logScreenView` refreshes the replay wireframe on every navigation, so screen-view coverage and replay fidelity move together.

**Unlocks:** Wireframe session replay in the Timeline — reconstruct what the user saw and did during any captured session.

**POC criteria:** SC-9 (Session Replay — wireframe replay with sufficient fidelity for debugging at <1% CPU/memory impact). Because the feature is on by default, SC-9 is satisfied by Step 2 alone; this step is where you *verify* it and measure the overhead the criterion actually asks about.

> ⚠️ The exact configuration surface is version- and platform-specific. The skill confirms the current method via **bd-docs** (search `session replay`) before changing config rather than guessing.

**Docs:** [Session Replay](https://docs.bitdrift.io/product/timeline) — confirm via **bd-docs** (`session replay`).

---

## 18. Cross-link with your existing crash reporter

> **Prompt:** *"Cross-link this app's bitdrift sessions with our existing crash reporter (Crashlytics / Sentry / Bugsnag) by attaching the bitdrift session URL as a custom tag on every crash report."*

The skill reads the session URL (`Logger.sessionUrl` / `Logger.sessionURL` / `getSessionUrl()`) once the logger has started and attaches it to the incumbent crash tool as a custom key or tag, re-reading it whenever the session rotates.

**`previousRunInfo` is the other half of this.** `Capture.Logger.getPreviousRunInfo()` (Android) / `Capture.Logger.previousRunInfo` (iOS) tells the app, on the next launch, how the previous run ended — a richer `ExitReason` since SDK 0.23.9, not just a boolean. Useful for a POC comparison: it lets the app log its own "we crashed last time" breadcrumb at startup, which is a direct, independent check on whether the incumbent tool and bitdrift agree about what terminated.

**Unlocks:** Every crash in the existing tool links straight to its matching bitdrift session — full logs, network calls, spans, and device state. Lets bitdrift run alongside an incumbent crash tool during a POC instead of replacing it on day one.

**POC criteria:** SC-3 (Crash Detection — full session context alongside the current tool's reports).

**Docs:** [Fatal Issues](https://docs.bitdrift.io/sdk/features/fatal-issues), [Session Management](https://docs.bitdrift.io/sdk/features/session-management)

---

## 19. Discover and validate post-instrumentation data

Instrumentation is complete when the SDK starts; it is not ready for account-side configuration until its **observed data contract** is known. This is a read-only **bd-cli** iteration after at least Steps 1–10. Exercise the target app and journey first, then inspect the received data rather than deriving matchers solely from source code or a product-flow description.

> **Prompt:** *"Use bd-cli to inspect the last [time window] of bitdrift data for this app. Confirm representative sessions and Timeline events, inventory the exact screen names, custom log messages, span names/results, network path templates, global/entity fields, feature-flag values, and available crash/Issue fields. Exercise [checkout / onboarding / login], capture representative session IDs, and write a post-instrumentation signal catalog. Do not create or modify workflows or dashboards in this step."*

The signal catalog must record exact matcher values and evidence, not a vague feature list:

- **Sessions and Timeline:** recent session IDs, their timestamps, and whether screen views, logs, network traffic, spans, replay, and entity context actually appear.
- **Journey data:** exact screen/event names and their order for the exercised flow, branches that are alternatives (not sequential steps), and the observed span names/results that correspond to each step.
- **Operational data:** stable network path templates, fields suitable for filtering, cardinality concerns, and flag values that have enough traffic to compare.
- **Crashes and Issues:** observed report types, symbolication state, and fields available for classification. No observed crash is a valid result; record it as *"no matching crash observed"* rather than inducing one or inventing a classifier.

**Discovery gate.** Stop here and repair instrumentation or generate representative traffic if a session is absent, the target journey cannot be observed, required span names have zero events, or the catalog has only source-derived names. Before any workflow write, produce a source/runtime parity table: every required screen-load, journey-phase, cold-start, and custom span must have (a) a real SDK start/end call site and (b) at least one observed end event with `_duration_ms` and `_result`. A helper that compiles but does not call `startSpan`/`end` fails this gate. An empty funnel is not 0% conversion; it is an unverified matcher. The catalog is the input contract for Step 20. During discovery, do not add restrictive platform/app filters unless the returned session is known to carry those exact dimensions; an over-scoped query can hide valid ingest and falsely report an empty app.


**Unlocks:** A trustworthy, evidence-backed set of workflow matchers and dashboard panels. This prevents technically LIVE workflows from silently charting nothing.

**Worked example:** [examples/post-instrumentation-signal-catalog.md](examples/post-instrumentation-signal-catalog.md).

**Docs:** the **bd-cli** skill; [Timeline](https://docs.bitdrift.io/product/timeline), [Issues](https://docs.bitdrift.io/product/issues)

---

## 20. Build workflows and dashboards from observed data

Use the Step 19 signal catalog to select, create, and verify account-side artifacts. This is server-side configuration, driven by **bd-cli** (crash-classification scripting and dashboard composition) and **bd-cuj** (critical-user-journey automation). It requires authenticated access and authorization to change the target account.

> **Prompt:** *"Using the attached post-instrumentation signal catalog, build the required post-instrumentation portfolio: at least 10 focused workflows, including at least 3 crash/Issue workflows, and 5 curated dashboards. Use bd-cuj for the validated [checkout / onboarding / login] path. Every matcher and panel must be supported by observed data; replace an unsupported idea with another observed signal rather than publishing an empty panel. Exercise the journey after deployment and verify every non-crash chart has data."*

**Required portfolio.** Build focused workflows — one analytic question or coherent event flow per workflow — rather than one giant dashboard workflow. Do not count Instant Insights toward this portfolio.

- **At least 3 crash/Issue workflows:** an overall crash/issue-volume or affected-user view; a crash breakdown by an always-available report dimension such as app version/platform; and an IssueMatch classifier based on observed report fields (ANR reason, OOM memory pressure, stack family, or flag exposure). If no representative crash occurred, still deploy three baseline crash workflows using the CLI's schema-confirmed generic crash/report condition and safe report metadata; record that they are awaiting matching crash traffic. Never omit crash workflows.
- **At least 7 additional workflows:** a bd-cuj journey stack; completion and key-step-duration alerts; TTI/cold-start and screen-load span percentiles; network error/latency analysis; and the highest-signal custom-log/business-event rate or failure workflow. Add more focused workflows for observed flags, resource/jank, entities, or support signals.
- **5 dashboards:** **Stability** (crash/Issue portfolio), **Crash Triage** (classification and affected cohorts), **Business/UX** (Sankey, funnel, conversion), **Performance & Network** (TTI, spans, jank, endpoint health), and **Support & Sessions** (entities when available, otherwise session/network/log triage). Every dashboard must contain multiple populated, purpose-specific panels; replace an unavailable optional panel with another observed signal.

A flow that has branches needs `or_matcher` branches, not a fictional linear sequence. A valid crash workflow can have no matching data; verify its deployed definition and LIVE status, then record that condition honestly.

**Matcher and chart contract.** Verify the deployed definition with `bd workflow describe <ID>` against the catalog. For duration charts, set `y_axis.unit = MILLISECONDS`, give every series a `TimeSeriesMetadata.title`, and exclude `_result = canceled` when cancellation is routine. Label bd-cuj's screen-to-screen measure **"step duration (wall clock)"** and span `_duration_ms` **"screen load (work)"**: the former includes user think time; the latter measures application work.

**Post-deploy gate.** Confirm every created workflow is LIVE. Re-exercise the journey and require data in its Sankey, funnel, and span charts; empty non-crash charts are failures to investigate. Read charts first with the workflow's own target scope, then narrow by platform/app only after confirming those dimensions are present in the observed session. For crash workflows, LIVE status plus a correct observed-data matcher is sufficient when no matching crash occurred.

**Unlocks:** A substantial, data-backed operating surface: focused crash and operational workflows plus five curated dashboards, instead of a sparse set of panels based on assumed event names.

**POC criteria:** SC-3 (Crash Detection — root-cause classification, when observed crash data supports it), SC-7 (Insights & Visualization — 2–3 purpose-built dashboards), SC-11 (Customer Support — a dedicated dashboard when identity/support data exists), SC-13 (Critical User Journeys: bd-cuj funnel, Sankey and step duration), SC-14 (Alerting & SLOs: completion and key-step-duration alerts), SC-15 (Release & Experiment Regression: breakdowns by app version or flag variant), SC-16 (Runtime Workflows: every workflow here deploys with no app change).

**Worked examples:** [examples/crash-workflow-bdrl-examples.md](examples/crash-workflow-bdrl-examples.md), [examples/cuj-funnel-pitfalls.md](examples/cuj-funnel-pitfalls.md), [examples/post-instrumentation-build-readout.md](examples/post-instrumentation-build-readout.md).

**Docs:** the **bd-cli** (IssueMatch recipes) and **bd-cuj** skills; [Workflows](https://docs.bitdrift.io/product/workflows/overview), [Ripsaw scripting](https://docs.bitdrift.io/product/workflows/scripting/overview), [Dashboards](https://docs.bitdrift.io/product/dashboards/overview)

---

## 21. Generate the evaluation readout

> **Prompt:** *"Map every in-scope POC criterion to a concrete bitdrift artifact — a chart, a workflow, a dashboard, or a captured session — and produce a readout a business stakeholder can review, with a portal link or screenshot proving each one."*

Walk the [POC coverage matrix](#poc-success-criteria-coverage) below (or your own POC scope document, mapped to these IDs) and for each in-scope criterion capture: which step/workflow/dashboard covers it, a `bd-cli` command or portal link that proves it, and a status note. The readout uses the IDs and status values from [poc-criteria.md](poc-criteria.md), and covers every in-scope SC and PRE row plus the measurable REQ rows (REQ-1, REQ-4, REQ-5). Build this incrementally as steps complete rather than reconstructing it at the end.

State what was actually confirmed and how. A row that says "deployed" when nothing has flowed through it yet should say that — the honest gaps are what make the verified rows credible, and an all-green readout on day three invites the wrong kind of scrutiny.

**Unlocks:** A criterion-by-criterion, evidence-backed readout — the artifact that actually closes a POC evaluation, not just "the SDK is installed." This is the same deliverable a POC's evaluation-readout milestone calls for.

**POC criteria:** All in-scope criteria — this step is the cross-cutting proof layer, not a single capability.

**Worked example:** [examples/evaluation-readout-sample.md](examples/evaluation-readout-sample.md) — a real readout from this guide run against a demo app, including the criteria left deliberately open with reasons.

**Docs:** N/A — this step composes the outputs of Steps 1–20.

---

## Feature coverage summary

| Step | Prompt drives | bitdrift feature | POC criteria | Docs |
|------|---------------|-----------------|--------------|------|
| 1 | Install SDK + plugin | All features | PRE-0 | [Quickstart](https://docs.bitdrift.io/sdk/quickstart) |
| 2 | Start the logger (+ `startResult` / `getSdkStatus`) | Instant Insights, Timeline, automatic events, session replay | SC-3, SC-4, SC-6, SC-9, SC-10 | [Configuration](https://docs.bitdrift.io/sdk/features/configuration) |
| 3 | Session strategy | Correct session grouping | SC-6 | [Session Management](https://docs.bitdrift.io/sdk/features/session-management) |
| 4 | Screen-view tracking (+ paired load spans) | User Journey Sankey diagram | PRE-1, SC-7 | [Automatic Instrumentation](https://docs.bitdrift.io/sdk/features/automatic-instrumentation) |
| 5 | Entity ID | Entities: per-user history, Record Next Online | PRE-6, SC-11, SC-5 | [Entity ID](https://docs.bitdrift.io/sdk/features/entity-id) |
| 6 | Network capture + path templates | Network tab, request/response correlation | SC-2, PRE-4 | [HTTP Traffic Logs](https://docs.bitdrift.io/sdk/features/http-traffic-logs) |
| 7 | Structured custom logs | Workflow matching, alerts, breadcrumbs | SC-8, SC-7 | [Custom Logs](https://docs.bitdrift.io/sdk/features/custom-logs) |
| 8 | Global fields | Dashboard filtering, session header user_id | SC-7, SC-11, PRE-8 | [Fields](https://docs.bitdrift.io/sdk/features/fields) |
| 9 | App launch TTI + cold-start span waterfall | TTI histogram in Instant Insights → UX; per-phase launch histograms | SC-1, SC-7 | [Automatic Instrumentation](https://docs.bitdrift.io/sdk/features/automatic-instrumentation) |
| 10 | Custom spans **for every journey element** | Spans waterfall, per-screen and per-phase duration histograms | SC-1, PRE-4, SC-13, PRE-7 | [Spans](https://docs.bitdrift.io/sdk/features/spans) |
| 11 | Device identification | Support tooling, production device lookup | SC-5, SC-11 | [Device](https://docs.bitdrift.io/sdk/features/device) |
| 12 | Symbol/mapping upload | Readable crash stacks in Issues | SC-3, PRE-9 | [Issues & Crashes](https://docs.bitdrift.io/sdk/features/fatal-issues) |
| 13 | New session on reset | Clean per-user Timeline entries | SC-6 | [Session Management](https://docs.bitdrift.io/sdk/features/session-management) |
| 14 | Log framework forwarding | Existing logs visible in Timeline | PRE-3, SC-8 | [Integrations](https://docs.bitdrift.io/sdk/integrations) |
| 15 | Analytics / beacon forwarding | Product-usage events in Timeline | PRE-2, SC-8, SC-7 | [Integrations](https://docs.bitdrift.io/sdk/integrations) |
| 16 | Feature flag exposures | Slice metrics by flag variant | PRE-5, SC-7, SC-15 | [Fields](https://docs.bitdrift.io/sdk/features/fields) |
| 17 | Session replay — confirm or disable | Wireframe replay in Timeline (**default on**) | SC-9 | [Session Replay](https://docs.bitdrift.io/product/timeline) |
| 18 | Cross-link existing crash reporter | Session URL cross-tagged on incumbent tool's crashes | SC-3 | [Fatal Issues](https://docs.bitdrift.io/sdk/features/fatal-issues) |
| 19 | Post-instrumentation data discovery | Validated signal catalog: sessions, events, spans, network, fields, Issues | Enables 20 | bd-cli skill |
| 20 | Observed-data workflow + dashboard portfolio | ≥3 crash/Issue workflows, ≥7 operational workflows, 5 curated dashboards | SC-3, SC-7, SC-11, SC-13, SC-14, SC-15, SC-16 | bd-cli, bd-cuj skills |
| 21 | Evaluation readout | Criterion-by-criterion, evidence-backed readout | All in-scope | — |

---

## POC success-criteria coverage

The step(s) that cover each `SC-n` / `PRE-n` ID. [poc-criteria.md](poc-criteria.md) defines every ID. Use this to confirm the instrumentation plan covers whatever POC scope you're working against before kickoff; if you have a signed POC scope doc, map its rows to the IDs below.

### Success Criteria & Use Cases

| POC ID | Category | Covered by step(s) | Notes |
|--------|----------|--------------------|-------|
| SC-1 | Event Tracking (p50/p90/p99 of key flows) | **10** (primary), 9 | Spans + synthetic metrics give unsampled percentiles. The Step 10 default spans **every** screen and journey phase, not the 2–3 flows the criterion asks for; Step 9 covers launch, broken into per-phase timings |
| SC-2 | Network Monitoring | **6** | Unsampled per-endpoint latency/error/throughput |
| SC-3 | Crash Detection | **2** (automatic capture) + **12** (readable stacks) + **18** (cross-linked with existing tool) + **20** (root-cause classification via Issue/Crash Workflows) | Full session context is automatic; symbols make stacks human-readable; 18/20 add cross-tool linking and classification depth |
| SC-4 | Memory Monitoring | **2** | Automatic — no call sites; crash reports also carry the memory-pressure level at crash time (SDK **0.23.2+**), no extra config |
| SC-5 | Debugging (ad-hoc capture) | **5**, **11** | Record Next Online + device/session lookup |
| SC-6 | Session Management | **2**, **3**, **13** | Log-everything-on-device, upload on demand |
| SC-7 | Insights & Visualization | **20** (primary — 5 curated dashboards) + 4, 7, 8, 9, 10, 15, 16 | Steps 4–16 emit the signals; Step 19 validates them; Step 20 builds a substantial supported portfolio. Per-step latency percentiles (Step 10) sit alongside funnel conversion on the Business/UX dashboard |
| SC-8 | Log Forwarding & Integration | **7**, **14**, **15** | New logs, framework bridge, analytics bridge |
| SC-9 | Session Replay | **2** (on by default), **17** (verify / measure / disable) | Wireframe replay ships enabled in the default `Configuration` — Step 17 is confirmation and overhead measurement, not enablement |
| SC-10 | Visual Performance (jank/slowness) | **2** | Automatic JankStats / responsiveness |
| SC-11 | Customer Support | **5**, **11**, **8** (`user_id`), **20** (dedicated Entities/Support dashboard, when supported by observed data) | Entities + device support tooling, curated into its own dashboard |
| SC-12 | Web views | **6** | Experimental / early-access on both platforms — Android via the Capture Gradle plugin, iOS as of SDK 0.23.11. Android needs the plugin flag **and** a non-null `WebViewConfiguration` **and** its individual capture flags (all default false); miss any one and it fails silently. Confirm the current API via bd-docs before enabling, and treat as a POC risk rather than a settled capability |
| SC-13 | Critical User Journeys | **4**, **10**, **20** (bd-cuj) | Screen views and paired spans feed the bd-cuj funnel, Sankey and per-step latency percentiles |
| SC-14 | Alerting & SLOs | **20** | Completion and key-step-duration alerts from the required portfolio |
| SC-15 | Release & Experiment Regression | **16** + **20** | Flag exposures (Step 16) and app-version breakdowns (Step 20) attribute a regression |
| SC-16 | Runtime Workflows | **20** | Every workflow is deployed with no app change or release |
| SC-17 | Data Access & Export | **19**–**21** (bd-cli) | Discovery, the portfolio and the readout all pull data through the bd CLI |
| SC-18 | Agent-Driven Operations | **19**–**21** (agents with bd-cli and skills) | An agent discovers the data, builds the workflows and writes the readout |
| SC-19 | End-to-End Tracing | **6**, **20** | Trace-propagation headers come with network capture (Step 6); a workflow starts tracing for a chosen cohort (Step 20) |
| SC-20 | Remote Device Diagnostics | Not covered | Built-in device commands need no app code but are off by default; enable them in the account. Profiling commands need recent OS versions |

### Required Pre-POC Engineering

| POC ID | Category | Covered by step(s) |
|--------|----------|--------------------|
| PRE-0 | SDK | **1** |
| PRE-1 | Screen Names | **4** (+ **10** for the paired load spans) |
| PRE-2 | User analytics (beacon events) | **15** |
| PRE-3 | Logging | **14** |
| PRE-4 | Networking (okhttp/URLSession + custom) | **6** (standard clients) + **10** (custom networking via spans) |
| PRE-5 | Feature flags | **16** |
| PRE-6 | Entities | **5** |
| PRE-7 | Custom Spans | **10** |
| PRE-8 | Custom & Global Fields | **8** |
| PRE-9 | Symbol & Mapping Upload | **12** |

### Requirements and constraints

REQ-1 (SDK Overhead) is measured in Step 17 (replay overhead) and by comparing the pilot cohort with a control. REQ-5 (Build & Toolchain Compatibility) is closed by the build passing. The other REQ rows are not covered by instrumentation.

> **Every POC criterion above except SC-20 maps to at least one step**, including SC-12 (Web views) as of Step 6 — though WebView instrumentation is **experimental on both platforms**, so scope it as a POC risk rather than a settled capability, and confirm the current API via bd-docs before committing to it in a scope document.

Per-step journey latency, previously a bonus under SC-1, is now its own criterion: SC-13 (Critical User Journeys).

---

## Turning signals into metrics and alerts (Workflows)

Some features need **Workflows** — server-side rules configured in the dashboard — to turn raw events into charts, alerts, and metrics. The SDK instrumentation above is the input; Workflows are the configuration. For a one-off metric or alert, drive it directly via **bd-cli**:

> **Prompt:** *"Create a bitdrift workflow that alerts when the `payment_failed` event rate exceeds a threshold."* — or — *"…a custom metric for the p95 of the `checkout` span duration."*

For the full crash-classification, CUJ, and dashboard treatment, first run **[Step 19](#19-discover-and-validate-post-instrumentation-data)** to establish the data contract, then run **[Step 20](#20-build-workflows-and-dashboards-from-observed-data)** with **bd-cli**'s IssueMatch recipes and the **bd-cuj** skill.

**Automatic, no Workflow needed:** Instant Insights dashboards (crashes, network, memory, app launches); Session Timeline breadcrumbs; User Journey Sankey; TTI histogram; Spans waterfall; Entities view.

**Docs:** [Workflows](https://docs.bitdrift.io/product/workflows/overview), [Custom Metrics & Alerts](https://docs.bitdrift.io/product/workflows/actions)

---

## Tips for prompting the skill on a real app

- **Let the skill discover the app first.** A good opening prompt: *"Inspect this app and tell me where the bitdrift logger should start, which HTTP clients need instrumenting, and how navigation works — then propose an instrumentation plan."* The skill will find the launch entry point, every HTTP client, the navigation style, any existing logging framework, the SDK key location, and whether the SDK is already installed.
- **Run steps in dependency order.** Step 2 requires Step 1; Step 3 is part of the Step 2 call. After Steps 1–2 the rest are independent — ask only for what you need. Note Step 13 (new session) clears global fields, so the skill re-applies them; and Step 12 (symbols) only matters for release builds.
- **Ask for the parity table before any workflow is written.** *"Show me every screen name this app emits against every span name, and flag anything unpaired."* An orphan in either direction is the cheapest bug you will ever fix at this stage, and the most expensive one to notice later — an unpaired name produces a chart that deploys LIVE and stays empty.
- **Ask the skill to verify.** End with *"compile the app and confirm the bitdrift instrumentation builds and data flows to the dashboard."* SDK calls are no-ops if the logger hasn't started, so a clean compile + launch is the first gate; then confirm sessions in Timeline, the Sankey from screen views, network events, TTI, and spans.
- **If builds are deferred, say so explicitly.** Use *"Do not build; perform static checks and report the build as DEFERRED."* The agent should still check deleted/changed signatures, imports, route-template parameters, and runtime configuration.
- **Check effective local configuration.** Inspect ignored `.xcconfig`, `local.properties`, environment variables, backend URLs, SDK-key sources, and recursive includes. A stale local host can make a healthy app appear to have no data.
- **Keep it on stable APIs.** The skill avoids experimental, opt-in-required APIs by default. If a feature you want is only available experimentally, it will ask before opting in.
- **When in doubt, point it at the docs.** Ask the skill to confirm signatures via **bd-docs** for your installed SDK version rather than guessing.

---

## Platform notes

The prompts above are identical across platforms — the skill applies the right APIs. A few specifics it handles for you:

**Android (Kotlin):** `automaticOkHttpInstrumentation` defaults to false and must be turned on in the plugin DSL; its `PROXY` mode preserves an existing `EventListener.Factory`. WebView instrumentation needs the plugin flag, a non-null `WebViewConfiguration`, and its per-capture flags (all default false). With a version catalog, add both the `io.bitdrift:capture` library and `io.bitdrift.capture-plugin` plugin at the same version, then apply the plugin at the root (`apply false`) and app module. Keep SDK keys in ignored `local.properties` and expose them through a configuration field rather than hard-coding them. The SDK's `Logger.trackSpan` covers a synchronous one-off but not a journey — it forwards no parent span ID, its block isn't `suspend`, and it maps `CancellationException` to FAILURE. Since `LaunchedEffect(key)` cancels on ordinary scrolling, that last one floods duration histograms with partial measurements; the helper in [Step 10c](#10c-add-a-helper-dont-call-trackspan-raw) maps cancellation to CANCELED. Custom span start times are epoch millis, not `SystemClock.uptimeMillis()` (Step 9).

**iOS (Swift):** install via SPM (`bitdriftlabs/capture-ios`) or CocoaPods (`pod 'BitdriftCapture'`, `import Capture`); start in the SwiftUI `@main App` `init()` or UIKit `didFinishLaunchingWithOptions`; integrations (network, log forwarding) are **chained on the start call**, not wired per-client; entity ID is `setEntityID` (capital **ID**); symbols are **dSYMs**, not ProGuard; the SDK is added only to targets that start the logger (avoids duplicate-symbol warnings). Path templates apply on iOS too. For spans, the parent parameter is `parentSpanID` (capital **ID**), and there is no Kotlin-style `trackSpan` counterpart — the helper in [Step 10c](#10c-add-a-helper-dont-call-trackspan-raw) wraps `startSpan`/`end` in sync and `async` forms. Read process start from the kernel rather than a stored `Date()` static (Step 9).

**React Native (TypeScript):** install `@bitdrift/react-native` then `pod install` (iOS); Android autolinks — so crash symbolication needs **both** JS source maps (Hermes) and native symbols. Start with `init(...)` in `App.tsx`/`index.js`; screen views hook into React Navigation `onStateChange` or Expo Router `usePathname()`. Network capture **isn't guaranteed automatic** — the skill wraps `fetch`/adds an interceptor where needed. JS error reporting currently requires the **New Architecture + Hermes** engine. Functions are top-level named exports (`init`, `info`, `addField`, …). **There is no span API** — Step 10 is emulated with paired start/end logs correlated by a `_span_id` field, the end log carrying `_duration_ms`, `_result` and optionally `parent_span_id`, which is the same data shape the dashboard queries, so workflows are written identically to the native platforms. Confirm the current surface via bd-docs before assuming this is still required.

For authoritative, per-step platform detail, the bd-instrumentation skill ships `references/ios.md` and `references/react-native.md`, and confirms live signatures via **bd-docs**.
