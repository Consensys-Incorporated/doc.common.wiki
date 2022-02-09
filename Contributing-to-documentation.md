The following guidelines explain how to contribute to this repository and the other ConsenSys documentation repositories.

These are mostly guidelines, not strict rules.
Use your best judgment, and you can ask questions on [Discord].

## Table of contents

- [List of ConsenSys documentation repositories](#list-of-consensys-documentation-repositories)
- [Your first contribution](#your-first-contribution)
- [Contribution workflow](#contribution-workflow)
- [Style guides](#style-guides)
- [Common submodule](#common-submodule)
    - [Retrieve the submodule](#retrieve-the-submodule)
    - [Update to the latest submodule version](#update-repositories-to-the-latest-submodule-version)
- [Code of conduct](#code-of-conduct)
- [Contributor License Agreement](#contributor-license-agreement)

## List of ConsenSys documentation repositories 

The following are the public ConsenSys documentation repositories that use this common repository.
Use this guide to contribute to this repository or any of these repositories:

- [Tessera documentation](https://github.com/Consensys/doc.tessera)
- [Teku documentation](https://github.com/Consensys/doc.teku)
- [EthSigner documentation](https://github.com/Consensys/doc.ethsigner)
- [Web3Signer documentation](https://github.com/Consensys/doc.web3signer)
- [Gnark documentation](https://github.com/consensys/doc.gnark)
- [Quorum Key Manager documentation](https://github.com/consensys/doc.quorum-key-manager)
- [ConsenSys Rollups documentation](https://github.com/consensys/doc.rollups)

The following are the private ConsenSys documentation repositories that use this common repository:

- [Orchestrate documentation](https://github.com/Consensys/doc.orchestrate)
- [Quorum Plugins documentation](https://github.com/Consensys/doc.quorumplugins)
- [Quorum Blockchain Service documentation](https://github.com/consensys/doc.qbs)

## Your first contribution

Start by choosing a documentation repository and looking for issues that have a `Good First Issue` or `Help Wanted` label.

`Good First Issue` issues might only require a few lines of documentation, or have enough information for a newcomer to easily document.
`Help wanted` issues require more work than `Good First Issue` issues.

When you've identified an issue you want to work on, message us on that project's channel on [Discord], and we'll assign it to you.

## Contribution workflow

The documentation contribution workflow consists of [forking repositories and submitting pull requests (PRs)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/about-collaborative-development-models#fork-and-pull-model).
This facilitates social contribution, easy testing, and peer review.

To contribute changes:

1. [Fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) the documentation repository in which you want to make a change.
1. [Clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) your fork to your computer with the `--recursive` option to retrieve this [common submodule](#common-submodule).

    ```bash
    git clone --recursive <FORKED-REPO>
    ```

1. [Add an upstream remote](https://docs.github.com/en/github/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-for-a-fork).

    ```bash
    git remote add upstream <ORIGINAL-REPO>
    ```

1. [Create and checkout a topic branch](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), naming it appropriately.
  We recommend using the issue number and short description, which is a reminder to fix only one issue in a PR.
  For example, `183-doc-cli-option`.

    ```bash
    git checkout -b <ISSUE-NUM>-<ISSUE-DESC>
    ```

1. Open the documentation repository in a text editor of your choice, for example [IntelliJ](https://www.jetbrains.com/idea/), and make your changes.
1. Preview your changes with [MkDocs] to check that the changes render correctly, as explained in the [MkDocs and Markdown guide].
1. Add and commit your changes, using a clear commit message.
  Push your changes to your remote fork (usually named `origin`).

    ```bash
    git add *
    git commit -m "<COMMIT-MESSAGE>"
    git push origin
    ```

1. Navigate to the original documentation repository, and you'll see a banner prompting you to create a PR with your recent changes.
  Create a PR, filling out the description according to the template.
  Remember to [link the issue](https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue) that the PR fixes in the description.

    ```text
    fixes #<ISSUE-NUM>
    ```

1. In the right sidebar of your PR, select the reviewer(s) who should review your PR (typically the original issue raiser).
  Ask the ConsenSys documentation team to review by selecting **ConsenSys/protocol-pliny** as a reviewer.
  If you don't know who to choose or can't because you're not a maintainer yet, select the reviewers listed by GitHub or keep the default value.
1. Make any required changes to your PR based on reviewer feedback, repeating steps 5-7.
1. After your PR is validated, all tests have passed, and your branch has no conflicts with the target branch, you can merge your PR.

## Style guide

Refer to the [documentation style guide](Documentation-Style-Guide) when making documentation changes.
The style guidelines aren't all automatically enforced but are recommended to make the documentation consistent and enhance user experience.

If you're unfamiliar with Markdown syntax, see the [MkDocs and Markdown guide].

## Common submodule

Every [listed ConsenSys documentation repository](#consensys-documentation-repositories) includes this common repository as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules).
This repository contains templates and scripts used by each documentation repository, and is a single place to update.

Apart from the usual license and `README` files at the root of the repository, this repository includes:

- [`build_tools`](https://github.com/ConsenSys/doc.common/tree/master/build_tools) directory - Contains all the [CircleCI](https://circleci.com/)-related scripts and configuration files used to test documentation PRs for Markdown, grammar, and link errors.
    - [`scripts`](https://github.com/Consensys/doc.common/tree/master/build_tools/scripts) subdirectory - Contains shortcut scripts to run the CI jobs locally to test your changes.
    - [`package.json`](https://github.com/ConsenSys/doc.common/blob/master/build_tools/package.json) and [`package-lock.json`](https://github.com/ConsenSys/doc.common/blob/master/build_tools/package-lock.json) - Files that must be in the documentation project root.
      The real files are in the common repository and symbolic links point to them from the documentation project root.
- [`custom_theme`](https://github.com/Consensys/doc.common/tree/master/custom_theme) directory - Contains the MkDocs custom HTML templates, CSS and JS scripts, and images for the ConsenSys documentation custom design.

### Retrieve the submodule

When you clone a ConsenSys documentation repository, use the `--recursive` option to retrieve the submodule.

```bash
git clone --recursive <FORKED-REPO>
```

If you didn't use the `--recursive` option when first cloning the repository, or if you removed the common submodule directory and links, you can fix this and update your local repository by running [`git submodule update --init`](https://git-scm.com/docs/git-submodule#Documentation/git-submodule.txt-update--init--remote-N--no-fetch--no-recommend-shallow-f--force--checkout--rebase--merge--referenceltrepositorygt--depthltdepthgt--recursive--jobsltngt--no-single-branch--ltpathgt82308203).

### Update repositories to the latest submodule version

When someone updates the code files in this common repository, you must update any forked documentation repositories to the latest common submodule version in order to incorporate the common repository changes into your documentation repository.
You can do this by running the following commands in your project's root directory:

```bash
cd common
git checkout master && git pull
cd ..
git add common
git commit -m "updating submodule to latest"
```

## Code of conduct

This project and everyone participating in it is governed by the [contributor covenant code of conduct](https://github.com/ConsenSys/doc.common/blob/master/CODE-OF-CONDUCT.md).
By contributing to documentation, you're expected to uphold this code.
Please report unacceptable behavior to [private-quorum@consensys.net](mailto:private-quorum@consensys.net).

## Contributor License Agreement

When you submit a PR for your first contribution to a documentation repository, you must read and sign the [ConsenSys Individual Contributor License Agreement (CLA)](https://gist.github.com/rojotek/978b48a5e8b68836856a8961d6887992) when prompted before you can merge the PR.

[Discord]: https://discord.gg/6cfyqRGbzq
[MkDocs]: https://www.mkdocs.org/
[MkDocs and Markdown guide]: MkDocs-And-Custom-Markdown-Guide