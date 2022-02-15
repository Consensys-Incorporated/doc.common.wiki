A new stable version of the documentation is released when a new version of the corresponding software is released.

The process is the same for all ConsenSys documentation that uses this common repository.

The process consists of one manual action and two automatically triggered actions:

## 1. Manually create a release on GitHub.

When a new version of the software is released, the ConsensSys documentation team manually [creates a release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) on the corresponding GitHub documentation repository.

Documentation versioning follows the same Calendar Versioning (CalVer) pattern as the software to help users match the documentation version to the software version easily.

The GitHub release creation process tags the Git repository with the new version (for example, `21.1.4`).

## 2. Automatically build the documentation on Read the Docs.

When Read the Docs (RTD) detects a new tag on a documentation repository, RTD automatically generates the following documentation versions:

- **Latest** - Corresponds to the latest commit in the master branch of the documentation repository.
- **CalVer version** - Corresponds to the tag in the master branch that was created during the release (for example, `21.1.4`).
- **Stable** - Corresponds to the last created tag.

RTD builds all three versions, all showing the same content from the same commit.

As contributors continue to work on the documentation, RTD rebuilds **latest** from the latest master commit each time a new PR is merged, and the **CalVer version** and **stable** remain behind **latest**.

## 3. Automatically activate documentation version on Read the Docs.

By default, new doc CalVer version are not activated and are not public in RTD, but we have a setup that tells RTD to activate CalVer numbered versions automatically and make it public once built.

This automation rules are visible in the admin tab of the project on https://readthedocs.com/dashboard/

You can check the history of activations on this page as a maintainer (requires access to Readthedocs.com for the Consensys org, if you need it, ask Pliny team on our Consensys Slack #documentation channel).