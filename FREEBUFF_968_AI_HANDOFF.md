# Freebuff #968 — Long-chat memory / switching-lag PR handoff

Last reviewed: 2026-08-21

This document is for an implementation agent with GitHub write access.

## Target

- Upstream: https://github.com/CodebuffAI/freebuff
- Issue: https://github.com/CodebuffAI/freebuff/issues/968 — `Memory heap pressure`
- Related discussion: https://github.com/CodebuffAI/freebuff/discussions/795
- Related symptom issue: https://github.com/CodebuffAI/freebuff/issues/884
- Target branch: `main`
- Main SHA at review time: `f14428eccefab17c407372ac01e8c70b08b1e2c3`

## Status / duplicate check

At review time, no matching PR was found by searches for:

- `968 memory heap chat-messages`
- `chat-messages.json memory`
- `memory heap pressure`
- PRs authored by the discussion author `Necodemuss`

The related discussion contains an Aug 11 follow-up explicitly asking whether a PR had been submitted, with no implementation PR found afterward.

STOP before writing if a new equivalent PR appears or upstream main has since implemented the same fix.

## Problem

Long conversations produce very large persisted chat state. Issue #968 reports a 275 MB `chat-messages.json` and roughly 1.5–2.8 GB heap spikes when loading/saving it. This maps directly to reports that Freebuff becomes increasingly sluggish as conversation/tool history grows.

The public main branch already contains PARTIAL mitigations. Do not reimplement them:

1. `cli/src/utils/run-state-storage.ts`
   - periodic checkpoints are now async/coalesced rather than blocking every snapshot on the render/input tick;
   - `chat-meta` sidecars are written after message saves.
2. `cli/src/utils/chat-history.ts`
   - `/history` prefers `chat-meta` sidecars instead of parsing every transcript when the sidecar is current.
3. `cli/src/components/chat-history-screen.tsx`
   - uses two-phase loading, but currently still loads 25 chats first + 475 in background and can render 100.

Remaining issues on current main:

- `loadMostRecentChatState()` still synchronously `readFileSync` + `JSON.parse`s the full `run-state.json` and full `chat-messages.json` when resuming/switching into a chat.
- Persisted chat state remains effectively unbounded; there is no `MAX_CHAT_MESSAGES_BYTES` / equivalent hard bound in current main.
- Legacy chats without a valid sidecar still fall back to parsing the entire `chat-messages.json` in history listing.
- `/history` still considers up to 500 chats in the background.

## Important product distinction

Issue #968 is labeled `area:desktop`, but its technical report and discussion focus on the legacy/CLI JSON persistence path. Current Freebuff Desktop history uses SQLite (`.freebuff/desktop-v2.db`, threads/messages), as described in issue #941.

Therefore do NOT claim this PR fixes every Desktop tab-switching slowdown unless it is reproduced against the Desktop SQLite/render path. Scope the PR to the persisted CLI/freebuff chat-state path and long-chat history/resume freezes unless profiling proves the same code is shared.

## Recommended PR scope

Prefer a NON-DESTRUCTIVE performance fix. Do not auto-delete user chats as part of the first PR.

### Required goals

1. Bound pathological persisted chat-state growth without corrupting resumability.
2. Avoid repeatedly parsing huge legacy transcripts merely to display `/history` metadata.
3. Add regression tests that prove bounded work/size on synthetic large histories.

### Preferred implementation direction

A. Add bounded persistence for `chat-messages.json` and, if necessary, `run-state.json` in `cli/src/utils/run-state-storage.ts`.

- Preserve the most recent useful messages rather than blindly slicing bytes.
- Preserve enough history for resume correctness; do not remove the current user turn or active tool state.
- Reuse the project's existing persistence serializer (`serializeForPersistence`) rather than introducing a second incompatible JSON serializer.
- If truncation changes semantic history, make the truncation explicit/tested and preserve a summary/historical-memory entry when available.
- Pick caps from evidence/tests; discussion #795 proposed 5 MB chat messages and 2 MB run state with at least 20 recent messages, but treat those as a starting point, not unquestionable constants.

