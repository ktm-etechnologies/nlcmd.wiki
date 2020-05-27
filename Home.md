# Making a release

1. Make sure you are on the latest master branch
1. Make sure the version number in nlcmd build.gradle is greater than in the [maven repo](https://github.com/ktm-technologies/nlcmd/packages/178866)
1. Make sure `github.properties` is available in the project root or the corresponding envinronment variables for authentication are set
1. Run `./gradle nlcmd:test`, then`./gradle nlcmd:assembleRelease` and `./gradle nlcmd:publish`
1. Go to the [maven repo](https://github.com/ktm-technologies/nlcmd/packages/178866) and copy the nlcmd README.md as package description
1. Bump package version in nlcmd build.gradle with commit message `Post release version bump to <version>`
1. Update https://github.com/ktm-technologies/ktm-technologies.github.io/blob/master/nlcmd.md
1. Announce package