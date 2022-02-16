Releasing concrexit is quite easy if you follow the right steps. You should be careful, releasing a broken version is not something we want. It happened, that's why we have this guide.

## Release Procedure 2.0

Some of this is not done yet, but this will be the streamlined Terraform/GitHub actions way to deploy.


### Testing

The latest master is always deployed to staging.thalia.nu [by GitHub Actions](https://github.com/svthalia/concrexit/blob/production-actions-deploy/.github/workflows/deploy-staging.yaml#L20-L37). If you have made a release and want to make sure it's deployed on staging and not overwritten by new commits on master, you can create a branch called `staging` which will make sure the action only deploys that branch. Remember to delete the staging branch when you're done.

Test all the pull requests that have been made since the last release. Having a project board can help with that.


### Create a release branch

Create a branch with the name `release/<major_version>` (e.g. `release/40`, not `release/v40`), this will be the branch that selects features for the new release and possible point releases. Base the branch of off master or cherry pick commits to this branch. On this branch you will create the release tag in the next step.

Add a commit to this branch which sets the version number in `pyproject.toml`.


### Releasing on GitHub

Go to the [releases](https://github.com/svthalia/concrexit/releases) page and edit the latest draft made by [release drafter](https://github.com/svthalia/concrexit/blob/master/.github/workflows/release-drafter.yaml). The tag will already be correct if you're releasing a major version, you can let GitHub create this tag. Set the target branch to the `release/<major_version>` branch you just created. Edit the text if necessary and publish the release.

The [Store terraform plan](https://github.com/svthalia/concrexit/actions/workflows/release-terraform-plan.yaml) will now start running.


### Deploying

Look at the logs of the terraform plan action to see if it's making the desired changes. If Terraform tells you resources will be removed or replaced, look extra carefully. It's normal for the Nix OS resource to be replaced, this is how it functions.

> TODO: The terraform plan action should also show how the Nix files have changed since the last deployment, otherwise these changes are very opaque

Copy the filename that the action printed for the terraform plan. Use it as the input for the [Deploy production](https://github.com/svthalia/concrexit/actions/workflows/eploy-production.yaml) action. Check the logs of this action to see if the deploy is going successfully. If all is right, you should see the new version of the website on https://thalia.nu fairly soon.


### Notifying people

Add an announcement banner on the site that the new version of concrexit was released.

Notify the board that a new version was released and include important details for the board.

If applicable, notify committee chairs of important changes to the site that relate to them.