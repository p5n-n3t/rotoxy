# Completion ledger — 2026-11-02

Current contract: [completion contract](../design/2026-11-02-completion-contract.md).
Keep this ledger current; a source commit is not a deployed milestone.

## 2026-12-28 — Trio routine inference and concurrent routing repair (live)

Actual six-way pre-change `oracle-general` test: six HTTP 200 responses, zero visible answers, 128 completion tokens spent on reasoning, only two hosts (ORA3/ORA5, three requests each). LiteLLM 1.104.0's least-busy fallback selected the earliest minimum-count eligible deployment during tied, simultaneously selected requests. Explicit reasoning_effort:none restored correct visible output in a targeted canary.

Narrow repair: 24 Qwen3.5:2b deployments under `oracle-general`, `trio-general`, `cluster-batch`, and `cluster-search` now default to reasoning_effort:none. A supported CustomLogger `async_filter_deployments` callback rotates only the order of the existing health/cooldown-filtered eligible set for those four aliases, using a bounded process-local per-alias cursor. Existing least-busy minimum-count selection, health/cooldown filtering and retry policy remain in place; no vendor library patch, model replacement, or credential change. This is not a global physical-host reservation, arbitrary prompt classification, or guarantee of one unique host per request under every load pattern or across aliases.

Acceptance: 9/9 installed-router unit tests; real isolated stage 9/9; repeated warm stage 7/7. Live post-change, six barrier-synchronized general requests returned exact visible 42, stop, zero reasoning characters, three completion tokens, six distinct deployment IDs mapped to ORA1/3/5/6/7/8; median 2.78s, range 2.48–8.47s. Other three affected aliases returned correct exact answers, existing fast Gemma route passed, Oracle API→Trio explicit alias bridge passed. All 15 aliases /35 deployments preserved. Only Trio recreated after idle preflight; other container IDs verified unchanged. Same pinned image `sha256:625981c83410a3ea68eb0697590a57ec1d764d534514d54fa5db0591077ee839`, no registry pulls. Private backup and rollback tag `trio-gateway:rollback-routing-20261228T111757Z` retained. No paid calls. These are routing/marker tests, not a new general-model quality benchmark.

## 2026-12-28 — Oracle API to Trio inference bridge (live)

The earlier statement that Oracle API had an unused LiteLLM endpoint is superseded **for the new explicit Trio path only**. Existing direct raw-model chat is unchanged. Live Oracle API now exposes authenticated, text-only `POST /v1/trio/chat/completions` and `trio_chat` on `/models/mcp`, alongside `oracle_chat`. The route admits the 15 fixed self-hosted Trio aliases, uses the configured fixed private origin and pre-existing server-side credential, returns bounded sanitized results, uses two local leases, rejects arbitrary endpoint/model/tool/stream overrides, and retains a lease until unresolved canceled work ends. No adapter auto-retry or semantic classification. Direct node locking and Trio least-busy scheduling remain separate; no global fleet-capacity guarantee or actual backend host identity for Trio results is claimed. `cluster-search` is inference, not SearXNG.

Live audit: 15 distinct Trio aliases, 35 backend registrations, all configured model names present on six Ollama inventories. All existing raw Oracle registrations also present. Authenticated search returned three URLs (0.54s); two distinct crawler workers had 0.31s measured overlap; separate MCP crawl succeeded on third worker. Ten authenticated management/monitor/playground surfaces returned 200.

Bridge acceptance: 20/20 isolated tests; 9/9 real staging canaries; 8/8 production canaries following idle preflight and targeted Oracle API recreate. Verified auth 401, invalid alias 422, MCP tool enumeration, exact Trio-fast response and stop, exact legacy direct Gemma response pinned to existing host, SearXNG three results, two-worker static crawl, extraction. Production image `sha256:1be6c8576ffa14f255a8614462964312b7e3c4e0c07f5d8f54417c88d55d0712`; private source/image backup and rollback tag `oracle-api:rollback-trio-20261228T100851Z` retained. Other service container IDs, compose and environment unchanged. No paid calls or model deletions.

Next: verify Rotoxy's authorized connection to search/models MCP and explicit inference aliases; capability-aware task admission, durable scheduling, independent semantic verification, calibrated quality and global backpressure remain separate gates. Consider a restricted service credential when supported. Do not replace existing direct paths or advertise automatic prompt classification.

## Next-agent handoff — 2026-12-27 (supersedes older scheduling priorities)

### Operator environment and constraints

The operator now works from iOS with Oracle hosts as the development fleet. The canonical checkout for a given task belongs on the selected primary development host; confirm its absolute path and Git revision before editing. ORA1 is the primary control/development host, paired to the mobile client. ORA3 and ORA5 have separately authenticated Codex CLIs and are intended as independent peer execution hosts (not merely local subagents). ORA1 also hosts Claude Code using its existing Bedrock authentication. The mobile client's connections are access paths, not proof of cross-host orchestration. Preserve all native credential stores; never copy OAuth material between hosts, rotate accounts to avoid provider limits, or infer account entitlement from a model list.

