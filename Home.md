# How to use

How to use the sceptre-hook-template repo.

1. Select the "Use this template" option from GitHub, or clone.

2. Edit `setup.py` constants

### HOOK_NAME

- The package name of your hook - will also be the repository name. For example, `aws-secrets-hook` will be published on PyPi as `aws-secrets-hook` and on GitHub as `https://github.com/sceptre/aws-secrets-hook`.

**IMPORTANT: Your HOOK_NAME needs to be unique in order to deploy to PyPi. We recommend you prefix with `sceptre-*`.**


### HOOK_MODULE_NAME

- There is no real need to change this value unless you restructure the hook module. If you don't know what you are doing leave this as it is.

### HOOK_COMMAND_NAME

- This is what you will type to call your hook in your Sceptre project and will start with an `!`. For example, our `aws-secrets-hook` could have a command such as ``aws_secrets`. Words should be separated by an underscore. In our Sceptre stack we would then call `!aws_secrets` for our example hook.


### HOOK_CLASS

- The hook template comes with a class `CustomResolver` in `hook/hook.py`. You can choose to name this what you like but you can also leave it as `CustomResolver`.



### HOOK_DESCRIPTION

- Here you should set a one line summary of your hook.


### HOOK_AUTHOR

- You can change this value to your name. If there are multiple authors then use a single string with comma separated names. For example, `HOOK_AUTHOR = 'Joe Blogs, Jane Blogs' 


### HOOK_AUTHOR_EMAIL

- You can leave this set to the default value. Alternatively, if you want to provide your email change this value.

### HOOK_URL

- By default your repository will be published on our GitHub org with the hook name as the repo name. If this is going to be different then change this value.

3. In order to benefit from CICD - automatic code quality checking and deployment to PyPi we need to add your project to CircleCI. [Please raise an issue](https://github.com/Sceptre/sceptre-hook-template/issues/new) and we will get your project added.

# Testing

We have included a basic testing set up for you. You will need to unit test your code so remember to update `tests/...`.

# Releasing

1. Update the CHANGELOG.md with what has changed (see the example in the CHANGELOG comments).
2. In your virtualenv run `bumpversion --dry-run --verbose patch|minor|major`. You will see that the version number will be updated, a commit is made for the version update and a new git tag will be created.
3. If you are happy with the dry run then execute `bumpversion patch|minor|major`.
4. Push the commit with `git push`.
5. When the build for the above step is complete push the tag `git push origin vX.Y.Z` this will trigger a release build which will deploy to PyPi.
