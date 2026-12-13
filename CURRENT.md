# Ron OS — current cross-domain state

Updated: 2026-11-12 Europe/Istanbul
Status: **GITHUB_CANONICAL / CURRENT OWNERS ROUTED / OPEN RESIDUE BELOW**

## 2026-11-21 Execution acceleration — Ron-confirmed plan; staged rollout

- **Ron decision:** use ChatGPT for goals/judgment/exceptions; reuse fixed verified multi-step execution in existing executors, parallelize only independent resources, resume immediately when blockers clear, verify outcomes before counting success, and use ADB/Shizuku alternates only after equivalent scoped live verification. Manual Ron priority and single shared A55/VD ownership remain. Do not infer permission for generic input, replay uncertain writes, new paid/model quota consumption or duplicate infrastructure.
- **Live execution owner:** existing TickTick queue task `6ad83e4d8f0899b8c557eacd` (project `6ad83dfa8f086e43495bde94`), decision comment `6b01553d8f0887ff0a3ac1d6`, implementation checkpoint `6b0157218f0887ff0a3b2280`. Exact mutable phone and integration state remains on Phoenix in `~/.local/opt/ron-phone-agent/README.md`, `~/.local/opt/do-it-now-mcp/QA-CHECKPOINT-20261115.md`, and existing Last War owned runtime/notes. Read fresh owners before claiming completion.
- **2026-11-21 08:32 UTC partial:** existing 1120B fixture workflow was combined into one managed verify/cleanup/promotion attempt; active awaiting exclusive idle A55, not yet live terminal. Existing scheduler excludes duplicate phone-target dispatch during that exact workflow while allowing independent queue; existing metric separates wait from independently verified completion. Existing Last War read-only OCR helper adds bounded Daily counters. Existing game owner separately verified 200/200 and all five Daily chests at 08:24 UTC; this is not evidence of acceleration caused by the new workflow. Next: terminal proof and cleanup, existing staged connector continuation, then exact same-package v1.9 update and mobile-only native Shizuku probe under existing permission/ownership gates. Actual production fallback and full speedup remain OPEN. No new recurring timer or duplicate executor.

## 2026-11-08 Phoenix n8n integration — verified

- **Live owner:** n8n Community 2.46.6 on Oracle Phoenix ARM64, rootful Podman Quadlet `ron-n8n.service` with 3 GiB memory cap and image pinned to `ghcr.io/n8n-io/n8n@sha256:8602f5dfacbe2c931eeafd010de0e68182310e9f309921e780ab69182e92b3ae`. Owner setup complete, independent owner login verified again after restart.
- **ChatGPT execution route:** connected Oracle Phoenix Admin, run the authorized call on the VM with root access for protected credentials. REST base `http://127.0.0.1:5678/api/v1`, header `X-N8N-API-KEY`, key read in-process from `/etc/ron-n8n/rest.key`. Test workflow created, read, edited, published and triggered by authenticated webhook; REST execution #6 returned success and the edited response matched. Test workflow unpublished and removed, GET 404 after restart. At Ron's explicit direction the existing private key now has all 109 scopes offered to the owner. Key-only workflow, user, execution and credential listings returned HTTP 200; anonymous user listing returned HTTP 401. Key validity 90 days from creation. The installed REST contract has no general manual-run endpoint. Use an authorized webhook or local MCP to start runs. Previously verified CLI scratch fallback used alternate task broker and launcher-health ports (5699 and 5700) to coexist with the service.
- **Protected webhook:** active `ron-chatgpt-local-bridge`, POST `/webhook/ron-chatgpt-local`, header `X-Ron-N8N-Token` read in-process from `/etc/ron-n8n/webhook.key`. HTTP 200 with fixed integration JSON, missing/incorrect token 403 after restart. It accepts no command execution. This workflow has execution payload saving disabled because n8n had retained the header in run data. The affected test record was removed and the token rotated. REST and MCP verified the earlier independent successful MCP run #8; the output was read back via REST. For future bridge calls consume the synchronous webhook response.
- **Instance MCP:** enabled at local `/mcp-server/http`, Bearer token from `/etc/ron-n8n/mcp.key`, automatic workflow exposure disabled. The bridge was explicitly enabled. From Oracle Admin, MCP initialize, tools/list, search, execute and get_workflow_execution were verified. Run #8 independently returned success from REST and MCP, with fixed response data in REST. After restart MCP search and execution read-back passed and anonymous MCP returned 401. The n8n endpoint remains private. Ordinary Chat on the user's Plus account uses the existing `@Oracle Phoenix Admin` app. Its refreshed catalog adds `n8n_workflows`, `n8n_execution`, `n8n_create_workflow`, `n8n_update_workflow`, and `n8n_run_workflow`. Ordinary Chat independently verified typed creation/read (temporary workflow `KKcN7BP112RlD9pr`) and typed update/manual run/status (execution `13`, `success`); n8n REST confirmed both and temporary workflows were deleted. The app's existing generic admin tools remain available. No separate n8n app is required for the verified operations.
- **Private access and recovery:** n8n and noVNC listen on loopback only (5678 and 6081); no Caddy references to these ports. Secrets are root-only files under `/etc/ron-n8n`, never place values in command arguments, output, chat, GitHub or logs. Data persists in `/var/lib/ron-n8n`. Existing daily backup timer remains active at 04:10 UTC with seven-day retention. Root-only local backup now includes SQLite, encryption material and the protected client credential files. Archive permissions, credential byte equality, restored SQLite integrity and the active workflow row verified.
- **Operational check:** Caddy PID and restart count matched the baseline, Hermes gateway remained active and queue, Last War and repair nudge timers remained scheduled with successful latest service exits. This is a runtime/scheduler check. n8n is a supplementary executor. Existing Hermes, TickTick and ChatGPT queues retain their current authority.