Any operator-authorized Oracle VM may be used for isolated development, build/test worktrees, fixtures and worker verification. Inventory available CPU, memory, disk, shell and running services first. Avoid production data, live gateways and active workloads; use temporary/private paths and ports. ORA3 hosts existing model gateway services, so isolate tests and do not replace them. Verify the existing checkout rather than assuming Rotoxy is already installed on ORA1. Use the repo's Git history as source of truth; never overwrite a live checkout or unrelated work. Do not publish credentials, topology addresses, session IDs, or private job content in commits. No external deployment, credential rotation, or paid execution without the applicable operator authorization/budget.

### Prioritized work and acceptance gates

- [ ] **P0: Re-establish source/runtime baseline.** Read the current ledger, November 6 Codex worker verification and November 4/6 DAG contracts. Record branch/commit, existing worktree status, installed CLI/server versions, and service/runtime SHA separately. Run clean build, focused tests and release verification. Preserve existing verified behavior and do not duplicate the scheduler.
- [ ] **P0: Verify real distributed Codex execution.** The Nov 6 implementation has synthetic local integration evidence, but the first live controlled job was rejected before native invocation. Add or verify the authorized transport from the primary controller to independent worker hosts using their existing installed CLIs/App Servers; do not assume local profile support implies remote-host support. Begin with two bounded read-only marker tasks on ORA3/ORA5 plus independent coordinator work on ORA1, using the same sanitized committed snapshot and no credentials. Record exact host, pinned provider/profile/model, timestamps, receipt and result marker; demonstrate concurrent execution and retrieval after disconnect. Test reject/timeout/cancel/ambiguous receipts without replay.
- [ ] **P0: Complete durable worker admission and routing.** Verify existing pool policy, default dispatch-disabled state, trusted origin binding, exact model/effort availability, independent authorized accounts, hard concurrency and job caps. Extend only missing host inventory/transport and task planning. Route by capability, project affinity, current workload and explicit operator policy; respect service-specific limits. Do not combine consumer subscription allowances or automatically transfer work to circumvent them. Use deterministic admission; provide a dry-run explaining why every candidate is eligible or excluded. Separate coordinator from worker capacity and preserve immutable operation identity.
- [ ] **P0: Close approval and recovery seams.** Implement/verify owner-mediated native approval handling, thread/turn ownership, restart/resume, cancellation and reconciliation of ambiguous mutations. Persist queue, leases, artifacts and completion evidence independent of the mobile session. Unknown stays unknown; blocked tasks must not report success. Keep the approval-free read-only pilot as the first gate.
- [ ] **P1: Validate mixed-provider tasks and long-running workflows.** Reuse existing Claude Code/Bedrock, Oracle and Cloudflare DAG contracts. Validate independent subtasks, ordered chunk results, attribution, retry bounds, actual completion and search provenance. Prove job continuation through disconnect/restart using synthetic fixtures before any live workload; keep existing model gateway as inference layer rather than rebuilding it.
- [ ] **P1: Mobile and operator experience.** Fresh-client OAuth/pairing and reconnect checks; clear status for queued, running, blocked, ambiguous, verified-complete, actual worker host/model; review and approval inbox; mobile dashboard validation. Do not infer mobile visibility from a native app server or a CLI test.
- [ ] **P1: Release closeout.** Full CI and actual installed-package smoke, staged test deployment with rollback, independent review, end-to-end evidence, update docs and current completion ledger. Do not mark synthetic or static enrollment as live execution. Defer broad catalog expansion/new features until this core workflow is demonstrably reliable.

Evidence: [November 6 Codex durable worker verification](../verification/2026-11-06-codex-durable-workers.md), [Codex DAG audit](2026-11-04-codex-dag-audit.md), [worker pool policy](codex-pool-policy.md), [fleet execution boundary](2026-11-01-fleet-orchestration.md), [release verification](../RELEASE-VERIFICATION.md). December 27 handoff is a plan, not a claim of completed live tests.

### 2026-12-27 — Independent remote Codex pilot (operator-provided execution report)

Manual proof-of-transport passed; **not yet Rotoxy-managed execution**. ORA1 used its existing SSH access to launch independently authenticated Codex CLI jobs on two distinct remote workers against matching SHA-256 snapshots of the same 162 committed source/test files. Both workers reported Codex 0.180.0; initial noninteractive launches exited 127 because Node was absent from the SSH PATH. Launching through the existing login shells succeeded; no credentials or SSH settings changed. The pilot was read-only, with exclusions for sensitive files, fixtures, historical reports, configuration examples and binary assets.

