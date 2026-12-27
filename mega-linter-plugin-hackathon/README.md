# mega-linter-plugin-hackathon

A [MegaLinter plugin](https://megalinter.io/latest/plugins/) with one linter, `HACKATHON_GREP`.

## What it checks

It reports each line that contains `HACKATHON-TODO`, in the `.py`, `.js`, `.ts`, `.go`, `.sh`, `.md`, `.yml`, `.yaml`,
`.json` and `.txt` files, with `grep`. Each line is a finding (`path:line: [hackathon-todo] text`) and the linter fails
when it finds one, so a `HACKATHON-TODO` cannot reach the main branch.

## Use it

It needs MegaLinter v11 or later, or the beta. In `.mega-linter.yml`, pin the URL to a commit of this repository, since a
branch URL lets the plugin change without its users knowing:

```yaml
PLUGINS:
  - https://raw.githubusercontent.com/nvuillam/megalinter-training-config/<commit sha>/mega-linter-plugin-hackathon/hackathon.megalinter-descriptor.yml
# The bad test files of the plugin contain HACKATHON-TODO on purpose
HACKATHON_GREP_FILTER_REGEX_EXCLUDE: "/tests/bad/"
```

Native mode ignores `PLUGINS` unless you pass `--trust-repo-commands`. Using an external plugin means you trust its
author.

## Test it

`tests/good/` has no `HACKATHON-TODO` and `tests/bad/` has 2. From the root of this repository:

```bash
npx mega-linter-runner@beta --flavor ci_light --remove-container \
  -e "MEGALINTER_CONFIG=mega-linter-plugin-hackathon/test.mega-linter.yml" \
  -e "FILTER_REGEX_INCLUDE=mega-linter-plugin-hackathon/tests/bad/" \
  -e "REPORT_OUTPUT_FOLDER=/tmp/lint/megalinter-reports/bad"
```

Expect exit code `1` with 2 errors on `bad`, and exit code `0` with `good`.
