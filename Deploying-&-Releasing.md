1. (Only the first time) Install gpg from http://www.gnupg.org/
  1. If you're like me and use mac you'll install https://www.gpgtools.org/ which by default uses the sub key to sign, follow https://docs.sonatype.org/display/Repository/How+To+Generate+PGP+Signatures+With+Maven#HowToGeneratePGPSignaturesWithMaven-deleteASubKey to remedy this
  2. Ask me for credentials for the sonatype release/staging areas (stored in .m2/settings.xml)
2. mvn clean source:jar site:jar javadoc:jar gpg:sign deploy -Dgpg.passphrase=yourpassphrase
3. mvn clean verify release:prepare release:perform nexus-staging:release -DautoVersionSubmodules=true -DdevelopmentVersion=NEXT.VERSION-SNAPSHOT -Dgpg.passphrase=yourpassphrase
4. Whilst waiting for the release to be in maven central issue mvn clean install to use the local copy
5. Update version in [readme.md](https://github.com/Softhouse/jargo/blob/master/readme.md) when maven central

See [Guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt) for a manual release.