| Worker | UTC start | UTC finish | Duration | Exit |
| --- | --- | --- | --- | --- |
| ORA3 | 17:15:12 | 17:17:03 | 111s | 0 |
| ORA5 | 17:15:12 | 17:15:59 | 47s | 0 |

The operator supplied the remote shell START/END report, which records whole seconds, and hostname/host-specific execution evidence. Both jobs overlapped for 47 seconds at that precision. This establishes the manual two-host parallel dispatch pattern and returned findings, not native Rotoxy transport, model entitlement, three-host overlap, semantic verification or recovery. No behavioral tests were executed in this pilot.

Next: integrate this proven transport pattern into the existing durable dispatcher with explicit host/worker registration and login-shell or controlled PATH invocation, pinned execution contract, isolated snapshot manifest, host-bound immutable receipts, independent acceptance checks and bounded failure handling. Verify the same two-worker pattern via Rotoxy itself, including durable result retrieval after coordinator disconnect, no duplicate replay, cancellation/timeout and unknown-state reconciliation. Preserve independent authentication and provider limits.

### 2026-12-27 — Gateway and model screening evidence (live vs next work)

**Live, verified on the operator's fleet:** ORA3 Trio LiteLLM preserves its 15 chat aliases. Three formerly invalid decision-model-as-chat routes (`oracle-fast`, `trio-fast`, `cluster-fast`) now use the existing compact Gemma chat model with reasoning disabled; all three staged and live canaries passed exact outputs and completion. The separate decision-only Tev1 model remains installed. Oracle API advertises a LiteLLM URL but its active chat path directly calls Ollama; do not claim that the two gateways are already a chained inference path.

Oracle API is the search/retrieval gateway. One centralized SearXNG instance supplies actual web discovery; the six extraction workers perform bounded, public-only pinned HTTP fetches. Crawl4AI runs on three existing workers and now has a protected fleet console with native monitors/playgrounds. The live API adds `POST /crawl`, `POST /crawl/batch` (1–4 unique URLs; at most two concurrent healthy workers, one lease per worker, ordered per-item results), and `crawl_url` on `/search/mcp`. It fetches public HTML with strict URL/DNS/redirect protections, sanitizes it, and passes static raw HTML to Crawl4AI for Markdown. Private, metadata, tailnet, file/raw and nonstandard-port targets are rejected; no unrestricted JS browser navigation. Offline, staging and live acceptance each passed seven checks; existing search and extraction were retained. Backups/rollback retained; no existing models/other containers deleted. Do not conflate the console with dispatch or claim JavaScript rendering is live.

**Measured screening only:** 146 original synthetic requests followed by 51 isolated official-HF GGUF requests on one eligible ARM host. The added matched 14-case screens: LFM2.5 1.2B 5/14 strict, 9/14 semantic, 0.625s warm median; Ministral 3 3B 4/14 strict, 6/14 semantic, 2.074s; SmolLM3 3B 3/14 strict, 6.703s (correct-but-truncated responses are not passes). Existing Qwen3.5 4B and compact Gemma each 11/14 strict, 2.242s and 1.267s respectively. All three added models are excluded from production routing pending application-specific evidence. The existing 2B replicated model performed poorly in quality tests; do not confuse replicas/throughput with reasoning quality. Tev1 scored 12/12 synthetic typed decisions via `/v1/systemone`, not chat completions, but this is not calibrated confidence or proof of production decision quality. Existing Dolphin Phi screening also performed poorly (1/14 strict, nine capped outputs); do not promote a model solely for an 'uncensored' label. Verify distribution provenance, total parameter count vs effective count, quantization, licensing and task performance before new model adoption. Candidate trial container stopped; original production models retained. No new general fleet replica is deployed.

