1. (Only the first time) Install gpg from http://www.gnupg.org/
  1. If you're like me and use mac you'll install https://www.gpgtools.org/ which by default uses the sub key to sign, follow https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven#HowToGeneratePGPSignaturesWithMaven-deleteASubKey to remedy this
  2. Ask me for credentials for the sonatype release/staging areas (stored in .m2/settings.xml)
3. mvn clean package source:jar site:jar javadoc:jar gpg:sign deploy -Dgpg.passphrase=yourpassphrase
4. Validate the release by using the staging area
5. mvn clean verify release:prepare release:perform -DautoVersionSubmodules=true -DdevelopmentVersion=NEXT.VERSION-SNAPSHOT -Dgpg.passphrase=yourpassphrase
6. git push
7. Release to maven central https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt
8. Update javadoc in gh-pages (http://softhouse.github.com/jargo/javadoc/jargo/) (should be done automatically sometime in the future)
9. While waiting for the release to be in maven central issue mvn clean install to use the local copy
10. Update version in readme.md