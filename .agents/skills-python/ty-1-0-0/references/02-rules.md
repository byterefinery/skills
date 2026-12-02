# Rules Catalog (ty 1.0.0)

All 163 ty rules with their default severity level. Configure severity in `[tool.ty.rules]` (or `[rules]` in `ty.toml`), per-file in `[[tool.ty.overrides]]`, or on the CLI with `--error`, `--warn`, and `--ignore` (accept a rule name or `all`).

Severities: `ignore` (disabled), `warn`, `error`. By default `ty check` exits 1 on any `warn` or `error` diagnostic; set `terminal.error-on-warning = false` to only fail on `error`.

## Contents

- [Default level error (110 rules)](#default-level-error-110-rules)
- [Default level warn (33 rules)](#default-level-warn-33-rules)
- [Default level ignore (20 rules)](#default-level-ignore-20-rules)

## Error by default (110 rules)

| Rule |
|---|
| `abstract-and-final-method` |
| `abstract-class-instantiation` |
| `abstract-method-call` |
| `abstract-method-in-final-class` |
| `assert-type-unspellable-subtype` |
| `call-to-function-with-unknown-signature` |
| `conflicting-declarations` |
| `conflicting-metaclass` |
| `cyclic-class-definition` |
| `cyclic-type-alias-definition` |
| `disjoint-type-is-narrowing` |
| `duplicate-base` |
| `duplicate-kw-only` |
| `escape-character-in-forward-annotation` |
| `final-on-non-method` |
| `final-without-value` |
| `implicit-string-concatenation-in-annotation` |
| `import-not-found` |
| `incompatible-attribute-override` |
| `incompatible-method-override` |
| `incompatible-mutable-override` |
| `incompatible-property-override` |
| `inconsistent-mro` |
| `inconsistent-overload-decorator` |
| `inconsistent-overload-implementation` |
| `index-out-of-bounds` |
| `instance-layout-conflict` |
| `invalid-argument-type` |
| `invalid-assignment` |
| `invalid-attribute-access` |
| `invalid-await` |
| `invalid-base` |
| `invalid-context-manager` |
| `invalid-dataclass` |
| `invalid-dataclass-field-order` |
| `invalid-dataclass-override` |
| `invalid-dataclass-post-init` |
| `invalid-declaration` |
| `invalid-exception-caught` |
| `invalid-explicit-override` |
| `invalid-explicit-return` |
| `invalid-frozen-dataclass-subclass` |
| `invalid-generator-return-type` |
| `invalid-generic-class` |
| `invalid-generic-enum` |
| `invalid-implicit-return` |
| `invalid-implicit-return-in-function-with-stub-body` |
| `invalid-init-type-variable` |
| `invalid-legacy-type-variable` |
| `invalid-match-pattern` |
| `invalid-metaclass` |
| `invalid-module-getattr-call` |
| `invalid-named-tuple` |
| `invalid-newtype` |
| `invalid-parameter-default` |
| `invalid-paramspec` |
| `invalid-protocol` |
| `invalid-raise` |
| `invalid-super-argument` |
| `invalid-syntax-in-forward-annotation` |
| `invalid-total-ordering` |
| `invalid-type-alias-type` |
| `invalid-type-arguments` |
| `invalid-type-checking-constant` |
| `invalid-type-form` |
| `invalid-type-guard-definition` |
| `invalid-type-variable-bound` |
| `invalid-type-variable-constraints` |
| `invalid-type-variable-default` |
| `invalid-typed-dict-field` |
| `invalid-typed-dict-header` |
| `invalid-typed-dict-key` |
| `invalid-typed-dict-statement` |
| `invalid-yield` |
| `isinstance-against-protocol` |
| `isinstance-against-typed-dict` |
| `lost-keyword-for-regular-parameter` |
| `misplaced-overload-decorator` |
| `missing-argument` |
| `missing-attribute` |
| `missing-module-member` |
| `missing-overload-implementation` |
| `missing-slot` |
| `missing-typed-dict-key` |
| `missing-union-attribute` |
| `no-matching-overload` |
| `non-callable-init-subclass` |
| `non-literal-typed-dict-key` |
| `not-callable` |
| `not-iterable` |
| `not-subscriptable` |
| `override-of-final-method` |
| `override-of-final-variable` |
| `parameter-already-assigned` |
| `positional-only-parameter-as-kwarg` |
| `raw-string-type-annotation` |
| `shadowed-type-variable` |
| `static-assert-error` |
| `subclass-of-final-class` |
| `super-call-in-named-tuple-method` |
| `too-many-positional-arguments` |
| `type-assertion-failure` |
| `unavailable-implicit-super-arguments` |
| `unbound-type-variable` |
| `unknown-argument` |
| `unknown-typed-dict-constructor-key` |
| `unresolved-reference` |
| `unsupported-bool-conversion` |
| `unsupported-operator` |
| `zero-stepsize-in-slice` |

## Warn by default (33 rules)

| Rule |
|---|
| `ambiguous-protocol-member` |
| `deprecated` |
| `experimental-syntax` |
| `ineffective-final` |
| `invalid-enum-member-annotation` |
| `invalid-ignore-comment` |
| `invalid-named-tuple-override` |
| `mismatched-newtype-name` |
| `mismatched-paramspec-name` |
| `mismatched-type-alias-name` |
| `mismatched-typeddict-name` |
| `mismatched-typevar-name` |
| `mismatched-typevartuple-name` |
| `possibly-missing-implicit-call` |
| `possibly-missing-submodule` |
| `pydantic-discarded-extra-argument` |
| `redundant-cast` |
| `redundant-condition` |
| `redundant-final-classvar` |
| `renamed-rule-in-ignore-comment` |
| `single-overload` |
| `subclass-of-dataclass-with-order` |
| `suspicious-type-is-narrowing` |
| `truthiness-test-of-callable` |
| `truthiness-test-of-iterable` |
| `undefined-reveal` |
| `unknown-rule-in-ignore-comment` |
| `unresolved-global` |
| `unsupported-base` |
| `unused-awaitable` |
| `unused-ignore-comment` |
| `unused-type-ignore-comment` |
| `useless-overload-body` |

## Ignore by default (20 rules)

| Rule |
|---|
| `blanket-ignore-comment` |
| `disjoint-cast` |
| `division-by-zero` |
| `dynamic-function-decorator-return` |
| `invalid-legacy-positional-parameter` |
| `mismatched-enum-name` |
| `mismatched-namedtuple-name` |
| `mismatched-sentinel-name` |
| `missing-direct-dependency` |
| `missing-override-decorator` |
| `missing-type-argument` |
| `possibly-missing-attribute` |
| `possibly-missing-import` |
| `possibly-unresolved-reference` |
| `redundant-condition-strict` |
| `truthiness-test-of-none-union` |
| `unsound-assignment` |
| `unsound-return` |
| `unsound-yield` |
| `unsupported-dynamic-base` |

Notes:

- `--error=all` enables every rule at `error` severity (exists but not recommended; enable individual rules instead).
- Rules off by default are usually very opinionated or prone to false positives; enable individually, e.g. `possibly-unresolved-reference = "warn"`.
- Use `ty explain rule <rule>` to describe any rule.