**Next: completion is a backend contract, not a prompt.** Implement against existing scheduler/DAG storage, not a parallel queue:
- [ ] Teach new sessions via a project `AGENTS.md` / portable Rotoxy skill when to use `job_submit`, `job_status`, `job_results`, and escalation tools; MCP is the shared interface, not a memory substitute. Hooks may trigger checks/checkpoints but cannot replace server-side enforcement.
- [ ] Each job has an immutable ID, versioned task plan and acceptance criteria; each child has an input manifest, dependency edges, leased worker assignment, deadline, capped retries, result artifact manifest and independently checkable evidence. Use deterministic routing rules first; consult the typed decision model only for ambiguous classification. A coordinator proposes a bounded DAG; scheduler validates it against registered capabilities, worker health, availability and admitted budgets. LiteLLM routes only inference among eligible replicas; crawler dispatcher leases appropriate workers separately.
- [ ] Persist operations and receipts before mutations. States include queued, leased/running, validating, pass, fail, unknown/ambiguous, canceled. A transport/model finish or expected-marker match is necessary but not sufficient for semantic completion. Verify deterministic schema/coverage/unique identifiers/sources first; use a separate evaluator for semantic quality and evidence with pass/fail/unknown outcomes. Unknown cannot be marked pass. Do not blindly replay ambiguous post-dispatch mutations. Lease expiry triggers reconciliation; only known safe/idempotent failed work is retried with a bound.
- [ ] For large public-source corpus jobs, divide into bounded records/batches with explicit IDs. Stage discover → fetch → extract → verify sources → rewrite/score → independent quality review → merge/dedupe/final coverage checks. Persist every record and checkpoint so a several-day run survives disconnect, model failure or host restart. The final completion gate compares expected record IDs with validated records; a worker saying 'done' is not a gate. Test deliberate truncation, duplicate, malformed result, source uncertainty, worker lost receipt, partial batch failure and restart before declaring reliable.
- [ ] Wire Rotoxy's explicit resource registration to the documented live search/crawl endpoint contract and verify auth, bounds, per-item errors, attribution and provider separation. Extend bounded batching above four URLs only with durable jobs, fairness/backpressure, cancellation and measured throughput. Keep one SearXNG primary and consider standby for resilience, not automatic six-way replication. Expand crawler replicas only after saturation/resource measurements. JS-heavy pages require separately validated browser-egress confinement, including subresources/redirect/DNS rebinding; until then report unsupported rather than weakening the browser boundary.
- [ ] Run a controlled same-task cost/latency/quality comparison between normal agent web research and fleet research, measuring actual fetched sources, p50/p95 wall time, extracted input tokens, citations, completion quality, cache hits and retries. No unmeasured token or speed claims.

## Current checkpoint

Release follow-up:60ba6bc is deployed; CI41875806440 passes. Public health now
scopes account counts to the configured upstream and omits inactive historical
credentials. Local full integration file passed13/13. Delegated capacity
presentation fix clamps free slots to current limit minus occupied work and
scheduler availability, preserves ambiguous reservations; build and31 focused
Node tests passed. No further paid dispatch. Public Funnel edge checks were
intermittent: one edge200 while two timed out; local and normal tailnet access
remain healthy. Do not claim every public edge is continuously reachable.


Latest 2026-11-04 evidence supersedes older chronological entries below:
- Backend/CLI deployed3e47ae6; CI41867073940 passed. Follow-up894411e is staged,
  with21 focused Node tests and5 retirement tests passed; release CI in progress.
- Main durable jobs now execute Claude Code, Oracle and Cloudflare. Controlled
  job rx-unified-restored-capacity-20261104-d completed with validated outputs
  and2.455s three-way request overlap. Claude reported $0.004889.
- Three exact blocked legacy reservations retired with consistent backup and
  journal; two unrelated Cloudflare ambiguities preserved. Historical purge is
  still separate and incomplete.
- Browser inventory confirms authenticated admin; inspection control fails.
  Authenticated visual acceptance remains unverified.
- Remaining: Codex durable DAG integration and native-account binding protection,
  objective planner, complete Oracle/search acceptance, historical purge and
  end-to-end fresh-client/reconnect/recovery/browser acceptance.


- Operator resumed implementation on Sol after the architectural pass.
- Source checkpoint `9f7d26e`: config/doctor/health corrections, shared Oracle-aware
  search configuration validation and UI, Cloudflare receipt/cancellation fixes,
  and clean forwarding of CLI diagnostic failures.
- No paid test, new Claude worker, deployment or production data migration occurred.
- C01 build +29 focused tests; Oracle-aware resource regression 2/2;
  E03 focused tests 10/10; control wrapper tests 11/11. Full Node suite passed 682/682
  at `/tmp/rotoxy-completion-node-tests.log`; durable jobs passed 90/90.
  C03 subsequent build and CLI-focused tests passed 2/2.
- C03 readable CLI subset is locally verified. Endpoint command remains pending E01.
- Preserve three untracked October 22 operator handoff/planning files.
- Source baseline: `1081f424`; deployed runtime last observed: `1c2c7e99`.
- Existing mixed Cloudflare failure remains a failed acceptance test, not a retry target.

## Assignments and exit evidence

