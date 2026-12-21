# Agent Instrumentation Runbook

**Version 1.5**: POC criteria IDs are defined in [poc-criteria.md](poc-criteria.md); §2 adds SC-13..SC-16 and PRE-7..PRE-9, and the Step 21 readout uses its status values.

**Version 1.4 — machine-consumable** — covers the 21-step guide, including a mandatory read-only post-instrumentation discovery phase before account-side workflows and dashboards.

This is the **autonomous execution contract** for instrumenting any mobile app with the
bitdrift Capture SDK. It wraps [INSTRUMENTATION_GUIDE.md](INSTRUMENTATION_GUIDE.md) (the
human reference) with everything an agent needs to run **unattended**: a preflight that
halts on missing preconditions, a default value for every human decision point, a strict
execution order, and verification gates phrased as checkable assertions.

> **POC alignment.** Steps map to the `SC-n` (Success Criteria) / `PRE-n` (Required Pre-POC
> Engineering) IDs defined in [poc-criteria.md](poc-criteria.md). The execution table in §2
> lists the criteria each step satisfies; the human guide's
> [POC coverage matrix](INSTRUMENTATION_GUIDE.md#poc-success-criteria-coverage) is the
> authoritative cross-walk. If the run is scoped to a customer's own signed POC
> scope document, map that document's criteria to these IDs before starting, and instrument
> exactly the steps whose criteria are in scope.

> **You are the agent.** Read this file top to bottom, then execute. Do not ask the user
> for input unless a step's decision rule explicitly says `ASK`. Stop immediately on any
> `HALT` condition and report which gate failed.

> **Execution scopes.** Use `local-only` for app changes and static/runtime SDK
> validation (Steps 1–18); use `full-poc` for account discovery, workflows, CUJ, dashboards,
> and the evaluation readout (Steps 19–21). If the user does not specify a scope,
> ask once before accessing account resources. Never infer authorization for
> account-wide or destructive changes.

> **Build policy.** Builds and tests are recommended evidence, not mandatory gates.
> If the user asks not to build, do not build: mark the build portion of each gate
> `DEFERRED` and complete the static and runtime checks that are possible. A build
> must never be reported as PASS unless it actually ran successfully.

---

## 0. Preflight — run first, HALT on any failure

Check every precondition before touching the codebase. If any check fails, stop and report
the exact failing check; do not proceed or attempt repairs unless noted.

| # | Check | How to verify | On failure |
|---|-------|---------------|------------|
| P1 | `bd` CLI installed | `bd --version` exits 0 | HALT: instruct user to `brew tap bitdriftlabs/bd && brew install bd` |
| P2 | `bd` authenticated *(full-poc only)* | For `full-poc`, `bd auth` succeeds interactively, or a harmless authenticated read succeeds when `BD_API_KEY` is already set for automation. For `local-only`, mark `N/A` and continue. | HALT only for `full-poc`: instruct user to run `bd auth`, or set `BD_API_KEY` for CI |
| P3 | Skills installed | `bd-instrumentation` and `bd-docs` resolvable; for `full-poc`, also require `bd-post-instrumentation`, `bd-observability-portfolio`, `bd-cli`, and `bd-cuj` | HALT: `npx skills add bitdriftlabs/bd-skills` |
| P4 | Skills/CLI current | (best-effort) `brew upgrade` + `npx skills update --all` | WARN only; continue |
| P5 | Target platform detected | bd-instrumentation reports android / ios / react-native | HALT if undetectable |
| P6 | SDK key available | required for runtime upload/full POC; local-only static work may use a documented placeholder or skip runtime upload | For full POC, `ASK` user once for the SDK key; HALT if not supplied |
| P7 | Clean working tree | `git status --porcelain` is empty (or user accepts dirty) | WARN; continue (so changes are reviewable in a clean diff) |
| P8 | Baseline state recorded | inspect source/config and run the platform build if permitted | WARN if the build is skipped; HALT only when the baseline cannot be understood |
| P9 | Residue from a previous run | `grep -rn "bitdrift SDK:\|POC:\|trackSpan\|CaptureBridge"` and skim the README for a "what's instrumented" section | WARN; continue, **and say so in the run report**. Leftover docs or comments from an earlier instrumentation pass are a *specification*, not a discovery — a run that copies them has not tested this runbook's defaults. Note precisely which decisions were pre-supplied |
| P10 | Effective local configuration | inspect `.xcconfig`, `local.properties`, environment, and ignored config for backend URLs, SDK keys, recursive includes, and stale host addresses | WARN and record the effective values; never expose secrets in the report |

Record platform from P5 — it selects the verification commands in §3 and the platform notes
in the human guide.

---

## 1. Decision defaults — resolve without the user

Every human judgment call in the source guide has a default below. Apply the default
silently unless the user has already stated a preference this session. Only the rows marked
`ASK` require a prompt.

| Decision | Source step | Default (use unless told otherwise) |
|----------|-------------|-------------------------------------|
| Init diagnostics | 2 | **On.** Pass the `startResult` callback (SDK 0.23.0+) and log its outcome; check `getSdkStatus()` after start. Cheap, and it turns a silent bad-key/blocked-egress failure into an explicit one at the call site rather than an empty dashboard at V4. |
| Session strategy | 3 | **fixed** (fresh session per launch — best for PoC/verification) |
| Which events to log | 7 | Discover candidate business events by scanning the code (checkout, payment, auth, errors). Instrument the **top 3–5 highest-signal** events; list them in the run report. Do **not** ASK. |
| Cold-start span waterfall | 9 | **On.** Root `app_cold_start` back-dated to real process start, with `sdk_init` / `scene_render` / `state_restore` children. In addition to the TTI report, not instead of it. |
| Which operations to span | 10 | Span **every** journey element: one `<screen>_screen_load` per screen instrumented in Step 4, plus one `journey.<phase>` per phase of the flow chosen for Step 19, nested via explicit parent span IDs. Add app-specific hot paths (custom networking, heavy compute). Per-row or per-transition spans only with Step 10's volume note in mind — a span is **two** logs against a 100,000-log Record Session cap and a byte-bounded ring buffer, and backpressure drops logs silently. Do **not** ASK, and do **not** narrow this to one flow. |
| Support affordance | 11 | **Skip by default** — it adds UI. Include only if user asked for support tooling. `ASK` only if the run scope explicitly mentions support. |
| Symbol/mapping upload | 12 | Configure for release builds **only**; no-op for debug-only runs. |
| Log-framework forwarding | 14 | Enable **if** an existing logger (Timber/CocoaLumberjack/console) is detected; otherwise skip. |
| Analytics/beacon forwarding | 15 | Enable **if** an existing analytics/event client (Amplitude, custom dispatcher) is detected; otherwise skip. |
| Feature flag exposures | 16 | Enable **if** a feature-flag system is detected; instrument at the divergence point. Otherwise skip. Confirm API via bd-docs. |
| Session replay | 17 | **Leave it enabled.** The default `Configuration` turns it on on both platforms, and that is the wanted state — so "skipping" Step 17 is correct behaviour, not an oversight. Record in the run report that it is on. Disable it (null/nil session-replay configuration) **only when the user explicitly prompts for that**. Do **not** `ASK`, and do not infer a reason to turn it off from privacy or performance considerations you noticed yourself. |
| Crash reporter cross-linking | 18 | Enable **if** an existing crash reporter (Crashlytics/Sentry/Bugsnag/etc.) is detected in the codebase; otherwise skip. |
| Discovery window | 19 | Use the most recent representative window after exercising the target app; capture actual values and sample session IDs. Discovery is read-only and must never create workflows or dashboards. |
| Crash workflow portfolio | 20 | **Required:** deploy ≥3 crash/Issue workflows — baseline crash/affected-user view, breakdown by a schema-confirmed report dimension, and an observed-schema IssueMatch classifier. With no representative crash, use only the CLI schema-confirmed generic crash/report condition and safe report metadata; record that matching traffic has not appeared. |
| CUJ flow to automate | 20 | `ASK` once — bd-cuj needs the business-critical flow (e.g. checkout, onboarding, login). Its step names must be observed in Step 19, not merely inferred from source. |
| POC dashboards to build | 20 | **Required:** build 5 curated dashboards: Stability, Crash Triage, Business/UX, Performance & Network, Support & Sessions. Replace unsupported optional panels with another observed signal; never create an empty substitute. |
| Evaluation readout | 21 | Run whenever a POC scope was provided (map to its criteria). If no scope was given, run it anyway as a generic step-coverage summary rather than skipping. |
| Execution scope | all | Use `local-only` for Steps 1–18; use `full-poc` for Steps 1–21. If unspecified, ask once before Step 19/account access rather than assuming authorization. |
| Scope (which steps) | all | If a **POC scope** is provided → instrument exactly the steps whose POC criteria are in scope (see §2 column). If scope is `local-only` → run Steps 1–18 and stop before account-side work. If scope is `full-poc` → run Steps 1–21. Steps 11, 12, 13, 18 remain opt-in unless their criterion is in scope. **Step 17 is different** — it verifies the enabled default and must be reported when SC-9 is in scope. |

---

## 2. Execution order — sequential, gate after each

Dispatch by step: **Steps 1–18** run through the **bd-instrumentation** skill using the prompt
from the source guide (linked); **Step 19** runs through **bd-post-instrumentation** (with
**bd-cli**) for read-only account discovery; **Step 20** runs through
**bd-observability-portfolio** (with **bd-cli** and **bd-cuj**) for authorized server-side
configuration; **Step 21** is document generation and uses no skill. After every
step, run its gate. **HALT on a failed mandatory static/runtime gate.** A skipped
build is recorded as `DEFERRED`, not treated as a failure or a pass.

| Order | Step | POC criteria | Prompt source | Gate (must pass before next step) |
|-------|------|--------------|---------------|-----------------------------------|
| 1 | Add dependency + plugin | PRE-0 | [Step 1](INSTRUMENTATION_GUIDE.md#1-add-the-dependency) | Dependency resolves; project builds |
| 2 | Start logger | SC-3, SC-4, SC-6, SC-9, SC-10 | [Step 2](INSTRUMENTATION_GUIDE.md#2-start-the-logger) | Builds; logger-start call present in launch path; `startResult` wired and `getSdkStatus()` reports `Running` |
| 3 | Session strategy (= default *fixed*) | SC-6 | [Step 3](INSTRUMENTATION_GUIDE.md#3-confirm-session-strategy) | Strategy set on the start call |
| 4 | Screen views (+ screen-name inventory) | PRE-1, SC-7 | [Step 4](INSTRUMENTATION_GUIDE.md#4-instrument-screen-views-and-pair-them-with-load-spans) | Builds; navigation listener wired; **the full list of emitted screen names is captured and recorded in the run report** — it is the input to Step 10 and to Step 19's funnel matchers |
| 5 | Entity ID | PRE-6, SC-11, SC-5 | [Step 5](INSTRUMENTATION_GUIDE.md#5-identify-users-with-entity-id) | Builds; `setEntityId`/`setEntityID` at the identity boundary (not the removed `registerOpaqueEntityId`), and `clearEntityId`/`clearEntityID` on logout if a logout path exists |
| 6 | Network capture + path templates | SC-2, PRE-4 | [Step 6](INSTRUMENTATION_GUIDE.md#6-capture-network-traffic) | Builds; **every** dynamic route has a path template (cardinality gate — see ⚠️ below); exactly one OkHttp instrumentation path on Android (plugin **or** manual, never both); trace-propagation default surfaced to the user (see ⚠️ below) |
| 7 | Structured custom logs | SC-8, SC-7 | [Step 7](INSTRUMENTATION_GUIDE.md#7-emit-structured-custom-logs) | Builds; messages are stable names, variable data in fields |
| 8 | Global fields | SC-7, SC-11, PRE-8 | [Step 8](INSTRUMENTATION_GUIDE.md#8-attach-global-fields) | Builds |
| 9 | App launch TTI + cold-start waterfall | SC-1, SC-7 | [Step 9](INSTRUMENTATION_GUIDE.md#9-report-app-launch-tti--cold-start-span-waterfall) | Builds; TTI reported; root + 3 phase spans emit `_duration_ms`; root back-dated with a custom start **and** end time (both, or the SDK falls back to system time) in the SDK's clock domain (epoch, not monotonic uptime) |
| 10 | Spans for every journey element | SC-1, PRE-4, SC-13, PRE-7 | [Step 10](INSTRUMENTATION_GUIDE.md#10-span-every-element-of-the-user-journey) | Builds; start+end emit `_duration_ms`; **parity holds** — every Step 4 screen has a span and no span names a screen the app never emits; every hygiene item in the ⚠️ block below passes |
| 11 | Device id / support *(opt-in)* | SC-5, SC-11 | [Step 11](INSTRUMENTATION_GUIDE.md#11-implement-device-identification-for-support) | Builds |
| 12 | Symbol upload *(release only)* | SC-3, PRE-9 | [Step 12](INSTRUMENTATION_GUIDE.md#12-upload-symbol-files-for-readable-crash-stacks) | Upload step wired; uses SDK key |
| 13 | New session on logout/reset *(opt-in)* | SC-6 | [Step 13](INSTRUMENTATION_GUIDE.md#13-new-session-on-user-logout-or-journey-reset) | Builds; global fields re-applied after; on a logout boundary the entity ID is cleared and user-scoped fields removed |
| 14 | Forward existing logger *(if detected)* | PRE-3, SC-8 | [Step 14](INSTRUMENTATION_GUIDE.md#14-forward-your-existing-log-framework) | Builds |
| 15 | Forward analytics/beacon events *(if detected)* | PRE-2, SC-8, SC-7 | [Step 15](INSTRUMENTATION_GUIDE.md#15-forward-analytics--beacon-events) | Builds; events bridged at single submission point |
| 16 | Feature flag exposures *(if detected)* | PRE-5, SC-7, SC-15 | [Step 16](INSTRUMENTATION_GUIDE.md#16-record-feature-flag-exposures) | Builds; recorded at divergence point |
| 17 | Session replay *(on by default — verify only)* | SC-9 | [Step 17](INSTRUMENTATION_GUIDE.md#17-session-replay-wireframe--on-by-default) | Builds; the configuration in force is **stated** — enabled (the default and expected state), or disabled because the user asked. Never leave this unreported |
| 18 | Cross-link existing crash reporter *(if detected)* | SC-3 | [Step 18](INSTRUMENTATION_GUIDE.md#18-cross-link-with-your-existing-crash-reporter) | Builds; session URL attached as a custom key/tag |
| 19 | Post-instrumentation discovery | Enables 20 | [Step 19](INSTRUMENTATION_GUIDE.md#19-discover-and-validate-post-instrumentation-data) | **Read-only.** Signal catalog contains exact observed screen/event/span/network/field values, Issue/crash field availability, and representative session IDs after the target journey is exercised. HALT before Step 20 if the journey or required signals are unobserved. |
| 20 | Observed-data workflow + dashboard portfolio | SC-3, SC-7, SC-11, SC-13, SC-14, SC-15, SC-16 | [Step 20](INSTRUMENTATION_GUIDE.md#20-build-workflows-and-dashboards-from-observed-data) | Driven by **bd-cli** + **bd-cuj**, not bd-instrumentation. Deploy ≥10 focused workflows, including ≥3 crash/Issue workflows, and 5 populated dashboards. Every matcher comes from the catalog **except schema-confirmed generic crash/report conditions used when no matching crash was observed**; workflows are LIVE; the exercised CUJ has populated Sankey/funnel/span charts. |
| 21 | Evaluation readout | All in-scope | [Step 21](INSTRUMENTATION_GUIDE.md#21-generate-the-evaluation-readout) | Every in-scope SC/PRE criterion, plus REQ-1, REQ-4 and REQ-5, has a named artifact + a `bd-cli` command or portal link proving it, and a status value from [poc-criteria.md](poc-criteria.md#status-values) |

Build text in the step table means “recommended verification.” For every step, the
agent must still run the static gate, record changed files, and check the affected
code path. If a build is allowed, run it at the natural milestone rather than
forcing a full rebuild after every prompt.

> ⚠️ **Step 6 cardinality gate (hard requirement, not advisory).** Any path with a dynamic
> segment (id/uuid) **must** get a stable path template before this step passes. Unbounded
> cardinality is **silently dropped** server-side. If you cannot template a dynamic route,
> record it in the run report as a known gap — do not mark step 6 passed.

> ⚠️ **Step 10 span-hygiene gate (hard requirement, not advisory).** Every one of these produces a
> chart that is wrong or empty *without producing an error*, so none of them is caught by a build:
>
> 1. The span **wraps** the try/catch, not the reverse — a swallowing catch inside the span records
>    SUCCESS on a failed operation, usually a fast one, so the p50 improves when the app breaks.
> 2. Cancellation maps to **CANCELED, not FAILURE**. On Android this is the common case:
>    `LaunchedEffect(key)` cancels on ordinary scrolling.
> 3. No broad `catch (Exception)` inside a span body — in Kotlin it swallows `CancellationException`
>    before the wrapper sees it, undoing item 2.
> 4. No bare `return` inside a span closure — it exits the closure, not the caller.
> 5. Custom start times are in the SDK's clock domain (**epoch**, not monotonic uptime), and are
>    supplied as a **pair** — a custom start with no custom end is silently tracked on system time.
> 6. Children pass an **explicit parent span ID** — never an ambient/global span-context stack,
>    which misattributes under concurrent loads.
> 7. Every span name is reachable in the app's **default configuration** — not only behind a
>    non-default mode or an off-by-default flag. If gated, wire a headless toggle and report it.
> 8. Duration charts set `y_axis.unit = MILLISECONDS` and a `TimeSeriesMetadata.title` per series at
>    creation (without a title the legend shows an opaque action-ID hash), and filter
>    `_result != canceled` where cancellation is routine.
>
> Full detail and the code that hits each one:
> [examples/journey-span-instrumentation.md](examples/journey-span-instrumentation.md).

> ⚠️ **Step 6 outbound-header notice (report it, don't silently ship it).** With network capture on,
> the SDK injects a distributed-tracing header into instrumented outgoing requests by default (W3C
> `traceparent`; `b3-single` / `b3-multi` / Datadog / `none` also available, selected by the
> **server-side** runtime variable `client_config.trace.propagation_mode`). This reaches the
> customer's backend, WAF, and CDN without an app release. Name it in the run report whenever Step 6
> ran. It is not a failure — it is a change to outbound traffic that nobody should discover from a
> CORS preflight error in staging.

> **API signatures:** before writing call sites, have bd-instrumentation confirm exact
> symbols for the installed SDK version via **bd-docs** (e.g. iOS `setEntityID` capital ID,
> chained integrations; RN top-level named exports). Do not guess signatures.

**Android signature traps observed in practice:** current Kotlin SDKs use
`SessionStrategy.Fixed()`; `Logger.logAppLaunchTTI` takes `kotlin.time.Duration` (convert
milliseconds with `.milliseconds`); and `CaptureResult.Failure.error` is not guaranteed to
be a `Throwable`. Treat all three as compile-time checks, not copy/paste assumptions.

### 2a. Post-instrumentation state machine — Steps 19–21

For `full-poc`, execute this sequence without collapsing its states:

`DISCOVER → VALIDATE → PROPOSE → DEPLOY → EXERCISE → VERIFY → READOUT`

1. **DISCOVER (Step 19):** make authenticated reads only. Inspect recent sessions, Timeline data, exact matcher values, observed Issues, and existing account artifacts. Save a signal catalog under the run-artifact path. Never call a create, update, deploy, or delete command in this state.
2. **VALIDATE (Step 19):** require representative session IDs and observed target-journey values. If screen/event/span values are absent, malformed, or only source-derived, HALT and diagnose the app/data flow; do not call it 0% conversion.
3. **PROPOSE (Step 20):** derive a portfolio plan from the catalog: ≥10 focused workflows (≥3 crash/Issue) and 5 dashboards. Include observed matcher values, sample evidence, workflow purpose, owner dashboard, and a replacement observed signal for every unavailable optional panel.
4. **DEPLOY (Step 20):** after account-write authorization, create the proposed portfolio. Baseline crash workflows are mandatory even without a representative crash; confirm the generic crash/report condition and metadata with `bd schema`. IssueMatch classifiers must use observed report fields. Do not use an absent signal as a matcher.
5. **EXERCISE and VERIFY (Step 20):** run the target journey again, verify workflow definitions against the catalog, require LIVE status and populated non-crash charts, and retain the resulting session IDs. A crash workflow may remain empty only when its matcher is valid and no matching crash has occurred.
6. **READOUT (Step 21):** link each criterion to the catalog evidence and the resulting artifact, including deferred or unobserved capabilities. Use the IDs and status values from [poc-criteria.md](poc-criteria.md).

---

## 3. Final verification — checkable assertions

Run all of these after the last in-scope step. The run is **green** when every applicable gate
passes and every permitted-but-skipped build is explicitly recorded as `DEFERRED`; `DEFERRED` is
non-failing but is never equivalent to a build PASS.

**V1 — Build status is recorded.** A platform build is recommended, but optional:
- Android: `./gradlew clean && ./gradlew build`
- iOS: `xcodebuild ... build` (or the project's scheme build) exits 0
- React Native: `pod install` (iOS) succeeds **and** the app bundles

If builds were skipped by instruction, report `DEFERRED` with the reason. Do not
call V1 PASS.

**V2 — Instrumentation is present.** Source contains the SDK and a logger-start call:
- Android: `grep -rq "io.bitdrift" .`
- iOS: `grep -rq "import Capture" .`
- React Native: `grep -rq "@bitdrift/react-native" .`

**V3 — No interpolated log messages** (Step 7 contract): spot-check that custom log
*messages* are stable strings and variable data is in fields, not string-formatted into the
message.

**V4 — Data flows to the platform.** SDK calls are no-ops until the logger starts, so a
clean build is necessary but not sufficient. Launch the app (or a debug session) and confirm
a session appears:
- Use **bd-cli** to query recent sessions for this app (see the `bd-cli` skill for the
  exact command). **PASS** if ≥1 session with timeline events appears within ~120s of launch.
- If empty after 120s → **FAIL V4**; report (do not silently pass). Likely causes: logger
  not started early enough, wrong SDK key, no network egress from device/emulator.
- **Diagnose in-app before guessing.** The `startResult` callback wired in Step 2 reports an
  initialization error directly, and `getSdkStatus()` distinguishes the cases the list above
  lumps together: `NotStarted` / `Disabled` is a start problem, while `Running` with a stale
  last-handshake or last-config-delivery time is an egress or key problem. Report which one.

**V5 — Decisions logged.** The run report names: chosen session strategy, the events
instrumented (Step 7), the spans added (Step 10 — see V9's parity table), the session-replay state
(on by default, or disabled with the reason), the trace-propagation mode in force, and any skipped
opt-in steps.

**V6 — POC coverage.** If a POC scope was provided, every in-scope `SC-n`/`PRE-n` criterion
maps to a step that ran (per the §2 column and the
[coverage matrix](INSTRUMENTATION_GUIDE.md#poc-success-criteria-coverage)). For each in-scope
criterion, assert it is covered; **FAIL V6** and list any in-scope criterion with no
completed step. Note: SC-3/SC-4/SC-6/SC-10 are satisfied by automatic instrumentation once
Step 2 ran — confirm they appear in the dashboard as part of V4.

**V7 — Call-site integrity.** After each removal or signature change, search for
orphaned imports, deleted helper names, stale parameters, suspend/non-suspend
overload ambiguity, and references to deleted API methods. This gate is mandatory
even when builds are deferred.

**V8 — Runtime configuration.** Record the effective backend host and SDK-key
source without printing secrets. Confirm local reachability before starting a
simulation; a screen showing fallback data is not a successful runtime check.

**V9 — Run artifacts.** Store the preflight, prompt transcript, diffs, gate results,
and runtime evidence under `guidetest/runs/<date>/<platform>/<scope>/` or another
path explicitly named in the run report. Exclude build outputs, IDE caches, and
ignored local-secret files from commits and evidence bundles.

**V10 — Post-instrumentation catalog is real.** If Step 19 ran, the saved signal catalog must
contain a time window, representative session IDs, exact observed matcher values for the selected
journey, observed span results, network path templates/fields, and the observed Issue/crash shape
or an explicit *"no matching crash observed"* statement. **FAIL V10** if an artifact proposal
uses a source-derived or assumed value not present in the catalog. Step 20 may not begin on this
failure.

**V11 — Observed-data workflow and dashboard portfolio is live, not just deployed.** If Step 20 ran, use **bd-cli**
to confirm the crash workflow(s) and the bd-cuj CUJ stack transitioned to **LIVE** status (not
stuck `IDLE` — this is exactly the drift the account audit found in an earlier run: workflows
created but never deployed, or deployed with an empty match rule instead of the intended Ripsaw
script). **FAIL V11** if fewer than 10 focused workflows (including fewer than 3 crash/Issue workflows), fewer than 5 dashboards, or any workflow this run created is not LIVE.

For chart data, the bar depends on whether matching traffic actually occurred:

- **CUJ charts** (Sankey, funnel, completion rate, network) — representative journey traffic is
  something the run can generate, so **FAIL V11** if these return no data after exercising the
  flow.
- **Span-timing charts** (screen load, journey phase, cold start) — same bar as CUJ charts, for the
  same reason: the run can generate the traffic. An empty one means the span is on a code path the
  default configuration never runs, or the matcher names a span that was never added. **FAIL V11**;
  do not write it off as low traffic.
- **Crash workflows** — a valid, correctly-scripted crash workflow legitimately has no data when
  no matching crash occurred, and this runbook never requires causing one. Do **not** fail on an
  empty crash chart. Validate on LIVE state plus a correct deployed script, and record
  *"deployed, no matching crash observed during the run"* in the report. Failing here would
  reject a working workflow on most fresh POCs, where crashes are rare by design.

Check the *deployed definition*, not only the state — `bd workflow describe <ID>` and confirm the
matchers hold values the app actually emits. A matcher on a screen name that is never logged
deploys clean and reports LIVE while charting nothing, which presents as 0% conversion rather
than as an error. Note also that funnel and Sankey charts return `funnel_data` / `sankey_data`,
**not** `line_data.time_series` — a populated funnel looks empty to a check that only inspects
metric series.

**V12 — Evaluation readout is evidence-backed.** If Step 21 ran, every in-scope criterion in
the readout has a concrete artifact (a chart, workflow, dashboard, or session ID) and a
`bd-cli` command or portal link that proves it — not just a step name. **FAIL V12** on any
criterion listed with no accompanying proof. If no POC scope was given, "in-scope criterion"
has no `SC-n`/`PRE-n` set to check against — apply the same evidence bar to each step listed in
the generic step-coverage summary (§2) instead, so an empty readout can't pass V12 by vacuously
having nothing to check.

**V13 — Span/screen parity.** Produce the table of every emitted screen name against every span
name. **FAIL V13** on an orphan in either direction: a screen with no `<screen>_screen_load` span, or
a span naming a screen the app never emits. Journey-phase spans are checked the same way against the
phases of the flow chosen for Step 19.

**V14 — Span data is real, not just present.** Via **bd-cli**, every span name added has non-zero
events after the flow has been exercised. Two specific failures this catches, both of which look
like a broken chart and are not:
- The span sits on a code path the app's **default configuration never runs** (a non-default journey
  mode, an off-by-default feature flag). Fix the coverage or wire a headless toggle; don't relabel it
  as "no traffic."
- The span reports **only FAILURE or CANCELED**. That is a hygiene bug (⚠️ items 1–3), not a
  measurement — its durations are partial and will skew every percentile it feeds.

Also check the shape of what arrives: several unrelated spans reporting an *identical* duration is
near-conclusive evidence of one shared failure mode (a fixed timeout, a dead backend), not several
real measurements. Report it rather than charting it.

---

## 4. Run report — emit at the end

Produce a short structured summary so the run is auditable:

```
platform:        <android|ios|react-native>
steps_run:       <list>
steps_skipped:   <list + reason>
session_strategy: <fixed|activity-based>
sdk_status:      <getSdkStatus() state at first launch + startResult outcome>
session_replay:  <enabled (default) | disabled + reason>
trace_propagation: <w3c (default)|b3-single|b3-multi|dd|none> — outbound header the app now sends
events_logged:   <names>
screen_spans:    <screen name -> span name parity table; "none unpaired" or the orphans>
journey_spans:   <phase spans + their parent>
cold_start_spans: <root + phases, or "not run">
span_hygiene:    <⚠️ items 1-8, each pass/fail>
cardinality_gaps: <any un-templated dynamic routes, or none>
poc_coverage:    <each in-scope SC-n/PRE-n → covering step, or "no POC scope provided">
gates:           V1 <pass/fail> V2 ... V14 ...
data_in_dashboard: <yes + session id | no + suspected cause>
signal_catalog:  <path + observed time window + representative session IDs, or "not run">
observed_contract: <screen/event/span/network/field/Issue matcher values + gaps>
artifact_proposal: <≥10 workflows + 5 dashboards, observed matcher evidence + replacement panels, or "not run">
crash_workflows: <≥3 name/id + LIVE status + observed matcher evidence, or "not run">
cuj_stack:       <flow name + validated matcher values + Sankey/funnel/SLO/alert/dashboard ids, or "not run">
poc_dashboards:  <5 dashboard names/ids + populated panels, or "not run">
evaluation_readout: <link/path to the readout doc, or "not run">
```

---

## Reference

- **[INSTRUMENTATION_GUIDE.md](INSTRUMENTATION_GUIDE.md)** — human reference; full prose for
  each step, what it unlocks, and platform notes.
- **[AGENT_CLEANUP_GUIDE.md](AGENT_CLEANUP_GUIDE.md)** — autonomous contract to revert
  everything this runbook added.
