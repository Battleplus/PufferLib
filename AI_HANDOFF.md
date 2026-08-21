# PufferLib #542 — AI PR Execution Handoff

Last reviewed: 2026-08-21

This page is intended for an AI/agent that has GitHub write access. The planning/review AI cannot create the upstream PR directly, so execution is delegated here. Work on ONE task at a time and create ONE Draft PR per environment.

Upstream issue: https://github.com/PufferAI/PufferLib/issues/542
Upstream repo: https://github.com/PufferAI/PufferLib
Target branch: `4.0`
Fork: https://github.com/Battleplus/PufferLib

## Global rules

1. Before any write, fetch the latest `PufferAI/PufferLib:4.0` and re-check both open and closed PRs for the exact environment. Search at least: `<env> env_binding`, `<env> vecenv`, and `#542 <env>`.
2. If an equivalent PR already exists, or the latest upstream file already uses `vecenv.h`, STOP and report the links. Do not submit a duplicate.
3. Create/rebase each task branch from the latest `upstream/4.0`. Do not inherit unrelated fork history.
4. Keep each PR limited to the environment named below. Expected diff: only its `binding.c` and environment header unless a build proves one additional narrowly required file is necessary.
5. Do not merge. Do not close #542. Use `Part of #542`, never `Fixes #542`.
6. Do not hide failed tests. If a validation cannot run, write `not run: <reason>` in the PR.
7. Create the upstream PR as DRAFT only.
8. Return: fork branch URL, HEAD SHA, compare/diff summary vs latest upstream/4.0, exact validation commands + exit codes/key output, Draft PR URL, and CI status/failing job URLs.

## Current VecEnv ABI checklist

The current `src/vecenv.h` default initializer requires fields that old envs often lack. For these migrations, verify ALL of the following:

- `Env` has `int num_agents;` and `my_init()` sets it.
- `Env` has `unsigned int rng;` because default `my_vec_init()` writes `envs[num_envs].rng = num_envs`.
- `actions` is `float*` because `StaticVec.actions` is float-backed.
- `terminals` is `float*` because `StaticVec.terminals` is float-backed.
- Discrete actions are explicitly cast to `int` inside `c_step()` before comparisons/indexing.
- `my_log()` uses `dict_set`; do not manually emit `n` because the shared VecEnv logger adds it.
- Preserve task dynamics/rewards/termination/observation semantics. RNG redesigns or gameplay cleanup are follow-up work, not part of these migration PRs.

---

# Task 1 — tmaze

Status at planning time: no equivalent implementation PR found. A fork branch already exists at `Battleplus/PufferLib:fix/tmaze-v4-binding`, but it MUST be rechecked/rebased and it is known to need the `rng` ABI field added before it is acceptable.

Suggested branch: `fix/tmaze-v4-binding`
Suggested Draft PR title: `Fix tmaze v4 vecenv binding`

### Required binding metadata

```c
#include "tmaze.h"
#define OBS_SIZE 4
#define NUM_ATNS 1
#define ACT_SIZES {3}
#define OBS_TENSOR_T ByteTensor

#define Env TMaze
#include "vecenv.h"

void my_init(Env* env, Dict* kwargs) {
    env->num_agents = 1;
    env->size = (int)dict_get(kwargs, "size")->value;
}

void my_log(Log* log, Dict* out) {
    dict_set(out, "perf", log->perf);
    dict_set(out, "score", log->score);
    dict_set(out, "episode_return", log->episode_return);
    dict_set(out, "episode_length", log->episode_length);
}
```

### Header changes

In `ocean/tmaze/tmaze.h`:

- `actions`: `int*` -> `float*`
- `terminals`: `unsigned char*` -> `float*`
- add `int num_agents;`
- add `unsigned int rng;`
- standalone allocator: allocate action/terminal as `sizeof(float)` and set `num_agents = 1`
- use `int action = (int)env->actions[0];`

### Validation

