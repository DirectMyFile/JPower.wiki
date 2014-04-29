JPower has a fully automatic release process builtin. This is due to the immense amount of work required to release with the current workflow.

## Releasing

**NOTICE**: Make sure you are on the `develop` branch before releasing.

Run the following command:

```bash
./gradlew release
```

This command will do the following:
- Pulls from GitHub
- Push any new commits to GitHub
- Create a new tag on the current commit in the format of 'v{VERSION}'
- Push the new tag to GitHub
- Checkout the master branch
- Rebases master on the newly created tag
- Re-checkout the develop branch
- Push the master branch to GitHub
- Update the gradle.properties to the next version (see [Versioning](https://github.com/DirectMyFile/JPower/wiki/Versioning))
- Commit the new gradle.properties file with a message of 'Update version to v{NEW_VERSION}'
- Push the commit to GitHub

## Publishing
The next step (which is not automatic for good reasons) is to publish the release to the Maven Repository.

**NOTICE**: Please have the 'sonatypeUsername' and 'sonatypePassword' set in your USER_HOME/.gradle/gradle.properties file before publishing the release.
```
./gradlew publish
```

## Modifying
To modify the release process, please edit the [ReleaseTask](https://github.com/DirectMyFile/JPower/blob/develop/buildSrc/src/main/groovy/jpower/gradle/ReleaseTask.groovy) class in the buildSrc project.