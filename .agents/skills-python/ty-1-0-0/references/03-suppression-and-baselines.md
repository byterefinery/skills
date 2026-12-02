# Suppression and Baselines

## Contents

- [ty suppression comments](#ty-suppression-comments)
- [Standard type: ignore comments](#standard-type-ignore-comments)
- [Unused suppression comments](#unused-suppression-comments)
- [no_type_check](#no_type_check)
- [Baselines](#baselines)

## ty suppression comments

Suppress a violation inline with a `# ty: ignore[<rule>]` comment at the end of the line:

```python
a = 10 + "test"  # ty: ignore[unsupported-operator]
```

- Multi-line violations: put the comment on the violation's first or last line.
- Multiple rules on one line: `# ty: ignore[missing-argument, invalid-argument-type]`.
- File-wide suppression: a `# ty: ignore[<rule>]` comment on its own line before any Python code.
- Enumerating rule names is optional but strongly recommended to avoid silencing unrelated errors.

To disable a rule everywhere, set its level to `ignore` under `[tool.ty.rules]` instead of scattering comments.

## Standard type: ignore comments

ty supports the PEP 484 `# type: ignore` comment:

- `# type: ignore` suppresses all ty rule violations on the line.
- `# type: ignore[ty:<rule>]` suppresses only that ty rule. Codes without the `ty:` prefix are ignored by ty, so one comment can serve two checkers:

```python
sum_three_numbers("one", 5, 2)  # type: ignore[arg-type, ty:invalid-argument-type]
```

- Combine with other tools' comments on the same line: `# ty: ignore[invalid-argument-type]  # fmt: skip`.
- Set `analysis.respect-type-ignore-comments = false` to make ty ignore `type: ignore` comments entirely (useful when running ty alongside another checker).

## Unused suppression comments

By default ty warns about unused suppression comments, each with its own rule:

- `unused-ignore-comment` — checks `# ty: ignore` comments.
- `unused-type-ignore-comment` — checks blanket `# type: ignore` comments and `ty:`-prefixed codes (other checkers' codes are not checked).
- `blanket-ignore-comment` (off by default) — flags `# ty: ignore` comments that omit rule names.

`unused-ignore-comment` and `unused-type-ignore-comment` themselves cannot be suppressed by a blanket comment, so a blanket comment cannot silence the warning about itself. To keep an intentionally unused `# ty: ignore` comment, name the meta-rule in it: `# ty: ignore[invalid-assignment, unused-ignore-comment]`.

## no_type_check

`@no_type_check` (from `typing`) suppresses all violations inside a decorated function. Decorating classes is not supported.

```python
from typing import no_type_check

@no_type_check
def main():
    sum_three_numbers(1, 2)  # no missing-argument error
```

## Baselines

Baselines are in preview (ty 0.0.93+; file format may change). A baseline is a JSON file recording existing violations; `ty check` then skips matching violations so only new ones surface. In the editor, baselined violations still appear as hints.

### Create

```shell
ty check --update-baseline --baseline ty-baseline.json
```

### Use

Pass `--baseline ty-baseline.json` or configure it:

```toml
[tool.ty]
baseline = "ty-baseline.json"
```

Commit the baseline so contributors and CI share it. To make GitHub collapse its diff, add `/ty-baseline.json linguist-generated=true` to `.gitattributes`.

### When to update

Update after fixing a violation, after it reappears (e.g. a file rename), or to absorb violations of a newly enabled rule. Run `ty check` first to review new violations, then `ty check --update-baseline`, which adds new entries and removes entries for fixed violations. If ty cannot read the baseline after an upgrade, regenerate it with `--update-baseline`.
