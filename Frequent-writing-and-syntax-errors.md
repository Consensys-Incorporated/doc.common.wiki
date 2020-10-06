For all Circle CI steps errors, click on the corresponding `Details` link on the checks list.

## Rerun failed jobs

## `ci/circleci: build` job errors

Look at 

This step builds the doc using MkDocs with the `-s` flag. It means that it uses the `strict` mode.
This will fail on error and warnings.
Check the error message and fix.
The best way to reproduce the issues is to run `mkdocs build -s` locally in a virtual environment.

## `ci/circleci: linkchecker` job errors

In Circle CI site, check the artefact `linkchecker.out`, it will display all the broken links including the HTTP code for the error.

- `404`: page doesn't exist anymore. Update the link.
- `429`: site consider that you made too many tests at once. It's being fixed to use a retry system. Look at <https://github.com/tcort/link-check/issues/24> or ask @NicolasMassart for more info about this fix release
- `4xx`: for other 4xx http codes, refer to the [HTTP codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes).
- `5xx`: the web server is experiencing issues. You may rerun the job later.

Example:
`61:[✖] https://consensys.net/quorum/developers → Status: 503`
Means the site was down, the code is `503 Service Unavailable`.

## `ci/circleci: markdownlint` job errors

These are Markdown syntax errors. In Circle CI site, check the artefact `linkchecker.out`
## `ci/circleci: vale` job errors
## `docs/readthedocs.org:[project name here]` job errors