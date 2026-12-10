# Changelog

## Unreleased

- Add the `type` rule. Its parameters are one or more of `string`, `integer`,
  `numeric`, `boolean` and `array`. A value passes if it passes one of these
  rules, e.g. `type:string,integer` accepts a string or an integer.

## 2.0.3

- Remove the rule that a validator must accept `-` in place of `_` in a rule
  name. Remove the eight cases that use such a name, e.g. `alpha-dash`. Cases
  use the canonical names and the aliases of `rules.json` only. The checks
  reject every other name in a case.
- Follow Laravel 13.45. It changed two rules:
  - `not_in` checks each item of an array value, and compares numeric strings
    as numbers. The case `array value` is now invalid.
  - `doesnt_contain` compares each item as a string. The case
    `integer item and string parameter` is now invalid.
- A field has each error code once. Add cases to `integer`, `min` and
  `numeric`.
- Add cases for values which are not strings to `country_code` and
  `international_phone`: `international_phone` reads a string or an integer,
  and `country_code` reads a string. Each other type is invalid.
- Fix the README: a placeholder is the numeric value of a rule parameter.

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