## 2026-10-01 whole-system / interaction audit checkpoint

- **RECOVERED:** Neon accepts direct queries and canonical public System health/snapshot works. Exact production evidence and limitations: `projects/lifeup-system.md`. No player-state mutation.
- **EXECUTION, NOT GLOBAL BUILDING:** nutrition has direct early execution since 24.09; German lessons 1–2 are verified; current lesson/quest details stay in learning/System/live owners. Do not promote prefilled diary or Calendar blocks to execution.
- **REAL STALE PROJECTIONS:** current Calendar still contains not-started nutrition copy and older Nicos/Anki-primary commute instructions. Nutrition board #28 owns the scoped Calendar proposal; current learning owner supplies Bebris-first design. No external write was performed.
- **STRATEGIC OPEN:** previously established work/university timetable conflict remains unresolved at course-level attendance/records; no fresh legal/status conclusion, job exit or career choice follows from this audit. `domains/mobility.md` owns the next evidence step.
- **FINANCE:** low-attention monthly cash-count workflow already exists in the Finance owner; actual present cash/debt/inflows remain UNKNOWN until direct evidence. Do not add daily tracking by default.
- **ASSISTANT AUDIT ASSESSMENT:** prioritize reliable execution -> evidence of effect -> correction; no new System feature, generic integration, quote collection or additional optimizer rule is justified without a demonstrated gap. Anti-error core already exists; mechanism-space behavioral screening is scoped evidence, not universal production compliance.
- **LIMITS / NEXT:** live XMind structure/change history, current Liftosaur state, private university attendance records, marketplace contribution-profit analytics and an actual current cash count were not verified by this audit. Existing owners preserve their known fallback. The next high-consequence uncertainty is course-level attendance; exact Calendar projection repair is a separate bounded live edit.

## Historical 2026-09-23 nutrition checkpoint — superseded for execution/readiness

