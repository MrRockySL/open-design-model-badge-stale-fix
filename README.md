# Diagnosing a stale model-badge bug in Open Design's chat UI

A short writeup of how I tracked down [nexu-io/open-design#1410](https://github.com/nexu-io/open-design/issues/1410).

## What was wrong

When using Open Design with an ACP agent (e.g. Devin for Terminal), after selecting a non-default model in the picker:

- The conversation header text correctly showed the selected model (`Devin · claude-opus-4-7-high`)
- The agent itself ran on the selected model (verified via self-report)
- But the model badge under the header stayed on the agent's initial default (`model swe-1-6-fast`) **forever**

A purely visual mismatch — but the badge is what most people glance at to confirm "yes I'm on the right model."

## Why it was broken

The badge is rendered by a `<StatusPill>` driven by "status blocks" the web client builds from a stream of `status` events emitted by the daemon. The block-building loop in `apps/web/src/components/AssistantMessage.tsx` de-duplicated consecutive status events with the same label by **skipping** the new one:

```ts
const last = out[out.length - 1];
if (last && last.kind === "status" && last.label === ev.label) continue;
out.push({ kind: "status", label: ev.label, detail: ev.detail });
```

For model selection, the daemon emits **two** `status: label='model'` events per turn (in `apps/daemon/src/acp.ts`):

| Order | When | Detail |
|---|---|---|
| 1st | after `session/new` returns | agent's initial default (e.g. `swe-1-6-fast`) |
| 2nd | after `session/set_config_option` succeeds | the user-selected model (e.g. `claude-opus-4-7-high`) |

Dedupe kept the first and skipped the second. Badge stuck on the initial default.

## The gotcha

This bug isn't visible on plain `main`. Triggering it requires selecting a non-default model — but PR [#1208](https://github.com/nexu-io/open-design/pull/1208) (the model-picker fix) had to land before any selection beyond "Default" was even possible. So Bug A was structurally invisible until the picker actually worked, and was only filed after #1208 merged.

(Why doesn't the conversation header text show the same staleness? Different code path. `assistantModelDetail()` reads the model from the message's recorded prompt config, not from the `'model'` status events.)

## The fix

One-line change in the dedupe path: instead of skipping, update the existing block's detail.

```ts
const last = out[out.length - 1];
if (last && last.kind === "status" && last.label === ev.label) {
  last.detail = ev.detail;  // most-recent detail wins
  continue;
}
out.push({ kind: "status", label: ev.label, detail: ev.detail });
```

Safe for every other status label that reaches this code path (`'initializing'`, etc.). "Most recent detail wins" beats "first one wins forever" in all cases — a stale label is worse than an updated one.

## Verified

- `pnpm guard` clean
- `AssistantMessage` test suite — 22/22 passing (2 new regression tests added: one for the Bug A scenario, one confirming same-detail dedupe still collapses to a single badge)
- Manually verified in a local build against Devin for Terminal `2026.5.6-4` with #1208 applied — badge now updates to the selected model on every turn

## Links

- Issue: [nexu-io/open-design#1410](https://github.com/nexu-io/open-design/issues/1410)
- PR: [nexu-io/open-design#1413](https://github.com/nexu-io/open-design/pull/1413)
- Related model-picker fix (prerequisite): [#1200](https://github.com/nexu-io/open-design/issues/1200) → [#1208](https://github.com/nexu-io/open-design/pull/1208)
- Related session-lifecycle fix: [#1265](https://github.com/nexu-io/open-design/issues/1265) → [#1286](https://github.com/nexu-io/open-design/pull/1286)
