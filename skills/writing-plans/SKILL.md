---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

Write comprehensive implementation plans assuming the engineer has zero context for our codebase and questionable taste. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about our toolset or problem domain. Assume they don't know good test design very well.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Context:** If working in an isolated worktree, it should have been created via the `superpowers:using-git-worktrees` skill at execution time.

**Save plans to:** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`
- (User preferences for plan location override this default)

## Scope Check

If the spec covers multiple independent subsystems, it should have been broken into sub-project specs during brainstorming. If it wasn't, suggest breaking this into separate plans — one per subsystem. Each plan should produce working, testable software on its own.

## File Structure

Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- You reason best about code you can hold in context at once, and your edits are more reliable when files are focused. Prefer smaller, focused files over large ones that do too much.
- Files that change together should live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns. If the codebase uses large files, don't unilaterally restructure - but if a file you're modifying has grown unwieldy, including a split in the plan is reasonable.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Task Right-Sizing

A task is the smallest unit that carries its own test cycle and is worth a
fresh reviewer's gate. When drawing task boundaries: fold setup,
configuration, scaffolding, and documentation steps into the task whose
deliverable needs them; split only where a reviewer could meaningfully
reject one task while approving its neighbor. Each task ends with an
independently testable deliverable.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**
- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step
- "Run the tests and make sure they pass" - step
- "Commit" - step

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Spec:** [path to the spec/design doc this plan implements — the plan
argues from the spec, so the spec travels with it; executors read both]

## Global Constraints

[The spec's project-wide requirements — version floors, dependency limits,
naming and copy rules, platform requirements — one line each, with exact
values copied verbatim from the spec. Every task's requirements implicitly
include this section.]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Interfaces:**
- Consumes: [what this task uses from earlier tasks — exact signatures]
- Produces: [what later tasks rely on — exact function names, parameter
  and return types. A task's implementer sees only their own task; this
  block is how they learn the names and types neighboring tasks use.]

- [ ] **Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## No Placeholders

Every step must contain the actual content an engineer needs. These are **plan failures** — never write them:
- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "add validation" / "handle edge cases"
- "Write tests for the above" (without actual test code)
- "Similar to Task N" (repeat the code — the engineer may be reading tasks out of order)
- Steps that describe what to do without showing how (code blocks required for code steps)
- References to types, functions, or methods not defined in any task

## Snippets Are Quotes, Not Recollections

The "No Placeholders" rule forces real code into every step. That same rule
makes every snippet look authoritative to the engineer executing it — they
transcribe it verbatim, so any detail you invented becomes real code.

**Before writing a snippet that reproduces, modifies, or calls existing code,
open the file and copy from it.** Cite `file:line` beside the snippet so the
executor can diff your quote against the source.

If you did not open the file, do not write code for it. Write prose
describing the change instead. Prose signals "verify this"; a code block
signals "transcribe this."

Invented details cost real plans:

| What was invented | What it cost |
|---|---|
| A dialog title recalled as `Sobre` when the source said `Sobre você` | Test asserted a string that does not exist |
| A snippet of an existing component that silently dropped its `className` prop | Visual regression the plan never asked for |
| `.length` on a value that was already grouped, not a row list | Preserved the exact bug the plan existed to fix |
| "Create `foo.test.ts`" for a file that already held 14 tests | Near-overwrite of existing coverage |

Two checks a snippet cannot show you, so make them explicitly:
- **Does the file already exist?** Write "extend" or "create" from what you
  found, never from what you assume.
- **What encloses the code you are adding?** A control that must not descend
  from an `<a>`, a hook that must not run in a loop, a write that must stay
  inside an existing transaction. The enclosing context is invisible in a
  snippet and is exactly where framework-level violations hide.

## Tests You Specify Must Be Able to Fail

You write the implementation snippet and its test in the same sitting, from
the same mental model. That makes the test agree with the snippet rather
than constrain the behavior — it passes by construction, and it passes just
as happily against a broken implementation.

**For every test you specify, name the one-line change to the implementation
that makes it fail.** Put it in the plan, beside the test. If you cannot name
one, the test asserts nothing — rewrite it until you can.

Test-shaped text that cannot fail is worse than no test: it consumes a review
seat and reports success.

| Plan-written test | Why it could not fail |
|---|---|
| Assertion wrapped in `if (entry) { ... }` | Deleting the query's `WHERE` left `entry` undefined and skipped the assert |
| Four tests over a two-colour status dot | Swapping the two colours passed all four |
| A `vi.fn()` referenced inside a hoisted `vi.mock` | Threw `ReferenceError` — the test never ran |
| `expect(url).toContain('/dashboard')` | An absolute URL to the wrong origin contains it too |

**Glue needs per-field tests.** A function that copies N fields from one shape
to another — a mapper, an input assembly, a props pass-through — is where
field-level mistakes hide, because the compiler cannot see them: if two
fields are both `string | null`, swapping them typechecks. Specify one case
per field, or one case that fails when two same-typed fields are swapped.
Step lists that stop at the component and never test the mapper feeding it
lose this coverage silently.

## Match Verification to Where the Truth Lives

`Expected: PASS` proves the code runs. It does not prove the code is right,
and for some claims the tier you chose cannot prove it at all.

| The claim | Where the truth lives |
|---|---|
| Markup nests validly; the page hydrates | A real browser — its parser rewrites invalid nesting, so jsdom agrees with you and the browser does not |
| A screen reader announces the control | The accessibility tree — a query matching an `aria-label` attribute passes even when the element cannot take an accessible name |
| A redirect, cookie, or `Location` header is correct | An end-to-end run against a served app — unit tests see the value your code built, not the one the client receives |

When a task changes rendered markup or a network boundary, name the existing
E2E specs it could break and require they run — not only the unit suite that
will stay green through the breakage.

## Self-Review

After writing the complete plan, look at the spec with fresh eyes and check the plan against it. This is a checklist you run yourself — not a subagent dispatch.

**1. Spec coverage:** Skim each section/requirement in the spec. Can you point to a task that implements it? List any gaps.

**2. Placeholder scan:** Search your plan for red flags — any of the patterns from the "No Placeholders" section above. Fix them.

**3. Type consistency:** Do the types, method signatures, and property names you used in later tasks match what you defined in earlier tasks? A function called `clearLayers()` in Task 3 but `clearFullLayers()` in Task 7 is a bug.

**4. Snippet provenance:** For each code block that reproduces, modifies, or calls existing code, can you name the file you opened to write it? Any block you cannot trace to a file you actually read becomes prose describing the change.

**5. Falsification:** For each test you specified, name the one-line change to the implementation that makes it fail. Any test you cannot break that way is decorative — rewrite it until you can.

If you find issues, fix them inline. No need to re-review — just fix and move on. If you find a spec requirement with no task, add the task.

## Execution Handoff

After saving the plan, offer execution choice:

**"Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?"**

**If Subagent-Driven chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:subagent-driven-development
- Fresh subagent per task + two-stage review

**If Inline Execution chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:executing-plans
- Batch execution with checkpoints for review