- As of 2026-09-23 nutrition architecture was **design-frozen / execution not started**; later execution/readiness is owned by `domains/nutrition.md`. Canonical detail is in `domains/nutrition.md`; do not reopen whole-system analysis absent new evidence or a real execution failure.
- Keep the two model layers separate: synchronized Cronometer donors average ~**3131.5 kcal / 152.7 g protein / 409.7 g carbs / 103.6 g fat / 44.2 g fiber**, while the better current Turkish-SKU/label-calibrated food expectation is roughly **3060–3080 kcal/day / ~145 g protein / ~406–408 g carbs / ~99 g fat / ~45–46 g fiber**. Actual ~2-week outcome trend owns calorie calibration.
- Exact Topkapı timetable continuity was repaired 2026-09-23. The recovered Güz schedule overlaps the current Mon–Sat 07:30–18:00 job on Monday, Tuesday, Thursday, Friday and Saturday; regular full attendance and the current job cannot both run as scheduled. Nutrition launch therefore models the actual work/gym baseline; a deliberately attended class day is an explicit exception, not an unknown schedule.
- Current breakfast execution is **not batch-cooked**: stage the next morning's dry ~80 g oat-flour portion the prior evening, add ~250 ml milk in the morning, microwave ~2–3 min, then add flax/pekmez and eat with the pre-boiled egg within the ~8–10 min target. If this delays 06:30 departure on >=2 days, redesign the morning workflow rather than waking earlier by default.
- Current prep architecture: Saturday evening boil 8 eggs. Sunday after library cook ~650 g raw chicken for Mon–Wed, the full ~700 g cooked-lentil weekly batch (refrigerate ~400 g, freeze ~300 g for Thu–Sat after cooling), and ~420 g dry pasta for Mon–Wed. Wednesday cook ~750 g raw chicken + ~420 g dry pasta for Thu–Sat and move the frozen lentils to the refrigerator. No oat-breakfast batch.
- Existing ~1.20-L lunch container and two cold packs are sufficient for launch design; afternoon chicken can travel in a food-safe resealable bag/wrap, and Mon–Sat 16:45 yogurt is moved to home dinner.
- Ron explicitly authorized both remaining Cronometer corrections on 2026-09-23: move the six 50 g yogurt rows (28.09–03.10) from snacks to dinner without amount changes, and correct the two sardine rows (30.09, 04.10) to the exact Dardanel whole-product layer with donor-only fish micronutrients scaled to ~85 g drained fish/can. The normal connector is not exposed in the current turn. A fallback Cronometer browser write was actually attempted on 2026-09-23 but stopped before mutation because that browser profile has no configured Cronometer credentials/session. **No live change occurred.** Permission is already granted; the only blocker is authenticated live access followed by write/read-back.
- Remaining non-PASS nutrition rows are only empirical/live: #20 first real prep/cleanup/storage fit, #25 first physical procurement/carrying route, #28 live Cronometer write/read-back, and #30 actual launch/adherence. Do not create new paper-analysis OPEN items without material new evidence.
- Day-1 target remains **2026-09-28** if Ron actually starts. Do not infer D3 purchase/intake, food purchase, training resumption, or adherence from planned rows.

## Runtime routing
- Entry: `BOOTSTRAP.md` -> `references/domain-routing.md` -> selected thin domain skills + exact owners -> live owners if mutable. Load this file only when the request materially depends on a cross-domain/global continuation checkpoint, unresolved system-wide maintenance/architecture state, or a checkpoint not discoverable from the selected exact owner(s).
- For nontrivial decisions/design/diagnosis/planning/optimization/self-correction, use `PROTOCOL.md`.
- For migration/hygiene/compaction/dedup or any continuity-loss incident, use `references/continuity-contract.md`; `references/continuity-owner-registry.tsv` is the explicit domain/project-owner registry; `tests/continuity_coverage_guard.py` is the executable regression backstop and GitHub CI runs it.
- `Misterrenok/ron-os` is the canonical continuity/current-state file store.
- Native memory, old chats, Library and exports are leads only for mutable state.
- Durable personal context: `PERSON.md`.
- Stable connector contracts: `references/integrations.md`.

## Reasoning architecture

