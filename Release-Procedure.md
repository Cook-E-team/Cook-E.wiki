This page describes the process of releasing a new version of Cook-E.

# Choose a version number #

Version numbers should follow the [semantic versioning](http://semver.org/) rules. New major versions should be released when the interface between the Cook-E application and the recipe server changes in a backwards-incompatible way.

For the CSE 403 project, a few more rules apply:

* The zero-feature release should be version 0.0.1
* The beta release should be version 0.1.0-beta1
* The release candidate should be version 0.1.0-rc1
* The final release should be version 0.1.0

# Release using the script #

The release script at `bin/release.rb` can be used to automatically set up the release.

Provide the version number as a command line argument, for example `bin/release.rb 0.0.1-alpha3`. The script will update files, run tests, and create an APK file. When the script finishes, it will display information on how to upload the release.

# Release manually #

## Update files ##

In `app/build.gradle`, change the `versionName` value to the new version number. Increment the `versionCode` value by one. Be sure to commit your changes.

## Make a tag ##

Version tags should be in the form `v<version>` where <version> is the version number, including the alpha/beta/rc suffix. For example, the tag for version 0.1.0-rc2 would be `v0.1.0-rc2`.

Be sure to create an annotated tag (`git tag -a`). Push the tag with the command `git push --tags`.

## Build an APK ##

In Android Studio, select 'Build APK' from the Build menu.

## Rename ##

Rename the new `app-debug.apk` file to `Cook-E-<version>.apk`.

# Publish #

[Create a new release](https://github.com/Cook-E-team/Cook-E/releases/new) on the GitHub project page.

Select the version tag you just created. Upload the apk file. The title of the release should be the same as the name of the release tag.

Alpha, beta, and release candidate versions should be marked as pre-release releases.

## Verify links ##

Check that the download link on the [product website](https://cook-e-team.github.io/Cook-E/user/) links to the correct version.
