# Publishing from GitHub to Maven Central
Unless your project is hosted by an approved foundation such as Apache or Codehaus, you won't be able publish artifacts to Maven Central directly. Instead, Sonatype provide their own Nexus repositories for open source projects, and synchronise these with Maven Central.


## Getti ng set up

1. Add source code management information to your POM: [Maven source code management information](https://gist.github.com/2604177#file_pom.xml)
1. Create a GPG key pair and publish the public key. See the [Sonatype documentation](https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven) for instructions.
1. Check that your project POM meets the [requirements for syncing](https://docs.sonatype.org/display/Repository/Central+Sync+Requirements)
1. Create a [Sonatype JIRA account](https://issues.sonatype.org/) and raise a ticket to get your Nexus repository set up
1. Using Maven to release to Sonatype Nexus repository

## Add the maven-release-plugin to your POM:
Maven release plugin
1. Add the Sonatype repositories: [Maven distribution management](https://gist.github.com/2604196#file_pom.xml)
1. Configure artifact signing: [Maven artifact signing](https://gist.github.com/2604222#file_pom.xml)
1. Edit or create ~/.m2/settings.xml to include your credentials: [Maven credentials](https://gist.github.com/2604245#file_pom.xml)
1. Maven does [have a method to avoid storing plaintext passwords](http://maven.apache.org/guides/mini/guide-encryption.html), but I have yet to try it.

## Cutting a release

To cut a release, issue [mvn clean release:prepare](http://maven.apache.org/plugins/maven-release-plugin/examples/prepare-release.html=. Say your project is at version 0.1-SNAPSHOT. Preparing a release will remove the -SNAPSHOT suffix, commit and tag the code on github, then update the project version to 0.2-SNAPSHOT.

If you need to undo the release, [revert the changes](http://stackoverflow.com/a/6866485/150884) with git reset --hard HEAD~2, [delete the tag](http://nathanhoad.net/how-to-delete-a-remote-git-tag) with git tag -d redis-launcher-0.1 followed by git push origin :refs/tags/redis-launcher-0.1 then push back your local snaphost with git push origin -f


## Publishing to Sonatype

If all is well, you can publish the project artifacts to Sonatype by issuing [mvn release:perform](http://maven.apache.org/plugins/maven-release-plugin/examples/perform-release.html)
Log into Sonatype Nexus and find your artifacts under Staging Repositories
Close, then release the artifacts. Sonatype have some [good instructions on using their web interface](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8.ReleaseIt). You can automate these steps using the [Maven repository management plugin](http://www.sonatype.com/books/nexus-book/reference/staging-sect-managing-plugin.html), though I haven't tried it myself.
Add a comment to your JIRA ticket to say that you've promoted the release
The next time Sonatype synchronises (usually every few hours) your artifacts should be made available on Maven Central.