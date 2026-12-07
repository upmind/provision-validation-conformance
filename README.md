# Validation conformance cases

[![Packagist version](https://img.shields.io/packagist/v/upmind/provision-validation-conformance?label=packagist)](https://packagist.org/packages/upmind/provision-validation-conformance)
[![npm version](https://img.shields.io/npm/v/@upmind-automation/provision-validation-conformance?label=npm)](https://www.npmjs.com/package/@upmind-automation/provision-validation-conformance)

This package defines the expected behaviour of every validation rule that
[`upmind/provision-provider-base`](https://github.com/upmind/provision-provider-base)
data sets can use. Every validator implementation must pass every case.

The expected results are the results of the Laravel validator, which
`upmind/provision-provider-base` uses. The cases follow Laravel 13.45. A case
that looks wrong can be Laravel behaviour: e.g. `before` passes for a value
which is not a date.

The package contains data, a schema and checks. It contains no validator code.
Each consumer keeps its own runner.

`rules.json` lists the supported rules. Each supported rule has one case file,
`validation/<rule>.json`.
`messages/en.json` has an English message for each error code.

## Install

```sh
composer require --dev upmind/provision-validation-conformance
npm install --save-dev @upmind-automation/provision-validation-conformance
```

Both packages have the same content and the same version.

## Case file format

`schema.json` is the JSON Schema of a case file.

```json
{
  "rule": "max",
  "cases": [
    {
      "name": "string at the maximum length",
      "rules": { "value": ["string", "max:3"] },
      "data": { "value": "abc" },
      "valid": true
    },
    {
      "name": "string over the maximum length",
      "rules": { "value": ["string", "max:3"] },
      "data": { "value": "abcd" },
      "valid": false,
      "error_codes": { "value": ["max.string"] }
    }
  ]
}
```

- `rule`: the canonical rule name. It is the same as the file name.
- `name`: the case name. It is unique in the file. `rule` and `name` together
  identify the case.
- `rules`: the rules of each field. Each value is a list of rule strings.
  Field names can use dot notation and `*` wildcards.
- `data`: the input data. A field that is not in `data` is missing.
- `valid`: whether the data passes all rules.
- `error_codes`: for invalid cases only. The error codes, per field. The order is
  not significant. See [Error codes](#error-codes).

## Supported rules

`rules.json` is the list of rules that data sets can use:

- `rules`: the canonical names of the supported rules. Each rule needs only
  the input data. No rule reads a database, the authenticated user or
  uploaded files.
- `aliases`: other names of supported rules.

Validators must reject every rule which is not in the list.

## Error codes

A validator reports one error code for each rule that fails. A field has each
code once. An application can map a code to a message, whichever validator
reports it.

`error_codes` in `rules.json` lists every code.

- The code of most rules is the canonical rule name, e.g. `required`.
- The code of a size rule is `rule.variant`. The size rules are `between`,
  `gt`, `gte`, `lt`, `lte`, `max`, `min` and `size`. The variants are
  `numeric`, `array` and `string`.
- The other rules of the field give the variant. Use the first line that
  applies:
  1. `numeric`: the field has `numeric`, `integer` or `decimal`.
  2. `numeric`: the field has `gt`, `gte`, `lt` or `lte`, and the value is a
     number or a numeric string. These four rules compare such a value as a
     number.
  3. `array`: the field has `array` or `list`.
  4. `string`: all other fields.
- The value gives the variant in line 2 only. `min:3` with the value
  `[1, 2]` and no `array` rule has the code `min.string`.
- Some rules have no code, because they never fail, e.g. `nullable` and
  `exclude_if`.

The rule name of a code is the part before the `.`.

## Messages

`messages/en.json` has one English message for each error code. Use it as it
is, or as the source for translations.

```json
{
  "required": "This field is required.",
  "min.string": "Must be {min} or more characters."
}
```

- A message does not name the field. Show it next to the field.
- A placeholder is a name in braces, e.g. `{min}`. This is the simple argument
  syntax of ICU MessageFormat.
- A placeholder is always a number: the numeric value of a parameter of the
  rule. For `min:3`, `{min}` is `3`.
- The messages are not part of the conformance cases. A validator can use
  other text.

| Codes | Placeholders | Rule parameters |
| --- | --- | --- |
| `between.*`, `digits_between` | `{min}`, `{max}` | first, second |
| `min.*`, `min_digits` | `{min}` | first |
| `max.*`, `max_digits` | `{max}` | first |
| `size.*` | `{size}` | first |
| `digits` | `{digits}` | first |
| `multiple_of` | `{value}` | first |
| `step` | `{step}` | first |

All other messages have no placeholder.

To add a language, add `messages/<language>.json` with the same keys and the
same placeholders.

## Rule names

A rule string is `name` or `name:parameters`. The canonical name is snake case.
Validators must accept the canonical names and the aliases in `rules.json`.
Cases use these names only. A validator can reject every other spelling, e.g.
`alpha-dash`.

## Determinism

- Cases do not depend on the current date, the network, a database or files.
- Date cases use fixed dates. Date rules also accept relative dates such as
  `today`. Cases do not use them.
- `regex` patterns use PCRE syntax.
- `email` with the `dns` parameter does a DNS lookup. Cases do not use it.
- `country_code` and `international_phone` depend on ISO 3166 and phone number
  metadata. `timezone` depends on the time zone database. Cases use stable
  values.

## Write a runner

Read every `validation/*.json` file from the installed package:

- Composer: `vendor/upmind/provision-validation-conformance/validation`
- npm: `node_modules/@upmind-automation/provision-validation-conformance/validation`

For each case:

1. Validate `data` against `rules`.
2. Get the error codes, per field.
3. The case conforms if the result equals `valid` and the error codes equal
   `error_codes`. Ignore the order. A valid case has no error codes. An error,
   e.g. an exception, does not conform.

Also check that your validator supports every rule in `rules.json` and rejects
every other rule, and that it can report no code which is not in `rules.json`.

## Add or change cases

1. Edit `validation/<rule>.json`. Keep the keys `name`, `rules`, `data`,
   `valid` first, in that order. For a new rule, also add it and its error codes to
   `rules.json`.
2. Run the checks:

   ```sh
   npm ci
   npm test
   ```

3. Add a line to `CHANGELOG.md`.

Do not rename a case without a reason. Runners refer to cases by `rule` and
`name`.

## License

GPL-3.0-only. See [LICENSE](LICENSE).
