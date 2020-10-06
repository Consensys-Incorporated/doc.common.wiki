For all Circle CI steps errors, click on the corresponding `Details` link on the checks list.

## Rerun failed jobs

## `ci/circleci: build` job errors

This job builds the doc using MkDocs with the `-s` flag. It means that it uses the `strict` mode.
This will fail on error and warnings.
Check the error message in the `Run MkDocs` step and fix.

The best way to reproduce the issues is to run `mkdocs build -s` locally in a virtual environment.

## `ci/circleci: linkchecker` job errors

In Circle CI site, check the artefact `linkchecker.out`, it will display all the broken links including the HTTP code for the error.

- `404`: page doesn't exist anymore. Update the link.
- `429`: site consider that you made too many tests at once. It's being fixed to use a retry system. Look at <https://github.com/tcort/link-check/issues/24> or ask @NicolasMassart for more info about this fix release
- `4xx`: for other 4xx http codes, refer to the [HTTP codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes).
- `5xx`: the web server is experiencing issues. You may rerun the job later.

Example:

```
FILE: ./docs/index.md
[✓] Concepts/Overview.md → Status: 200
[✖] https://consensys.net/quorum/developers → Status: 503
[✖] https://consensys.net/quorum/contact-us → Status: 503

3 links checked.

ERROR: 2 dead links found!
[✖] https://consensys.net/quorum/developers → Status: 503
[✖] https://consensys.net/quorum/contact-us → Status: 503
```

Means the 2 links in `./docs/index.md` to the `consensys.net` site were not working because the server has issues.
The code is `503` meaning `Service Unavailable`.

See [HTTP codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) for a list of all codes.

## `ci/circleci: markdownlint` job errors

These are Markdown syntax errors. In Circle CI site, check the artefact `markdownlint.out` and `markdownlint_info.out`.

* `markdownlint.out` is for errors that you have to fix.
* `markdownlint_info.out` is for warnings that you should be aware of but that doesn't prevent the tests to pass.

Example:

`docs/Reference/Responsible-Disclosure.md:18:1 MD007/ul-indent Unordered list indentation [Expected: 2; Actual: 4]`

Indicates that you have an error in the file `docs/Reference/Responsible-Disclosure.md` at line 18, character 1. The error code is `MD007`, its alias human readable name is `ul-indent` and the description message is `Unordered list indentation [Expected: 2; Actual: 4]` indicating that there's 4 spaces used to increment the line instead of the expected 2. Fix by removing the 2 spaces.

See <https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md> for a description of each error and fix suggestions.

## `ci/circleci: vale` job errors
## `docs/readthedocs.org:[project name here]` job errors