| ID | Owner / scope | Dependencies | Status | Required evidence |
| --- | --- | --- | --- | --- |
| A01 | Parent: architecture and recovery contracts | none | Decisions recorded | Contract reconciles audit with approved requirements |
| C01 | Luna/parent: optional upstream, canonical resource config, truthful health | A01 | Locally verified; not deployed | Focused tests + build; no weaker private-file checks |
| C02 | Luna: exact-ID preview; active retirement fence | C01 | Preview tested; apply unsupported; fence in progress | Exact preview, private backup, mixed-job isolation and crash recovery tests |
| C03 | Luna: shared diagnostics, human output; endpoint command still awaits E01 | C01, E01 | Readable views verified; endpoints pending | Exit-code/JSON contract tests and readable installed CLI output |
| E01 | Parent: shared authenticated directory, dashboard and CLI | C01 | Local implementation/test in progress; provider MCP scopes pending | Scoped discovery and API isolation; no hypothetical working routes |
| E02 | Provider worker: Nebius encrypted onboarding and model choices | E01 | Pending | Real metadata + bounded inference, separate API/job selection |
| E03 | Luna: Cloudflare receipt/cancellation; live canary diagnosis remains | C01 | Local receipt tests passed; live pending | Missing-marker/truncation/abort tests; new live job only |
| W01 | Luna: Codex server approval transport; durable execution still pending | A01, C01 | Transport groundwork under verification | Thread/turn receipts, approvals, cancel/restart, origin protection |
| W02 | Agent worker: Claude execution and owned-process reconciliation | A01, C01 | Pending | Bedrock task artifact, session/approval/error/recovery evidence |
| O01 | Oracle worker: shared capacity broker, catalogs, enrollment | A01 | Pending | Direct + ROTOXY concurrency isolation; added host without code change |
| O02 | Oracle worker: even/adaptive batches and model policy | O01 | Pending | Ordered chunk artifacts, model eligibility, fairness, no duplicate work |
| S01 | Search worker: guarded crawl/Markdown/schema extraction | O01 | Pending | DNS/redirect/egress, limits, cancel, provenance and research tests |
| R01 | Routing lead: validated objective planning and eligible-resource scheduling | W01,W02,O02,E02,E03 | Pending | Native-account protection, pins, budgets and mixed DAG proof |
| U01 | UI worker: six destinations, compact profiles/models, state explanations | C01,E01 | Pending | Built-in browser desktop/mobile/keyboard, all routes, no blank errors |
| U02 | UI worker: jobs, approvals, real analytics and durable inbox | R01,U01 | Pending | Source/event matching and reconnect without duplicate events |
| D01 | Docs worker: guide/skills/examples + removal of stale product descriptions | C02,E01,R01,U01 | Pending | MCP onboarding from another authorized client/project |
| V01 | Integration lead: full release verification and rollback | all required gates | Pending | Mixed execution, failures/restart, CI, installed CLI/browser, running SHA |

Assignments require explicit file ownership before dispatch. At most two native
agents including parent. Do not assign more workers merely to occupy slots.

## Verification budget

New phase allowance: $5 total estimated paid-provider verification; $0 newly
dispatched as of this checkpoint. Before dispatch, reserve a conservative estimate,
record operation/provider/model and stop conditions, then reconcile reported usage.
Unknown pricing or an unbounded call does not consume an assumed zero budget.
Subscription quotas and Oracle CPU work are recorded separately. Development-agent
spending is not silently charged to this verification allowance.

## Exact next action

C01/E03/C03 subset reviewed and locally tested. Continue C02/E01 with explicit
ownership: retirement preview and capability-backed endpoint directory, then remaining
worker execution/routing/UI gates. Running gateway and monitor are unchanged. No
release activation until release/rollback and browser acceptance checks. Never kill
the active monitor/gateway as stale workers.

## Resumed endpoint/retirement checkpoint

Operator resumed on Sol after switching accounts. No Astra needed for current work.
New endpoint directory uses existing encrypted provider stores; `/admin/endpoints`
and `/admin/api/v1/endpoints` require admin authentication; `rotoxy endpoints`
uses the same function. Status is local metadata, not authentication/inference
verification. Custom provider paths are derived from saved IDs. Public generic
`/providers` remains a static protocol directory; scoped provider MCP routes remain
pending and must not be claimed complete.

Retirement script is read-only preview. Its `--apply` explicitly refuses because
cross-store dependency classification and journaled restore are not implemented.
No production purge, paid test, runtime deployment or new Claude process occurred.

## Source checkpoint de50128

- E01 shared directory committed/pushed as `389d22a`; focused provider/CLI/directory
  checks passed 13/13, final directory API/CLI parity regression passed 1/1.
- C02 preview committed/pushed in `1f93315` + mixed-sibling correction `de50128`;
  synthetic preview tests passed 3/3. Apply remains explicitly unsupported.
- Active provider retirement fence is currently delegated, uncommitted and under
  focused verification. Retrieve its result before staging those files.
- No new paid calls, runtime purge or deployment. Astra is not needed currently.

## Retirement and Codex transport continuation

- `9e9bc92` commits retired provider execution guards; focused adapter/runtime
  suites passed 46/46, including no Python assignment creation and preserved Oracle
  inference eligibility. Six obsolete session-success tests now assert retirement.
- Parent extended active-view filtering to legacy account counts, inventories,
  probes and tool refresh; local retirement/UI integration passed 15/15.
- Luna implemented Codex transport server-request handling and one-time response
  support; no approval is automatically answered. This is not an executor.