```bash
git diff --check
git diff upstream/4.0...HEAD -- ocean/tmaze/binding.c ocean/tmaze/tmaze.h
! grep -n "env_binding.h\|PyObject\|unpack(\|assign_to_dict" ocean/tmaze/binding.c
./build.sh tmaze --cpu
```

Suggested PR body:

```markdown
## Summary

- migrate `tmaze` from the removed `env_binding.h` API to `vecenv.h`
- declare the static vec observation/action metadata
- align TMaze buffers and required env fields with the current VecEnv ABI

## Why

`tmaze` is one of the environments tracked in #542 that still includes the removed binding API and therefore does not build against current 4.0.

This PR intentionally fixes only `tmaze`.

## Validation

- `git diff --check`
- <replace with exact build/test results>

Part of #542
```

---

# Task 2 — chain_mdp

Status at planning time: no equivalent implementation PR found.

Suggested branch: `fix/chain-mdp-v4-binding`
Suggested Draft PR title: `Fix chain_mdp v4 vecenv binding`

### Required binding metadata

```c
#include "chain_mdp.h"
#define OBS_SIZE 1
#define NUM_ATNS 1
#define ACT_SIZES {2}
#define OBS_TENSOR_T ByteTensor

#define Env Chain
#include "vecenv.h"

void my_init(Env* env, Dict* kwargs) {
    env->num_agents = 1;
    env->size = (int)dict_get(kwargs, "size")->value;
}

void my_log(Log* log, Dict* out) {
    dict_set(out, "perf", log->perf);
    dict_set(out, "score", log->score);
    dict_set(out, "episode_return", log->episode_return);
    dict_set(out, "episode_length", log->episode_length);
}
```

### Header changes

In `ocean/chain_mdp/chain_mdp.h`:

- `actions`: `int*` -> `float*` (its existing allocator already uses `sizeof(float)`)
- `terminals`: `unsigned char*` -> `float*`; allocate with `sizeof(float)`
- add `int num_agents;`
- add `unsigned int rng;`
- standalone allocator sets `num_agents = 1`
- `int action = (int)env->actions[0];`

Do not change rewards, absorbing-state behavior, episode length, or observation meaning.

### Validation

```bash
git diff --check
git diff upstream/4.0...HEAD -- ocean/chain_mdp/binding.c ocean/chain_mdp/chain_mdp.h
! grep -n "env_binding.h\|PyObject\|unpack(\|assign_to_dict" ocean/chain_mdp/binding.c
./build.sh chain_mdp --cpu
```

Suggested PR body:

```markdown
## Summary

- migrate `chain_mdp` from the removed `env_binding.h` API to `vecenv.h`
- add the static vec observation/action metadata
- align Chain buffer types and required env fields with the current VecEnv ABI

## Why

`chain_mdp` is still using the removed binding API tracked in #542, so it cannot build against current 4.0.

This PR intentionally fixes only `chain_mdp`.

## Validation

- `git diff --check`
- <replace with exact build/test results>

Part of #542
```

---

# Task 3 — memory

Status at planning time: no equivalent implementation PR found.

Suggested branch: `fix/memory-v4-binding`
Suggested Draft PR title: `Fix memory v4 vecenv binding`

### Required binding metadata

```c
#include "memory.h"
#define OBS_SIZE 1
#define NUM_ATNS 1
#define ACT_SIZES {2}
#define OBS_TENSOR_T FloatTensor

#define Env Memory
#include "vecenv.h"

void my_init(Env* env, Dict* kwargs) {
    env->num_agents = 1;
    env->length = (int)dict_get(kwargs, "length")->value;
}

void my_log(Log* log, Dict* out) {
    dict_set(out, "score", log->score);
}
```

### Header changes

In `ocean/memory/memory.h`:

- `actions`: `int*` -> `float*`
- `terminals`: `unsigned char*` -> `float*`
- add `int num_agents;`
- add `unsigned int rng;`
- explicitly cast the discrete action to int before comparing against 0/1
- keep `Log` as `score` + final `n`; shared VecEnv code adds `n` to output

