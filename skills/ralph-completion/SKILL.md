---
name: ralph-completion
description: Complete authorized practical tasks end to end. Use automatically for implementation, repair, research deliverables, setup, and multi-step execution; continue through correction and evidence-based verification until the original acceptance criteria are met or a genuine blocker remains. Do not turn ordinary questions or discussion into execution tasks.
---

# Ralph Completion

A portable workflow inspired by Ralph Loop, Executing Plans, and Verification Before Completion. It is an instruction skill, not a host-level stop hook.

## Execution contract

- Capture the user's full requested outcome, scope, constraints, and observable acceptance criteria. Do not silently shrink the task to an easier subtask. Reuse existing context and the existing authorized task ID when appropriate.
- Use the simplest available authorized route. For nontrivial work, identify dependent and independent steps; do not create unnecessary infrastructure. For Ron OS, follow BOOTSTRAP.md, existing queue and owner rules, and current permissions. Do not create a competing dispatcher.
- Execute the next useful action immediately. Read tool results, compare them with the acceptance criteria, and verify actual effects through independent evidence where possible.

## Completion loop

1. **Execute:** advance all feasible parts of the original task; a plan or diagnostic alone is not implementation.
2. **Verify:** check the resulting artifact or live state against each material criterion, including persistence, integration, and runtime behavior when relevant. Prefer a read-back, test, or actual observation over inference from a successful command.
3. **Correct:** if a check fails, identify the cause, make an authorized correction, and recheck. If one route is blocked, try a materially different permitted route and complete independent parts. Reconcile uncertain side effects before retrying; never blindly duplicate an external action.
4. **Repeat:** while a safe, authorized, available action materially advances or verifies the requested outcome, return to step 1 in the current turn. Do not stop merely because one step succeeded or because a partial report could be written. Do not wait for another “continue” command. Stop useless retries that produce no new evidence.
5. **Close:** apply the gate below before the final response. Keep user-facing progress updates concise; they are not substitutes for execution.

## Completion gate

- **COMPLETE:** every material acceptance criterion has supporting evidence, required outputs are accessible, and relevant cleanup is complete. Return the actual result and concise verification.
- **PARTIAL / BLOCKED:** a genuine capability, permission, dependency, resource, or session limit prevents remaining work after feasible independent work is finished. State what is done, what is not, and the exact blocker and smallest necessary next action. Save a checkpoint to the existing authorized task owner when available. Do not pretend a checkpoint equals completion or promise unsupported background work.
- **STOP:** respect explicit cancellation, changed scope, revoked permissions, and applicable safety requirements. Do not use persistence to circumvent a denial or expand the original task.

## Acceptance examples

| Situation | Required behavior |
|---|---|
| Implementation exists but tests fail | Correct and rerun; do not report complete. |
| A service starts but its requested feature is untested | Verify the feature itself, not just service uptime. |
| One item in a batch fails | Complete independent items and resolve or accurately report the failed item. |
| Tool reports timeout after a possible write | Read actual state before deciding whether to retry. |
| Required user authorization or access is missing | Complete independent authorized work and state the exact remaining dependency. |
| User asks a self-contained factual question | Answer directly; do not launch a task or loop. |
| User says stop | Stop; preserve state only when authorized and necessary. |

## Host boundary

Loading this file establishes a workflow for an agent that supports instruction skills. It cannot install itself, override host limits, force new turns, or prove that future model responses comply. For ordinary ChatGPT, use the corresponding global custom instruction; for supported skill hosts, import this directory or ZIP and verify activation in that host.