- Final single build succeeded; Codex/retirement tests passed 10/10. The concurrent
  build was stopped by its owner. Host memory/swap pressure slowed verification.
- Runtime remains unchanged; no native subscription worker launched after the
  operator account switch, no paid test, purge or deployment.

## Full regression and navigation status

`c2b9aa3` is pushed. Full regression was stopped after workspace execution test
stalled; isolated 75-second run exited 124. This is not a full-suite pass. Luna
is investigating read-only; do not infer retirement caused it without evidence.
Navigation changes and Activity/Settings landing routes are local, parent-wired;
first focused run exposed custom-nav group rendering incompatibility, now fixed.
Final rebuild and focused navigation tests passed 10/10. No deployment.
Workspace execution test is rerunning alone with a 240s outer deadline; no compiler
competition. Its own reconciliation deadline is120s, so prior75s isolation was
insufficient and cannot alone establish a regression.

## Workspace verification result

Standalone workspace execution test passed 2/2 in33s after compiler completion.
Prior75s isolation timeout and full-suite stall under memory pressure are not proof
of a retirement regression. Still require a complete post-retirement full-suite run.
Built-in browser access reports disabled in Work settings; visual acceptance remains
unverified. Navigation source/build/focused tests passed10/10 and is pushed3f0392f.

Luna now owns new `src/providers/claude-code-jobs.ts` and its synthetic tests only;
no paid launch or runtime integration is authorized by that module's existence.
Parent owns Oracle model catalog deduplication and growable host attribution tests.

## Complete run and targeted corrections

Full post-retirement Node run completed691 tests:686 passed,5 failed. Failures
were two navigation expectations and three retired-provider behavior expectations.
Resource map link restored; disclosure assertion limited to task panels; direct
retired MCP operations must fail without network; legacy readiness cannot become
available through credit readings. Affected suites and new Claude executor tests
passed35/35 after build at `/tmp/rotoxy-final-followups.log`.
The last globally green suite was before these retirement/navigation changes.
Do not call the complete suite green until a fresh full pass.

Claude CLI executor groundwork is locally verified with a fake executable: trusted
canonical paths, explicit Bedrock environment, stdin prompt, bounded output/time,
session/resume IDs, cancellation of owned child only and ambiguous post-start
failures. It is not wired into durable job dispatch and has no live-model proof.
Luna now owns Codex explicit profile-pinned turn execution groundwork and synthetic
tests; no native subscription execution is being launched.

## CI restored

GitHub run41429563666 passed for pushed9b7207b, providing complete CI evidence
after the navigation/retirement test corrections. Earlier navigation commits had
failed CI and are superseded. This is not runtime deployment evidence. Codex
profile-pinned turn groundwork remains local under its own focused build/test.

## Codex executor verification

Profile-pinned turn groundwork build and focused tests passed12/12 after final
security review. Installed protocol schema verified resume/turn fields. Resume
checks exact thread ID and pins model/cwd/on-request/read-only; every turn also
pins read-only sandbox with network disabled. No automatic approval or retry.
Origin label is advisory until the server-side broker verifies it; therefore
public/durable dispatch remains disabled. No real subscription task launched.

## Production access repair

Operator reported another chat could discover no workers. Actual liveMCP lacked
inferenceResources because gateway1c2 was never updated. Activated CI-passed03f9986
with private rollback backup, unchanged Funnel and CLI links corrected. LiveMCP
now discovers8 healthy CF resources and eligible Oracle pool. Production proof
rx-desktop-access-20261102-a completed and result retrieved via this MCP caller.
See ../verification/2026-11-02-production-worker-access.md. Source mixedcanary all3
complete (1.590s request overlap). Nebius encrypted onboarding+30-model catalog
passed; no Nebius inference/automatic selection. Two $0.001 conservative CF
verification reservations; no purchases/topups. No historical purge.

Origin broker files now pass four local tests, but remain unwired. Next:
integrate executor modules into durable jobs with
server-resolved origin protection and explicit permissions; do not claim native
subscription worker dispatch ready. Browser visual gate still unavailable.

## Individual pools and task-contract continuation

See `../verification/2026-11-02-pool-scenarios.md` for live catalog/operation
evidence and remaining coverage. Ollama, Cloudflare and Oracle direct catalogs
answer; no direct Claude Code/Codex inference API is advertised. Ollama completed
two classification requests but failed strict raw JSON both times. Official cloud
documentation confirms structured output unsupported; source now rejects those
contracts before spending quota. Oracle canonical credential resolution now matches
the directory when the environment override is absent. Explicit invalid overrides
remain failures. Source requested-model attribution is corrected for inference.

