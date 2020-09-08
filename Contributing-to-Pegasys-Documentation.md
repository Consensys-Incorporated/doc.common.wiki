:+1::tada: First off, thanks for taking the time to contribute! :tada::+1:

Welcome to the PegaSys documentation common repository. The following guidelines explain how to contribute
to this repo and the other PegaSys documentation repositories. The PegaSys documentation repositories all include the common repository as a Git submodule. 

They are mostly guidelines, not rules. Use your best judgment,
feel free to propose changes to this document by editing this Wiki and ask on on [Gitter] if you're not sure about anything.

## Table Of Contents

* [Code of Conduct](#code-of-conduct)
* [I just have a quick question](#i-just-have-a-quick-question)
* [PegaSys documentation repositories](#pegasys-documentation-repositories)
* [Your first contribution](#your-first-contribution)
* [Contribution workflow](#contribution-workflow)
* [Style guides](#style-guides)
* [Latest version banner debug](#latest-version-banner-debug)
* [Common submodule](#common-submodule)

## Code of Conduct

This project and everyone participating in it is governed by the [Pegasys Code of Conduct](../Code-of-Conduct.md).
By participating, you are expected to uphold this code. Please report unacceptable behaviour to [private@pegasys.tech].

## I just have a quick question

You'll get the quickest response by asking us on [Gitter]. 

## PegaSys documentation repositories 

The PegSys documentation repositories are: 

* [Common doc repository issues](https://github.com/PegaSysEng/doc.common) (this repo)
* [EthSigner doc issues](https://github.com/PegaSysEng/doc.ethsigner)
* [Orion doc issues](https://github.com/PegaSysEng/doc.orion)
* [Teku doc issues](https://github.com/PegaSysEng/doc.teku)

## Your first contribution

Start by looking through the issues that contain the `Good First Issue` and `Help Wanted` labels on the project documentation repository. 

Issue labels:

* `Good First Issue`: issues that should only require a few lines of documentation.
* `Help wanted` issues: issues that require more work than Good First Issue issues.

When you've identified an issue you want to work on, ping us on [Gitter], and we'll assign it to you. When you submit a pull request for your contribution, you must sign the [CLA](CLA.md) when prompted to contribute. 

## Contribution workflow

The documentation is maintained by using the same contributor workflow in which everyone, without
exception, suggests an enhancement by submitting a pull request (PR). This facilitates social
contribution, easy testing, and peer review.

To contribute changes:

1. Fork the doc repository in which you want to make a change.
1. Clone your fork to your computer with the `--recursive` option to retrieve [the common submodule](https://github.com/PegaSysEng/doc.common).
1. Create a topic branch and name it appropriately.
  Starting the branch name with the issue number is a good practice and a reminder to fix only one
  issue in a pull request.
1. Make your changes.
1. Commit your changes by using a clear commit message.
1. Preview your changes with [MkDocs] to check the updates are rendering correctly as explained
  in the [MkDocs And Markdown Guide](MKDOCS-MARKDOWN-GUIDE.md#preview-the-documentation).
1. Push your changes to your remote fork (usually labeled as `origin`).
1. Create a pull request on the related documentation repository. If the PR addresses an
  existing Github issue, link it to the PR as instructed in [Github "Linking a pull request to an issue" help](https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue).
1. Add a label if relevant. For example, label changes in the CI "DocOps" and bugs in code samples "bug".
1. Request a review by selecting the reviewers who should review your PR.
  If you don't know who to choose or can't because you're not a maintainer yet, select the reviewers listed by GitHub or keep the default value.
    > **Note:** You can ask anyone in the Pegasys documentation team for review by selecting "Pliny team" as a reviewer.
1. Make any required changes on your contribution, based on the reviewers' feedback.
  Make the changes, commit them to your branch, and push to your remote fork.
1. After your PR is validated, all tests have passed, and your branch has no conflicts with the
  target branch, a PegaSys docs maintainer will squash and merge your PR.
  You contributed to the Pegasys documentation! Thanks!

## Style guides

Use the [documentation guidelines and examples](DOC-STYLE-GUIDE.md) when you suggest documentation
changes. The guidelines are not all automatically enforced but are recommended to make the documentation
consistent and enhance the user experience. Check for errors before CI finds then using the [helper scripts](#build_tools).

If you are unfamiliar with Markdown syntax, see our [MKDocs Markdown guide](MKDOCS-MARKDOWN-GUIDE.md).
Additionally, we have extensions that are available in the Pegasys documentation described in this guide.

## Latest version banner debug

When built and hosted on ReadTheDocs, our doc sites display a warning banner for the latest versions only.

As you don't have `/latest/` path when testing locally you need to use a small trick to test the banner changes locally before pushing your PR.

Once the site is running locally using `mkdocs serve` and is visible on http://127.0.0.1:8000/ you can navigate to http://127.0.0.1:8000/#/latest/ to display the banner.

## Common submodule

Each Pegasys doc repository includes a common submodule.
It contains templates and scripts used on each of them and helps having a single place to update.

Apart from the usual licence and readme files at the root of the common submodules, the repo contains:

#### build_tools

Contains all the CI related scripts and configuration files

`scripts` subdirectory contains shortcut scripts to run the CI jobs locally to test your changes. Read the README.md file in the script directory for more details.

#### Custom_theme

Contains the MkDocs custom HTML templates, CSS and JS scripts and images for our custom design.

### Symbolic link

#### Root scripts and files

The common submodule contains files that have to be in the project root (`package.json` and `package-lock.json`). The real file is in common and a symbolic link points to it from the project root.

#### Project logo

The common submodule can't contain a logo that fits all projects. The logo is then created in a folder named "specific" (see for instance how it's done on [Orion's doc repos](https://github.com/PegaSysEng/doc.orion/tree/master/specific)) and symbolic links are pointing from the common directory to these files.

### Handling the submodule with Git

#### Retrieve the submodule

When you clone a Pegasys doc repository, make sure you use the `--recursive` option to also retrieve the submodule.

If you did not use the `--recursive` option when first cloning the repository, or if you removed the common submodule directory and links you can fix this and update your local repository by running [`git submodule update --init`](https://git-scm.com/docs/git-submodule#Documentation/git-submodule.txt-update--init--remote-N--no-fetch--no-recommend-shallow-f--force--checkout--rebase--merge--referenceltrepositorygt--depthltdepthgt--recursive--jobsltngt--no-single-branch--ltpathgt82308203)

#### Update repos to the latest submodule version

When in the doc repos, run the following commands (please understand then before dunning them):

```
cd common
git checkout master && git pull
cd ..
git add common
git commit -m "updating submodule to latest"
```

[private@pegasys.tech]: mailto:private@pegasys.tech
[Gitter]: https://gitter.im/PegaSysEng
[MkDocs]: https://www.mkdocs.org/
