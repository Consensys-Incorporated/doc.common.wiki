For all Circle CI steps errors, click on the corresponding `Details` link on the checks list.

## Rerun failed jobs

- Rerun job on Circle CI: requires to be able to login, only for Consensys. [Ask for help if needed](Ask-questions). 
- Try job on your local machine using Circle CI CLI and the [Consensys common building tools scripts](Contributing-to-Documentation#build_tools) 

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

The most frequent Markdown errors on our docs are:

- not trimming end of line spaces -> configure your editor.
- no blank line around list or code blocks or title.
- wrong title level (starting page with `##` instead of `#` or jumping from `#` directly to `###`).
- forgotten code blocks language.
- numbered list marker (they allways have to be `1.` and numbers will increment automatically).
- unordered list markers not being consistent on a page. We don't really care if you use `*` or `-` as soon as you use the same everywhere on a page.
- HTML used when Markdown could do the job. Don't use HTML unless it's a matter of life and death!

## `ci/circleci: vale` job errors

Writing guideline are checked in CI using [Errata Vale](https://docs.errata.ai/vale/about).

Style and guidelines are automatically enforced by rules. All these rules are configured in the [common submodule vale directory](https://github.com/ConsenSys/doc.common/tree/master/build_tools/vale).

It's usually enough to read the error message to understand the required fix, but if needed you can look at the rule directly (YAML files) in the `vale_styles` directory.

Example:

```
docs/Reference/CLI/CLI-Syntax.md
1349:34  error    Did you really mean             Vale.Spelling          
                   'attestions'?                                          
1436:19  warning  'is used' may be passive        write-good.Passive     
                   voice. Use active voice if you                         
                   can.                                                                                                   

✖ 1 error, 1 warnings and 0 suggestions in 1 file.

Exited with code exit status 1
CircleCI received exit code 1
```

This kind of errors mean that you file `docs/Reference/CLI/CLI-Syntax.md`, has one error and one warning about writing style.

The first one is a typo on the word `attestions` that should be `attestations`. The warning is about the use of passive form. Try to avoid passive forms and more generally complex sentences.

## `docs/readthedocs.org:[project name here]` job errors

Follow the "Details" link to the ReadTheDocs.com PR build.
Note that this link is only visible for registered and allowed ReadTheDocs.com users. [Ask for help if needed](Ask-questions).