New live Oracle job `rx-oracle-contracts-20261102-a` completed three tasks on ora5,
ora3 and ora6, with 8.840s overlap between independent requests and dependency
ordering preserved. Classification passed exact text; transformation/extraction
repeated markers and failed exact-text validation. Scheduler completion is not
arbitrary artifact validation. No automatic replay or additional paid API call.

Local build plus pool/gateway/origin suites passed9/9; Python durable-job suite
passed90/90. A follow-up build/tests covers the new trusted Claude profile adapter.
That adapter reuses the existing registry and process executor; it is not yet a
durable public dispatch path. Latest source changes are not deployed. Next is
durable executor integration and origin-binding routes, then full mixed-pool,
restart/worker-loss and browser acceptance; never mark the overall plan finished
from these focused tests alone.

## Worker-feedback delivery upgrade

The operator correctly identified that inbox persistence alone does not tell a
dormant originating agent when work changes. Live Oracle completion events were
retrieved from the inbox, but the legacy monitor has no Oracle event-to-native
delivery path. No automatic resumption is claimed for that monitor.

Official MCP Events documentation now describes an event-driven ChatGPT Work/Cloud
plugin path. This supersedes blanket statements that ChatGPT cannot respond to
MCP-originated events. Added opt-in source support for `events/list`, subscribe and
unsubscribe, encrypted subscriptions, public pinned callbacks, signed verification
and delivery, durable outbox/receipts, secret rotation, access rechecks and epoch
revocation. Added read-scoped `job_wait` for active callers, with slow-sibling and
guidance handling. Updated portable MCP guide and optional skill together.

TypeScript build passed. Integrated focused suite passed38/38; subsequently added
real-disk restart case passed with the entire event suite10/10. No live callback
or resulting ChatGPT turn has been observed. Environment opt-in is currently off
on the live03f9986 gateway. `6c95d76` is pushed and full CI41439361329 passed.
Feedback commit `bb4ad7b` passed full CI41443919065 and is activated. Public
healthz is healthy; native MCP job_status still works and now reports the real
requested inference model. Installed short-lived local test JWT proved events
advertisement/catalog, job_wait and private callback rejection; zero subscriptions
were registered. It is not proof of a real ChatGPT subscription or response.
Rollback backup: `/home/jq/.local/state/rotoxy/releases/rollback-bb4ad7b-1793622313`.
No paid calls, old monitor restart or production data purge occurred.

Follow-up build and16 focused tests passed for fast-job subscription catch-up
and post-dispatch Oracle timeout ambiguity. Do not replay a lost synchronous
response: the main DAG does not yet use the separate durable Oracle queue's
stable ID/status/result mapping. That bridge also requires queue finish evidence
and host-binding reconciliation. Actual supported-client subscription and
response remain the feedback acceptance gate. Details: `../architecture/worker-feedback.md`.

## Activated feedback follow-up

Running code/CLI: `73cf0d021ac3d8d8aae45ab2eb5c496889665262`.
Full CI41445419922 passed; targeted follow-up16/16 passed. Rollback backup:
`/home/jq/.local/state/rotoxy/releases/rollback-73cf0d0-1793622858`.
No active operations/tasks existed at restart. Public healthz and the existing
native MCP guide work after activation; guide advertises bounded waiting, MCP
Events and slow-Oracle uncertainty. No real event subscription has been created.
The operator has been asked to perform the supported Work/Cloud subscription
step for the completed Oracle test job; do not fabricate its callback or reaction.

Exact next actions: verify that client subscription/delivery/reaction; then
integrate DAG Oracle work with stable-ID durable queue and terminal evidence,
preserving host eligibility. Codex/Claude native resume wiring and the remaining
completion gates above are still open. Do not implement another event engine.

## Claude Code and direct Bedrock continuation

User approved both paths under the existing AWS identity. New source connects the
existing trusted runner/executor to the workspace attempt table through an additive
owner/profile-bound Python ledger bridge. It exposes claude_workers, submit/status
and owned cancellation, plus agentResources in job_workers. Shared AWS source is
an owner-private settings reference; no credential is copied into ROTOXY state.
Direct Messages and model-list routes use the three selected operator model IDs.
The endpoint directory includes the Anthropic Messages base URL.

Actual source gateway task claude-worker-bedrock-20261102-a completed through MCP
and real CLI, exact marker and review artifact retrieved. Haiku requested/reported
IDs match; CLI cost $0.001626. Direct Haiku SDK and gateway Messages requests also
passed exact output checks. Opus/Sonnet are permitted, not newly execution-tested.
No provider call was replayed. Owner-only source settings permissions were fixed.
Private pre-migration backup: ~/.config/rotoxy/backups/claude-durable-1793646514.

Worker policy is read-only tools, one process, explicit model, bounded timeout and
$0.25 CLI budget (not a guaranteed billing limit). Results up to16KiB are retained;
workspace artifacts preview them, not silently replace the full result. Native
Claude attempts remain separate from the main Oracle/CF DAG. MCP Events can
observe claude:<taskId>; a real ChatGPT reaction still needs client verification.

