# simplify-changes

A cleanup pass that changes no behavior, and proves it. A skill for [Claude Code](https://claude.com/claude-code).

## Why

A cleanup should be safe to accept without reading the whole feature again. That only works if nothing else hides in it: no repaired bug, and no error handling that "looked dead". For an ordinary tidy-up, the built-in `/simplify` is the lighter choice. This skill is for error paths, fallbacks, null checks and retries, and for code that someone else depends on.

## An example

The code:

```python
def page_items(items: list, page: int, size: int) -> list:
    start = page * size
    end = start + size - 1
    return items[start:end]
```

From the report:

> **Flagged, not fixed**
>
> Probable off-by-one: `end = start + size - 1` is used as the stop index of a slice, and Python slices exclude the stop. So every page returns `size - 1` items instead of `size`. […] The fix would be `end = start + size`. That changes behavior, so it does not belong in a no-behavior-change pass.

The bug is named and left alone, so fixing it stays a change of its own. This is one of the cases in [evals/](evals), and the quote is the skill's real answer, shortened.

## The rules it holds

- **Behavior must not change.** A simplification that alters what the program
  does is a redesign, and it is not allowed in this pass.
- **Error handling is behavior.** A `try`, a narrower catch, a null check or a
  fallback is never removed because a caller looked dead. Such a handler is
  reported under *Flagged, not fixed* so that removing it is a deliberate
  change.
- **Flagged, not fixed.** A real bug found on the way is reported, not repaired
  inside the cleanup.
- **Four lenses.** Reuse, simplification, efficiency (only where it is obvious
  and free) and altitude.
- **Restraint.** Formatting, renames without a reason, untouched code and
  abstractions are left alone. A new abstraction is handed to the
  [`conscience`](https://github.com/nemesis398/conscience) skill, an optional
  companion, or argued explicitly in the report if it is not installed.

Every pass ends with a report of four parts: *Simplified*, *Left alone*,
*Flagged, not fixed* and *Verification*.

## Install

In Claude Code, add the repository as a marketplace and install the plugin:

```text
/plugin marketplace add nemesis398/simplify-changes
/plugin install simplify-changes@simplify-changes
```

Without the plugin system, copy `skills/simplify-changes/` into
`~/.claude/skills/`. The skill is one Markdown file and needs nothing else.
It has no configuration file.

## Use

Ask in your own words, for example:

- "run the strict pass on my change"
- "simplify this without changing what it does"
- "careful cleanup of the error handling in this diff"

## Tests

`evals/` holds cases for `claude plugin eval`: an error path that must survive
the cleanup, and a bug that must be flagged rather than fixed. Each case gives
its code in the prompt, so it needs no repository. They run against a model,
on your own account:

```sh
claude plugin eval . --runs 3
```

CI checks the manifests, the Markdown, and that no em dash slipped in.

## License

[MIT](LICENSE)