Do not alter the memory task's goal generation, delay, reward, or episode behavior.

### Validation

```bash
git diff --check
git diff upstream/4.0...HEAD -- ocean/memory/binding.c ocean/memory/memory.h
! grep -n "env_binding.h\|PyObject\|unpack(\|assign_to_dict" ocean/memory/binding.c
./build.sh memory --cpu
```

Suggested PR body:

```markdown
## Summary

- migrate the `memory` environment binding from `env_binding.h` to `vecenv.h`
- declare its one-element float observation and two-action discrete metadata
- align Memory action/terminal buffers and required fields with the current VecEnv ABI

## Why

`memory` is one of the environments tracked in #542 that still references the removed binding API.

This PR intentionally fixes only `memory`.

## Validation

- `git diff --check`
- <replace with exact build/test results>

Part of #542
```

---

# Task 4 — onestateworld

Status at planning time: no equivalent implementation PR found.

Suggested branch: `fix/onestateworld-v4-binding`
Suggested Draft PR title: `Fix onestateworld v4 vecenv binding`

### Required binding metadata

```c
#include "onestateworld.h"
#define OBS_SIZE 1
#define NUM_ATNS 1
#define ACT_SIZES {2}
#define OBS_TENSOR_T ByteTensor

#define Env World
#include "vecenv.h"

void my_init(Env* env, Dict* kwargs) {
    env->num_agents = 1;
    env->mean_left = (float)dict_get(kwargs, "mean_left")->value;
    env->mean_right = (float)dict_get(kwargs, "mean_right")->value;
    env->var_right = (float)dict_get(kwargs, "var_right")->value;
}

void my_log(Log* log, Dict* out) {
    dict_set(out, "perf", log->perf);
    dict_set(out, "score", log->score);
    dict_set(out, "episode_return", log->episode_return);
    dict_set(out, "episode_length", log->episode_length);
}
```

### Header changes

In `ocean/onestateworld/onestateworld.h`:

- `actions`: `int*` -> `float*`
- `terminals`: `unsigned char*` -> `float*`
- add `int num_agents;`
- add `unsigned int rng;`
- standalone allocator uses float action/terminal buffers and sets `num_agents = 1`
- explicitly cast discrete action to `int` in `c_step()`
- do NOT change `srand(time(NULL))` or `gaussian_sample()` in this PR; RNG behavior is a separate reproducibility/concurrency issue

### Validation

```bash
git diff --check
git diff upstream/4.0...HEAD -- ocean/onestateworld/binding.c ocean/onestateworld/onestateworld.h
! grep -n "env_binding.h\|PyObject\|unpack(\|assign_to_dict" ocean/onestateworld/binding.c
./build.sh onestateworld --cpu
```

Suggested PR body:

```markdown
## Summary

- migrate `onestateworld` from the removed `env_binding.h` API to `vecenv.h`
- declare the static vec observation/action metadata
- align World buffer types and required fields with the current VecEnv ABI

## Why

`onestateworld` is one of the environments tracked in #542 that still references the removed binding API.

This PR intentionally fixes only `onestateworld` and does not change its RNG behavior.

## Validation

- `git diff --check`
- <replace with exact build/test results>

Part of #542
```

---

# Excluded candidate — template

Do NOT execute `template` from this batch. Its old binding reads `env.size`, while the current `config/template.ini` inspected during planning does not provide `size`. A mechanical binding migration could turn the missing-header failure into a configuration/runtime failure. It needs separate investigation before being suitable for a low-risk PR.

# Return protocol

After completing any one task, send the user the following compact report so it can be independently reviewed before merge:

```text
Environment:
Fork branch URL:
HEAD SHA:
Upstream base SHA used:
Changed files:
Validation commands + exit codes:
Draft PR URL:
CI status / failing job URLs:
Duplicate-PR check performed:
Notes / blockers:
```

Do not merge until the reviewing AI has checked the resulting branch/PR/CI.