Focused integrated Node subset49/49 passed before the final cancellation/result
retention additions. Python bridge+legacy15/15 and result-retention Node12/12 pass.
Final cancellation tests/CI/activation remain pending; current live still73cf0d0.
See docs/verification/2026-11-02-bedrock-claude-workers.md. Do not duplicate the
new existing-DB bridge or claim unrestricted coding/autonomous approval support.

Claude worker CI41509466823 failed on two synthetic CLI tests because their shebang
assumed /usr/bin/node. Use process.execPath in fixtures; the real Bedrock canaries
are not the failing cases. Root also moved model/profile preflight ahead of attempt
reservation and redacts exact loaded AWS credential values before result storage.
Latest runtime build passed; full corrected CI is required before activation.

### Claude/Bedrock release gate closed — 2026-11-02

Running code:7e4290d094a26a18f08236d0420ab8629feb7734. CI41510207022 green
(741 Node tests per runtime22/24,548 supervisor Python tests,Oracle API green).
Installed real Claude task succeeded, matching Haiku model and review artifact;
CLI-reported cost$0.001566. Installed direct Bedrock catalog(3 models) and Messages
exact-response execution passed. Publichealthz200; CLI endpoint directory updated.
Private backup rollback-7e4290d-1793647859 preserves old service/links/config/DBs.
No fresh external OAuth login or visual QA claimed; built-in browser disabled.

Remaining product work is separate: Claude workspace tasks are not main job_submit
DAG tasks; worker policy is read-only Read/Glob/Grep at capacity1. Actual ChatGPT
event callback/reaction, unrestricted coding policy, full mixed-provider planning,
and historical retired-provider purge are not complete. Next integrate the existing
Claude execution contract with the main scheduler before claiming automatic
mixed-provider Claude dispatch; preserve private attempts and do not replay them.

### Main Claude DAG integration — 2026-11-04 (local gate)

Added explicit agent/claude-code task execution, trusted profile discovery and
main-scheduler binding. Reuses Claude workspace task/attempt ledger; no duplicate
queue. Python enforces profile/model/time/output/owner fences and no replay after
lease loss. Job cancellation now reaches owned Claude children; generation-conflict
receipts are bounded. Real Python+fakeCLI integration passes dependencies,
idempotency, artifacts and cancellation. Final agent/worker subset43/43 passed;
Python5new+90existing passed. See verification/2026-11-04-claude-unified-jobs.md.
Next: full CI, private config profile binding, backed-up release activation, real
bounded Claude/Oracle mixed job, and restart/result retrieval proof. Do not claim
those production gates complete from local tests.

### Unified execution production gate — 2026-11-04

Running backend8cc347a, readable launcher66e859b. One ordinary job completed
Claude/Bedrock, Oracle and Cloudflare tasks with validated outputs and model/source
attribution; Claude package inspection matched local name and dependency count.
Pairwise execution overlap verified; no triple-overlap claim. Job IDs and detailed
proof are in verification/2026-11-04-claude-unified-jobs.md. Configured, occupied,
available and retained capacity are distinct; another client's ambiguous slots
were never cleared. Full backend CI752Node per22/24,556Python and18Oracle passed.

Follow-up source fixes: generic ROTOXY metadata no longer claims LightSprint;
retired optional-upstream doctor probes are skipped truthfully; native worker
startup now defers dispatch until executor attachment and preserves durable
profile bindings during bootstrap. Real Python restart test verifies persisted
results without replay after cancellation. Root corrected CLI formatter test
expectations after an extra plan-output detail changed its snapshot (CI41860043789).
Next: full final CI, activate these small follow-ups, rerun doctor and retrieve
existing job results without paid calls. Built-in browser navigation is failing
its browser.user API; all3 public Funnel edges return login200 in4–5seconds.
The fresh login link is available; authenticated visual QA still pending.

Still open beyond this gate: Codex subscription durable execution/native-account
protection end to end; actual client callback/resumption QA; exact-ID historical
retirement purge with backup/rollback; remaining search/Oracle/UI acceptance and
arbitrary-objective planner gates. Do not count static registrations as execution.

### Retired capacity and agent guidance — 2026-11-04

Exact preview/apply utility released3 blocked legacy provider reservations after
consistent SQLite backup/hash and transaction-fenced revalidation. Two unrelated
CF ambiguity records are unchanged. History/results/dependencies remain; full
historical purge is still separate. Backup:retired-legacy-slots-20261104. Utility
5/5tests pass. Doctor now distinguishes skipped optional probes from unverified
required evidence. Portable skill updated; local installed skill updated additively.
Native task cards carry parent job/task linkage. No additional paid dispatch has
occurred since successful three-provider c; probe d stopped before submission.