Current rules: `PROTOCOL.md` (Lean), `skills/total-value-optimizer.md` (conditional), `skills/ron-work-protocol.md`, `BOOTSTRAP.md` and `references/domain-routing.md`. Do not repeat historical evaluation narratives as runtime policy. Exact old checkpoints, scores, contamination corrections, failure sequences and rollback evidence are preserved in [the original two sections at the pinned Git revision](https://github.com/Misterrenok/ron-os/blob/6ba51dc82c495a64aff91b75479c1ab279532820/CURRENT.md#reasoning-architecture) (ARCHIVE_EVIDENCE only).

- Lean protocol was promoted 2026-08-27 (31/32 vs 30/32, zero hard failures after isolated reruns; `tests/protocol-ab-v1/result.md`). Conditional CURRENT routing and direct-mode screening were promoted; they do not prove universal compliance (`tests/current-routing-overhead-ab-v1-screening-2026-09-13.md`, `tests/routing-overhead-ab-v1-result-2026-09-04.md`). Mechanism-space 12-case evidence is revision-specific (`tests/mechanism-space-v1/results-2026-10-01.md`); current evidence/guard must match runtime hashes. No inferred quality score.
- **2026-09-20 targeted stale-current-input / assumption-laundering regression CLOSED for the combined production configuration** (Custom Instructions + Ron OS), not universally. Fresh frozen prompt C1–C5 passed, zero hard fails H1–H4; verified-input contra-test passed. Evidence: `tests/custom-instructions-activation-targeted-pass-2026-09-20.md`, `tests/custom-instructions-activation-contra-pass-2026-09-20.md`. Historical T19 remains 3/4 until a fresh exact-prompt blind 4/4; T20 4/4. T21/T22 were not blind-scored; closeout rules deployed, not proof of universal compliance. Exact cases: `tests/adversarial-cognition-v1/results-2026-09-01-provenance-closeout.md`, `tests/adversarial-cognition-v1/results-2026-09-01-user-auditor-action-handoff.md`. Do not reopen old v1–v4 failures as current state or claim a new behavioral PASS without evidence.
- Capital domain owners preserve learning/execution and relationship boundaries. System/XMind strategy reference is read-only; optional verified file/sheet/topic requires fresh XMind, CLEAR conflict status and upstream owner reference; otherwise UNVERIFIED. No auto-sync or XMind write path. See `system/lifeup/XMIND_STRATEGY_BRIDGE_SPEC.md`; mutable current state remains with exact/live owners.

## Personal skills global installation — historical checkpoint

Repo-local `skills/*.md` and runtime-mounted `/root/.codex/skills/*` do not install user-visible personal skills across chats. The personal Skills store/UI owns live installations. As of Ron's 2026-09-13 confirmation, personal `ron-continuity` and personal `Ron Work Protocol` were removed; do not treat them as active. Repo-local `skills/ron-work-protocol.md` remains canonical. Dated UI inventory, prior nutrition-skill cleanup and exact evidence are in the pinned archive above; rollback issue #26 does not automatically restore `ron-continuity`.

Autonomous composition, proportional adaptive coverage, verified closeout and standing Ron OS continuity-capture authorization are owned by `skills/ron-work-protocol.md` and `PROTOCOL.md`; no broader live-write authority follows. Cronometer boundary carry-forward defect fixed: exact biometric dates use raw `get_biometrics_export`, not the windowed time-series view. See `references/integrations.md` and `tests/adaptive-causal-stress-v1.md`; dated test measurements are not current bodyweight.

## Continuity-loss root fix — 2026-08-26
A cross-domain audit after a real recall failure found that the 2026-08-24 migration/hygiene had a **coverage-blindness** defect: it could make surviving owners internally correct while allowing useful facts to fall between owner categories or be semantically altered during distillation. Concrete losses included finance ownership, personal-profile detail, work/nutrition logistics and training progression semantics.

Systemic fix now active:
- lossless disposition contract at `references/continuity-contract.md`;
- explicit current-owner registry at `references/continuity-owner-registry.tsv`; registered owners cannot silently disappear and new domain/project owners cannot remain unregistered;
- no `too stale -> silently drop` class: potentially useful mutable historical state with no live owner becomes a dated fallback owner;
- all `domains/*.md` and `projects/*.md` owners must route from both `BOOTSTRAP.md` and `CURRENT.md`;
- semantic fidelity checks protect triggers/counts/units/provenance during compaction;
- executable `tests/continuity_coverage_guard.py` + `.github/workflows/continuity-guard.yml` check owner registry/routing and real regression anchors;
- material migrations require a peripheral-domain probe rather than testing only the migration's focal domains.

This reduces the class of silent-compaction/owner-orphan errors. It is a guardrail, not a mathematical guarantee that no future unknown failure mode can ever exist.

## Durable personal context restoration — 2026-08-26
`PERSON.md` was audited against the old persistent personal-context export. Useful non-sensitive durable facts that had been over-compressed were restored: last-confirmed language levels, exact university/program background, and roughly three years of e-commerce experience. Identifying document numbers, exact home address and other unnecessary identifiers remain deliberately excluded from GitHub continuity files.

## Finance
Owner: `domains/finance.md`.
- Last-known planning income structure: salary **35,000 TL/month** + employer food cash **600 TL/workday**, with the historical ~26-workday assumption yielding **15,600 TL/month** and a historical combined inflow model of ~**50,600 TL/month**. Refresh workdays/meal cash and any changed income terms before treating the combined figure as current.
- Employment is **unofficial**, income is received as **physical TRY cash**, and Ron's bank profile is **foreign student**; source-of-funds/KYC friction is material for banking/investment execution.
- Last-confirmed 2026-09-01 savings were approximately **USD 600 equivalent** and sister debt **~USD 1,532**; exact present balances are UNKNOWN without a newer direct count/payment report. Sister is indifferent to repayment currency, so the debt is not a hard USD-matching liability.
- Historical modeled free cash after food/other expenses was roughly **14.5–14.8k TL/month**, but this is not a live surplus fact until underlying expenses are refreshed.
- Investment objective: **highest practical risk-adjusted return with as little ongoing involvement as possible**. Germany capital must remain liquid/low-risk enough for departure before **2027-07-27**; current rates/inflation/FX/taxes must be refreshed before execution.
- **No final portfolio allocation is approved.** The recent ~50% PPF / ~50% EUR split was an assistant candidate, not Ron's locked decision.
- No account/card/credential data belongs in Ron OS.

## General health

Owner: `domains/health.md`; live devices/laboratory reports/medical documents/direct symptom evidence own current facts.
- Covers sleep, recovery, general medical care, symptoms, pressure, cognitive health and psychological health without absorbing nutrition or training.
- Durable preferred sleep window remains approximately **22:00–06:00**; recent sleep duration/adherence/latency and any current medical state are `UNKNOWN` without newer evidence.
- Exact health goals, scores and relationships remain live XMind projections; scheduled measurements are not completed measurements.

## Nutrition
- **New-chat handoff requested Sep8:** resume from `domains/nutrition.md` -> `New-chat continuation checkpoint — 2026-09-08`. Next assistant-owned work is the unresolved low-salt bread/basket feasibility and final app-content reconciliation; do not restart the design or infer activation.
Owner: `domains/nutrition.md`; live Cronometer owns diary/log/targets.
- Current proposal saved in same userfile identity version3; full evidence `history/2026-09-08-nutrition-local-recipes-milk.md`. Actual dish assembly, independentshopcomparison, fishdaysodiumfix and A1/A2 evidence through2026 added; noactivation/intakeinferred.
- LocalMarketFiyati Sep8 checkSUCCEEDED using recoveredprioraddress/adjacentgeocoderpoint,1km18branches. FormerusageblockerCLOSED. Pricesaredatedlocaloffers, notphysicalstockcounts; exactNimetTuzsuz/remainingbasketnotallverified. Do notaskrepeataddressorcopyprivateaddress/coordsintorepo.
- Finance: USD250ceiling;~8435TRYfoodconsumption/~10800withreserves;firstpacks~2690, optionalD3bottle263.50extra. D3only600IU/dayproposedwithoutunnecessaryroutinescreen;K2notmandatory;iodinedeficiencynotestablishedbyemptyDB. Nopurchaseorintake.
- AppdeploymentstillrequiresRonsexactauthorization+Day1underexistinggate; oldSep7manifestmustincorporateSep8changedfishdaybread/yogurtbeforewrite. Actualtaste/brandlabels/weighttrendremainunverified.

## Training
Fallback owner: `domains/training.md`; live Liftosaur owns post-export mutable app state.

Fresh Ron-supplied export promoted on 2026-08-29:
- exact export-backed AS_OF is **2026-08-29**; any later manual app change is `UNKNOWN` until the next export;
- active program `txfxzary` («Программа тренировок от Клода»), **Mon/Tue/Thu/Fri**, 43 exercise occurrences and **146 sets/week = 36/39/37/34**;
- exact program source, targets, progression counters, 30 workout records, measurements, equipment and custom exercises are retained in the sanitized dated snapshot and audit under `snapshots/liftosaur/`;
- only explicit non-zero current progression counter is Mon Lying Leg Curl `stall = 1`; no explicit exercise is at deload stage 1/2;
- active-program history contains one session: 2026-08-03 Mon Lower A, 36/36 sets;
- Ron edits Liftosaur manually; new exports are hashed, sanitized, diffed and appended. No live Liftosaur mutation without exact permission.

Subscription remains deferred until the rest of the integrated system is ready. This export is dated app evidence, not proof that the integrated system has started.

## Learning and languages

Owner: `domains/learning.md`; live XMind owns goals/scores, TickTick/Calendar own exact tasks/time, and direct/app execution owns completed study.
- Durable Turkish history clarified 2026-09-20: ~1 year Turkish preparation at **Üsküdar Üniversitesi**, then ~1 year after transfer to **İstanbul Topkapı Üniversitesi**, where Ron passed the proficiency exam and obtained **C1** before entering year 1 of the main programme.
- Historical German starting baseline is **A0**, directly corrected 2026-09-09; `domains/learning.md` now owns verified lessons 1–2 and the distinction from unmeasured broader proficiency.
- Ron accepted a **Bebris A0-first** instructional spine on 2026-09-17. German is a current learning choice with option value for Germany, but **does not imply any chosen profession/Ausbildung occupation**; its strategic priority depends on the broader route comparison.
- Mobility/legal/education owners and current official sources retain authority over visa, university, Ausbildung and certificate requirements.

## Skill capital
Owner: `domains/skill-capital.md`.
- **2026-09-20 correction:** one of Ron's main long-term goals is **financial independence for autonomy**—being able to spend time on what he likes instead of working because money forces him to. **No profession, job title or industry is currently chosen as his desired endpoint.**
- The previously proposed commerce+analytics+automation stack and German Ausbildung occupations are **assistant-generated candidates only**, not Ron's career commitment. Ron's ~4 months Trendyol-only exposure remains the truthful baseline.
- Skill choices should preserve optionality, build transferable evidence and improve income/capital/autonomy while also generating preference-relevant experience.
- Default architecture: one primary build skill -> deliberate practice/application -> proof of capability -> monthly/material-milestone review; concrete study execution remains with learning/live sources.

## Social capital
Owner: `domains/social-capital.md`.
- System status: **ACTIVE / NETWORK INVENTORY UNINITIALIZED**.
- 2026-09-20 correction: Ron has no chosen profession; networking targets must follow the **specific route currently being tested**, not create a de facto career choice. Existing FISI/data/digitalization/e-commerce circles are dated candidate contexts only.
- No contact inventory or trusted-relationship count has been inferred/imported. Specific contact/message state stays with direct/live sources and outreach still requires exact task authority.

## Mobility / residence / Germany

Fallback owner: `domains/mobility.md`; Ron's direct report owns confirmed personal outcomes, while official/live sources own unreported current legal/process details.
- Residence-permit renewal approval is **CONFIRMED**. Ron-supplied e-İkamet evidence shows planned student-permit validity **2026-09-25 through 2027-07-27**; use **2027-07-27 as the outer planning deadline**, not a guarantee of eligibility until that date. Card production/PTT delivery/physical receipt remain `UNKNOWN`.
- **2026-09-20 education history:** ~1 year Turkish preparation at Üsküdar Üniversitesi -> transfer -> ~1 year Turkish preparation at Topkapı -> C1 proficiency passed -> now **year 1** of the **2-year** Topkapı Plato MYO Otomotiv Teknolojisi programme. Current student status was directly confirmed ACTIVE on 2026-09-15.
- **2026-09-23 continuity repair:** Ron's exact previously shared Güz timetable is recovered. Monday 11:00–13:00 online, Tuesday 12:00–17:00 on-site, Thursday 11:00–14:00 on-site, Friday 09:00–12:00 on-site and Saturday 11:00–12:00 online all overlap the current Mon–Sat 07:30–18:00 job; Sunday has online classes 10:00–11:00 and 12:00–14:00, Wednesday none shown. Therefore regular full attendance and the current job are structurally incompatible as scheduled. Anecdotes about rare attendance preserving study/residence remain **UNVERIFIED** and must not be treated as policy.
- Current Topkapı regulation: when attendance is required by the course/instructor, minimum is **70% theoretical / 80% practical**; the 2-year associate programme has a **4-year maximum academic duration**. That maximum does not itself guarantee student-residence renewal.
- Student residence can be refused/cancelled/not renewed if its conditions cease or there is evidence studies may not continue. Preserving real student status/eligibility is therefore a hard constraint until another lawful status is secured.
- Ron has already used about **two academic years of Turkish-language preparation** across Üsküdar + Topkapı. Official evidence supports treating the ordinary **Türkçe-hazırlık maximum as exhausted for planning purposes**; do not rely on another routine preparation year after transfer.
- This does **not** automatically block a future university change: Ron already has **C1 Turkish**. A Turkish-medium transfer/new admission may avoid preparation entirely if the target institution accepts his C1 evidence; exact acceptance is institution-specific and must be checked live.
- **2026-09-20 route map, not a chosen career:** Germany/Ausbildung is one serious route family under comparison; Turkish student/work-permit stabilization and other lawful employer-sponsored routes remain alternatives. Do not label any Ausbildung occupation or industry as Ron's selected endpoint.
- Turkish official guidance confirms associate/undergraduate foreign students may work part-time after completing the first year with a work permit, and a valid work permit generally counts as a residence permit; actual employer eligibility/willingness and approval remain UNKNOWN.
- Germany is an instrument, not a terminal end. **No profession is selected**; FISI, data/process, digitalization, e-commerce and other roles are candidate means only and must compete against other routes on total value and autonomy.
- Ron's exact citizenship/nationality and secondary-school credential are not established in the canonical owner; routes whose eligibility depends on them remain conditional rather than inferred.

## 2026-09-20 conversation handoff

- **RON DECISION / TOPIC SWITCH:** pause the current life-strategy/mobility thread and continue in a new chat, likely with **nutrition** as the next focus.
- The strategy thread is **PAUSED, NOT CLOSED**. The weekly Topkapı timetable is now recovered and the schedule conflict with work is established. When resumed, the next evidence-gathering step is the real **course-level attendance/devamsızlık rules or records** and whether a selected-course/exam strategy can preserve the desired academic/legal option without pretending regular full attendance fits the job.
- **ASSISTANT WORKING CHOICE, NOT RON DECISION:** meanwhile preserve current options; do not infer that Ron chose to quit work, leave Topkapı, select Ausbildung, select Germany, or select any profession.
- Nutrition continuation should start from `domains/nutrition.md` and refresh mutable execution/prices/current body/training context only when they materially matter; do not re-research already closed micronutrient work unless new evidence conflicts with it.

## Active work/project pointers
- E-commerce / marketplaces -> `domains/ecommerce.md`; live platforms own orders/stock/price/listing state.
- System / real-life RPG -> `skills/system-controller.md` + `projects/lifeup-system.md` -> Neon/PostgreSQL `system_events` for mutable derived RPG state. ChatGPT is the intended interactive controller; LifeUp is retired/rollback-only. **Do not duplicate current ledger counts, active quest state or exact deployed release here**; refresh `projects/lifeup-system.md` and Neon whenever current System state matters.
- Trendyol Tampermonkey print/order automation -> `projects/trendyol-print-automation.md`; live installed script is exact mutable owner when inspectable.
- Last War (external game) -> `skills/last-war.md` + `projects/last-war.md`; exact user contract/checkpoints remain in TickTick task `6ae4df4e8f0847e165baa705` (project `6ad83dfa8f086e43495bde94`), while current counters/resources/queues/events/defense and action results are owned only by fresh A55 UI via Oracle Phoenix Admin. Separate from the internal Ron System/LifeUp/Neon; no game-state mirror is maintained here.

## Live owners / integration surfaces
See `references/integrations.md`.
- TickTick: tasks/reminders.
- Google Calendar: events/availability.
- Cronometer: nutrition diary/log/targets.
- Liftosaur: training state when accessible.
- Neon/PostgreSQL `system_events`: mutable derived RPG state for the System; ChatGPT controls interaction through the shared action gate; never overrides stronger real-world owners.
- LifeUp Cloud/official MCP/Tailscale: **legacy/retired System integration only** unless Ron explicitly reopens it as a target architecture decision.
- GitHub: Ron OS/code/current project files.
- Other derived surfaces do not override upstream owners.
- Trendyol Marketplace has no installed direct connector; official Marketplace API remains a possible capability route. Never store credentials in GitHub/public surfaces.
- Scheduled automations depending on Ron OS must bootstrap from GitHub owners.

Historical 2026-08-29 live-system build/scaffolding assertions are no longer runtime state. Their useful operational rules are owned by `PROTOCOL.md`, `references/integrations.md`, domain/project owners and live sources; incident/provenance remains recoverable in Git history and `history/2026-09-13-current-system-dedup.md`.

## Open residue
- **GitHub branch hygiene OPEN:** historical non-main candidate/eval/continuity refs remain. The connected GitHub tool exposes no branch-delete action; the available browser profile has no recorded GitHub sign-in. Do not force-repoint refs until unique unmerged history is verified; cleanup requires an authenticated delete-capable GitHub path.
- **2026-10-04 automation routing repair:** historical checkpoint: then-active `Ночной аудит архитектуры`, `Еженедельный личный ретро` and `Ежедневный рычаг` now start from current `BOOTSTRAP.md` and follow its conditional routing instead of hard-requiring `CURRENT.md`; automation read-back confirmed.
- **2026-10-13 automation status correction (live read-back):** `Полезный рычаг` is enabled and consolidates the daily opportunity/heuristic scope; `Ежедневный рычаг` is disabled. This supersedes its enabled status in the 2026-10-04 checkpoint. Live automation definitions own current state; configuration read-back does not establish useful post-change output.
- Native-memory physical hygiene is non-blocking and not fully proven.
- Physical cleanup of the stale personal XMind `map-anatomy.md` remains capability-bound; canonical behavior is guarded meanwhile.
- Liftosaur exact live state remains capability-bound.
- Residence renewal approval and planned **2027-07-27** validity endpoint are established; only exact card production/PTT delivery/physical receipt remains open.
- Ron System-specific OPEN work is owned only by `projects/lifeup-system.md`; do not duplicate its mutable quest/ledger/release state here.

## Capture rule
Future substantial changes: write only to the proper owner/live source, read back, and update this file only when cross-domain/project continuation materially changed. Historical incident detail belongs in Git history/regression evidence, not this runtime index.


## 2026-09-30 System Neon idle-automation checkpoint
- Historical 2026-09-30 incident (availability superseded by the 2026-10-01 live recovery below): Neon was temporarily quota-blocked: direct `SELECT 1` returned HTTP 402 `quota exceeded`; no evidence of data loss. Current consumption period ends 2026-10-01T00:00:00Z.
- End-to-end audit identified five 30-second server database loops plus a visible-PWA 30-second snapshot poll as a concrete scale-to-zero defect. PR #110 candidate replaces them with event/timer-driven scheduling: exact known time boundaries, persisted push retry timing, API/direct-controller handoff, 12-hour sparse reconciliation, and exponential failure backoff capped at 6 hours. PWA idle snapshot polling is removed.
- Candidate head `5e99147f9cc4d0bdd6179792698c096bf52d4f6d` passed lifeup, continuity, PWA and cloud CI. Production/runtime closure remains OPEN only for post-merge live read-back after Neon quota availability returns; do not claim the live deployment fixed before that evidence exists.
