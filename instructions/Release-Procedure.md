Releasing concrexit is quite easy if you follow the right steps. You should be careful, releasing a broken version is not something we want. It happened, that's why we have this guide.

### Creating a project board for the release

We start by creating a [project board](https://github.com/svthalia/concrexit/projects) with your release version as name. We use it to keep track of what has been added, what is about to be added, and whether everything has been tested before it's released. 

It's actually best to do this after the last release. Now that you have a project board, you can start adding issues and merge requests to it. Add the appropriate tags (especially ~feature, ~bug and ~"technical change") to the merge requests so that you can easily generate a changelog later.

### Update the version number

In the pyproject.toml file you should update the version number to the new version and commit it.

### Creating a release branch

After all merge requests are merged into the `master` branch you can create a new branch. Name it `release/<version>` and push it to the server.

### Create a git tag

Our release notes are automatically created by [release drafter](https://github.com/svthalia/concrexit/blob/master/.github/workflows/release-drafter.yaml), but you will need to create the git tag manually from your own computer. This is because GitHub Actions don't run when tags are created on the website. You can create the git tag with `git tag v<version>`, and then you can push it with `git push origin v<version>`. 

You can now [undraft the release](https://github.com/svthalia/concrexit/releases/), which should already use the correct tag you just pushed.

### Testing

The latest master is always deployed to staging.thalia.nu [by GitHub Actions](https://github.com/svthalia/concrexit/blob/b5080057d2e42a1c0a9ee39f9afe5a88d429ec55/.github/workflows/nix.yaml#L32). If you have made a release and want to make sure it's deployed on staging and not overwritten by new commits on master, you can create a branch called `staging` which will keep the Action from redeploying new master commits.

### Deployment

---
> **NOTE**: For release v40: https://github.com/svthalia/concrexit/commit/719b75e88081437a137ffe21d48d0de6cef9d474 should be included in release v40. This means that the OIDC_RSA_PRIVATE_KEY environment variable should be encoded in base64 in the vault.yml for this deployment

This note can be deleted after the v40 release.

---

To deploy the release you just made to the production server, wait for the Docker container to be done building, and then you can run the Ansible Playbook from #server with the new version number. Make sure to update any environment variables that are now used in the new version!