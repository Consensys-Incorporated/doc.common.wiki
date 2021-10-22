:+1::tada: First off, thanks for taking the time to contribute! :tada::+1:

Welcome to the ConsenSys documentation common repository. The following guidelines explain how to contribute
to this repo and the other Consensys documentation repositories. The ConsenSys documentation repositories all include the common repository as a Git submodule. 

They are mostly guidelines, not rules. Use your best judgment,
feel free to propose changes to this document by editing this Wiki and ask on on [Discord] if you're not sure about anything.

## Table Of Contents

* [Code of Conduct](#code-of-conduct)
* [I just have a quick question](#i-just-have-a-quick-question)
* [Consensys documentation repositories](#consensys-documentation-repositories)
* [Your first contribution](#your-first-contribution)
* [Contribution workflow](#contribution-workflow)
* [Style guides](#style-guides)
* [Latest version banner debug](#latest-version-banner-debug)
* [Common submodule](#common-submodule)

## Code of Conduct

This project and everyone participating in it is governed by the [Contributor Covenant Code of Conduct](Contributor-Covenant-Code-of-Conduct).
By participating, you are expected to uphold this code. Please report unacceptable behaviour to [private-quorum@consensys.net](mailto:private-quorum@consensys.net).

## I just have a quick question

You'll get the quickest response by asking us on [Discord]. 

## Consensys documentation repositories 

The Consensys documentation repositories are: 

* [Common doc repository](https://github.com/Consensys/doc.common) (this repo)
* [EthSigner doc](https://github.com/Consensys/doc.ethsigner)
* [Orion doc](https://github.com/Consensys/doc.orion)
* [Teku doc](https://github.com/Consensys/doc.teku)
* [Web3Signer doc](https://github.com/Consensys/doc.web3signer)
* [GoQuorum doc](https://github.com/ConsenSys/doc.goquorum)
* [Tessera doc](https://github.com/ConsenSys/doc.tessera)

## Your first contribution

Start by looking through the issues that contain the `Good First Issue` and `Help Wanted` labels on the project documentation repository. 

Issue labels:

* `Good First Issue`: issues that should only require a few lines of documentation.
* `Help wanted` issues: issues that require more work than Good First Issue issues.

When you've identified an issue you want to work on, ping us on [Discord], and we'll assign it to you. When you submit a pull request for your contribution, you must sign the [CLA](https://github.com/Consensys/doc.common/blob/master/CLA.md) when prompted to contribute. 

## Contribution workflow

The documentation is maintained by using the same contributor workflow in which everyone, without
exception, suggests an enhancement by submitting a [pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests) (PR). This facilitates social
contribution, easy testing, and peer review.

To contribute changes:

1. Fork the doc repository in which you want to make a change.
1. Clone your fork to your computer with the `--recursive` option to retrieve [the common submodule](https://github.com/Consensys/doc.common).
1. [Add an upstream remote](https://docs.github.com/en/github/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-for-a-fork).
1. Create a topic branch and name it appropriately.
  Starting the branch name with the issue number is a good practice and a reminder to fix only one
  issue in a pull request.
1. Make your changes.
1. Commit your changes by using a clear commit message.
1. Preview your changes with [MkDocs] to check the updates are rendering correctly as explained
  in the [MkDocs And Markdown Guide].
1. Push your changes to your remote fork (usually labeled as `origin`).
1. Create a pull request on the related documentation repository. If the PR addresses an
  existing Github issue, link it to the PR as instructed in [Github "Linking a pull request to an issue" help](https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue).
1. Add a label if relevant. For example, label changes in the CI "DocOps" and bugs in code samples "bug".
1. Request a review by selecting the reviewers who should review your PR.
  If you don't know who to choose or can't because you're not a maintainer yet, select the reviewers listed by GitHub or keep the default value.
    > **Note:** You can ask anyone in the Consensys documentation team for review by selecting "Pliny team" as a reviewer.
1. Make any required changes on your contribution, based on the reviewers' feedback.
  Make the changes, commit them to your branch, and push to your remote fork.
1. After your PR is validated, all tests have passed, and your branch has no conflicts with the
  target branch, a Consensys docs maintainer will squash and merge your PR.
  You contributed to the documentation! Thanks!

## Style guides

Use the [documentation guidelines and examples](Documentation-Style-Guide) when you suggest documentation
changes. The guidelines are not all automatically enforced but are recommended to make the documentation
consistent and enhance the user experience. Check for errors before CI finds then using the [helper scripts](#build_tools).

If you are unfamiliar with Markdown syntax, see our [MkDocs And Markdown Guide].
Additionally, we have extensions that are available in the Consensys documentation described in this guide.

## Latest version banner debug

When built and hosted on ReadTheDocs, our doc sites display a warning banner for the latest versions only.

As you don't have `/latest/` path when testing locally you need to use a small trick to test the banner changes locally before pushing your PR.

Once the site is running locally using `mkdocs serve` and is visible on http://127.0.0.1:8000/ you can navigate to http://127.0.0.1:8000/#/latest/ to display the banner.

## Common submodule

Each Consensys doc repository includes a common submodule.
It contains templates and scripts used on each of them and helps having a single place to update.

Apart from the usual licence and readme files at the root of the common submodules, the repo contains:

#### build_tools

Contains all the CI related scripts and configuration files

[`scripts` subdirectory](https://github.com/Consensys/doc.common/tree/master/build_tools/scripts) contains shortcut scripts to run the CI jobs locally to test your changes.

#### Custom_theme

Common [custom_theme directory](https://github.com/Consensys/doc.common/tree/master/custom_theme) contains the MkDocs custom HTML templates, CSS and JS scripts and images for our custom design.

### Node Package Symbolic link

The common submodule contains files that have to be in the project root (`package.json` and `package-lock.json`). The real file is in common and a symbolic link points to it from the project root.

### Project specific logos and favicon

These images have to be in SVG format. The favicon is specific as its code includes a style to adapt it to dark and light browser themes. Check it before overwriting!

Images are in the /docs/images directory on each doc site as they are specific to each docs.

### Handling the submodule with Git

#### Retrieve the submodule

When you clone a Consensys doc repository, make sure you use the `--recursive` option to also retrieve the submodule.

If you did not use the `--recursive` option when first cloning the repository, or if you removed the common submodule directory and links you can fix this and update your local repository by running [`git submodule update --init`](https://git-scm.com/docs/git-submodule#Documentation/git-submodule.txt-update--init--remote-N--no-fetch--no-recommend-shallow-f--force--checkout--rebase--merge--referenceltrepositorygt--depthltdepthgt--recursive--jobsltngt--no-single-branch--ltpathgt82308203)

#### Update repos to the latest submodule version

When in the doc repos, run the following commands (please understand then before dunning them):

```bash
cd common
git checkout master && git pull
cd ..
git add common
git commit -m "updating submodule to latest"
```

[Discord]: https://discord.gg/WRumvkY
[MkDocs]: https://www.mkdocs.org/
[MkDocs And Markdown Guide]: MkDocs-And-Custom-Markdown-Guide