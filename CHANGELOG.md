# Changelog

## Unreleased

- Add Packagist and npm version badges to the README.

## 2.0.2

- Rename the npm package to `@upmind-automation/provision-validation-conformance`.
  The Composer package and the content do not change.

## 2.0.1

- Fix the README: a field with `gt`, `gte`, `lt` or `lte` and a numeric value
  has the `numeric` variant. The cases of 2.0.0 are correct.
- Add a `gt` case and an `upmind_nested_data_set` case for the variant.

## 2.0.0

- **Breaking:** each invalid case has `error_codes` in place of `failed`. A code is
  the rule name, or `rule.variant` for a size rule, e.g. `min.string`. A
  runner must compare error codes.
- Add `error_codes` to `rules.json`: the 120 error codes.
- Add `messages/en.json`: an English message for each error code.
- Add a `min` case for an array without an `array` rule.

## 1.1.0

- Add `rules.json`: the supported rules and their aliases.
- Add cases for 75 more rules, e.g. `required_unless`, `between`, `after`,
  `uuid` and `distinct`. The package now has 113 case files.

## 1.0.0

First release.

- Validation conformance cases: one file per supported rule, as the shared
  spec for every validator implementation.
- `schema.json`: the JSON Schema of a case file.
- Case file checks, run in CI.
