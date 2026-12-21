# bitdrift POC criteria

The shared list of proof-of-concept (POC) criteria for evaluating bitdrift. Every ID here is stable: the [Instrumentation Guide](INSTRUMENTATION_GUIDE.md) maps its steps to these IDs, the Step 21 evaluation readout reports against them, and bitdrift Solutions Architects use the same IDs in scope documents for supported evaluations. A row in any of those documents means the same thing everywhere.

## How to use the IDs

- **IDs are fixed.** A POC uses the IDs of the categories it scopes, so gaps in the numbering are expected and show what was left out. Never renumber.
- **Two criteria in one category** take a letter suffix: `SC-3a`, `SC-3b`.
- **New categories are appended** with the next free number. Retired numbers are never reused.
- **Four row types:**

| Prefix | Meaning | Proved during the POC? |
|---|---|---|
| `SC-` | Success criterion: a capability tested against a pass/fail plan | Yes |
| `PRE-` | Required pre-POC engineering: app work that must land before testing | Yes (it ships or it doesn't) |
| `REQ-` | Requirement or constraint: non-functional, security, hosting or commercial | Some are measured, some attested |
| `EX-` | Optional capability shown for interest: experimental or limited to some platforms | No, never part of go/no-go |

## Success criteria (`SC-`)

| ID | Category | What a criterion in this category proves |
|---|---|---|
| SC-1 | Event Tracking | Unsampled p50/p90/p99 for app launch, screen load and key events or spans, including parity with an existing metric. |
| SC-2 | Network Monitoring | Unsampled per-endpoint latency, error rate and throughput, grouped by path template, with drill-down to sessions. |
| SC-3 | Crash Detection | Crashes, ANRs and app hangs arrive with full session context, readable stacks and classification, and counts can be compared with an existing tool. |
| SC-4 | Memory Monitoring | Memory pressure, out-of-memory crashes and low-memory kills, with the memory trend before exit, split by screen and device tier where the data supports it. |
| SC-5 | Debugging | A reported issue is root-caused from one session timeline, including on-demand capture from a named device. |
| SC-6 | Session Management | Everything is logged on device and uploaded only when needed; data survives crashes, restarts and offline periods. |
| SC-7 | Insights & Visualization | Instant Insights plus purpose-built dashboards that team members can build without a query language. |
| SC-8 | Log Forwarding & Integration | Existing log frameworks, analytics events and other tools feed the same session timeline. |
| SC-9 | Session Replay | Replay of the full view hierarchy, including layers hidden from the user, correlated with logs, network and device state, with its overhead measured. |
| SC-10 | Visual Performance | Slow and frozen frames, jank and responsiveness, per screen. |
| SC-11 | Customer Support | A specific user or device is found by Entity ID and an escalation is answered from its history. |
| SC-12 | Web Views | WebView activity and console output appear in the native session timeline. Experimental: check the platform status first. |
| SC-13 | Critical User Journeys | Funnel conversion, path discovery and per-step latency percentiles for complete journeys, including abandonment. |
| SC-14 | Alerting & SLOs | Threshold and SLO alerts on user outcomes, routed to the team's channels and linked to example sessions. |
| SC-15 | Release & Experiment Regression | A regression is detected by app version or experiment variant within an agreed alert and attribution window. |
| SC-16 | Runtime Workflows | Metrics, capture rules and alerts change on the live fleet with no code change or app release. |
| SC-17 | Data Access & Export | Data leaves bitdrift through the API, the bd CLI or metric export into the team's own systems. |
| SC-18 | Agent-Driven Operations | AI agents use the bitdrift skills, bd CLI or MCP server to investigate issues and build workflows against live data. |
| SC-19 | End-to-End Tracing | Mobile sessions linked to backend traces: trace context added to outbound requests for a chosen cohort, with a link from the session to the backend trace. |
| SC-20 | Remote Device Diagnostics | Diagnostics run on a live device on demand or from a workflow, such as heap dumps, traces and app state, with no release or user action. |

## Required pre-POC engineering (`PRE-`)

| ID | Category | What must be in place |
|---|---|---|
| PRE-0 | SDK | Capture SDK added at a pinned version and the logger started. |
| PRE-1 | Screen Names | Every screen reports a screen view with an agreed name. |
| PRE-2 | User Analytics | Existing analytics or beacon events are forwarded. |
| PRE-3 | Logging | The existing log framework is bridged and domain events use stable names. |
| PRE-4 | Networking | Standard HTTP clients are instrumented; custom networking is wrapped in spans. |
| PRE-5 | Feature Flags | Feature-flag and experiment exposures are recorded. |
| PRE-6 | Entities | Entity ID is set when the user signs in and cleared on sign-out. |
| PRE-7 | Custom Spans | Spans time journey steps and other custom work. |
| PRE-8 | Custom & Global Fields | Cohort dimensions such as device tier, app variant or the team's own session ID are set as fields. |
| PRE-9 | Symbol & Mapping Upload | dSYM, ProGuard/R8 and NDK symbol upload runs in CI for every release build. |

## Requirements and constraints (`REQ-`)

| ID | Type | Covers | How it is closed |
|---|---|---|---|
| REQ-1 | SDK Overhead | Cold-start change, app size change, memory, CPU and network use | Measured: pilot cohort vs control |
| REQ-2 | Data Protection & Privacy | PII handling, field scrubbing, replay content | Configuration check and security review |
| REQ-3 | Hosting & Data Residency | Region and deployment model | Agreed before the POC starts |
| REQ-4 | Runtime Controls | Disabling or limiting the SDK remotely | Demonstrated, or agreed contractually |
| REQ-5 | Build & Toolchain Compatibility | Language, build tool and CI versions | The app builds with no workarounds |
| REQ-6 | Security & Compliance Review | Vendor review, data processing terms, certifications | Review completed |
| REQ-7 | Commercial | Pricing basis and procurement steps | Agreed outside the technical evaluation |
| REQ-8 | Access Control & Governance | Who can view or change workflows, dashboards and alerts; teams; change history | Configuration check |
| REQ-9 | Scale & Peak Load | Behaviour at the customer's peak traffic, such as sale or live events | Agreed evidence, or measured during a peak inside the POC window |

## Optional capabilities (`EX-`)

No current entries. Retired: EX-1 (now SC-19 End-to-End Tracing), EX-2 (now SC-12 Web Views), EX-3 (now SC-20 Remote Device Diagnostics).

## Status values

Use one of these for every row, in scope documents and in the readout:

`Pending` · `In Progress` · `Deployed (awaiting data)` · `Partial` · `Validated` · `Blocked` · `Out of scope` · `n/a`

## Writing a good criterion

- **Name the current tool and the specific pain.** "Crash reports in the current tool carry no memory context", not "limited crash visibility".
- **Make the test plan pass/fail** and completable within the POC window: a count, a time window or a threshold.
- **Parity criteria name their baseline and a tolerance.** "ANR count within 10% of Play Console for the pilot cohort", not "matches Play Console".
- **Expect unsampled numbers to differ from sampled ones.** bitdrift records every event on every device. A tool that samples, or only counts opted-in users, will report different values; agree in advance that a difference explained by sampling or by metric definition is not a failure.
- **Time-window criteria state the window**, for example "alert within 24 h, root cause attributed within 48 h".
- **Mark dependencies.** A criterion that needs a `PRE-` item, a baseline or a live experiment says so, and stays `Blocked` until it is in place.
- **Keep non-technical asks out of `SC-`.** SDK overhead limits, hosting, controls, build compatibility and commercial terms are `REQ-` rows.