B. Harden history listing for legacy chats.

- Prefer metadata/sidecar reconstruction that does not require full `JSON.parse` of tens/hundreds of MB just to obtain message count and first prompt.
- If a sidecar is missing/stale, consider a bounded scanner or one-time sidecar repair path rather than keeping the full parse fallback on the UI path.
- Keep corrupt/unreadable chats visible as current code does.

C. Consider reducing history-screen background breadth only if benchmarks/tests show material value.

- Current: 25 initial + 475 background; max 100 rendered.
- Discussion #795 proposed 10 + 10 / max 20, but a hard reduction changes search discoverability. Prefer optimizing metadata reads first; only reduce limits with an explicit UX rationale.

### Explicitly OUT OF SCOPE for the first PR

- Automatically deleting all but N chats.
- Changing model context-pruning behavior unrelated to persistence.
- Server/provider latency (e.g. issue #880 / 502 errors).
- Desktop SQLite schema migrations unless the Desktop slowdown is separately reproduced and traced there.
- Broad UI redesign.

## Tests / validation

Add focused tests at minimum:

1. `cli/src/utils/__tests__/run-state-storage.test.ts`
   - synthetic large message history persists under the chosen bound;
   - newest messages and required resume state survive;
   - small normal chats are byte-for-byte/semantically unchanged where practical;
   - cyclic/oversized payload fallback still works.
2. `cli/src/utils/__tests__/chat-history.test.ts`
   - history listing with a valid sidecar does not parse the full message file;
   - legacy/no-sidecar large chat path is bounded/non-blocking according to the new design;
   - corrupt chat remains listed as unreadable.
3. Run relevant existing CLI tests and CLI typecheck/build.

Suggested commands (confirm package scripts first):

```bash
bun test cli/src/utils/__tests__/run-state-storage.test.ts cli/src/utils/__tests__/chat-history.test.ts
bun run --cwd cli typecheck
bun run build:freebuff
```

If a command does not exist on latest main, use the repository's current equivalent and report the exact command/result.

## Benchmark / evidence requested

Before and after the change, create a synthetic large transcript (for example 50–100 MB on disk) and record:

- history-list latency;
- resume/load latency;
- peak RSS/heap if readily measurable;
- resulting persisted file size after one save/checkpoint.

Do not fabricate benchmark numbers. If measurement is unavailable, state that explicitly.

## Branch / PR

If the user does not yet have a fork, fork `CodebuffAI/freebuff` to their GitHub account first.

Suggested branch:

`fix/968-bound-chat-state`

Suggested PR title:

`fix(cli): bound long-chat persistence memory`

Suggested PR body skeleton:

```md
## Summary
- bound pathological persisted chat-state growth for long conversations
- avoid full legacy transcript parsing on the `/history` hot path where possible
- add regression coverage for large histories

## Why
Issue #968 reports `chat-messages.json` growing to hundreds of MB and expanding to multi-GB heap usage during load/save. Current main has already moved periodic checkpoint writes off the render/input tick and added metadata sidecars, but resume still parses full persisted state and legacy history fallback can still parse full transcripts.

## Validation
- <exact tests>
- <typecheck/build>
- <before/after synthetic-history measurements if available>

Fixes #968
```

## Stop conditions

Do not submit if any of these become true before PR creation:

- an equivalent open/merged PR already addresses #968;
- upstream main introduces persisted-state caps / bounded legacy-history parsing equivalent to this plan;
- tests show truncation breaks session resume/tool state and there is no safe preservation strategy;
- the observed user problem is confirmed to be exclusively Desktop SQLite/rendering and unrelated to this code path.

## Return to review AI

Return ALL of:

- fork URL;
- branch URL;
- latest commit SHA;
- upstream Draft PR URL (if created);
- exact diff file list;
- exact test/build results;
- benchmark results or `not measured`;
- any deviations from this plan and why.

Do not merge the PR. Open as Draft first.