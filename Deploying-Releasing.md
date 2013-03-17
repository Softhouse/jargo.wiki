1. (Only the first time) Install gpg from http://www.gnupg.org/
2. Ask me for credentials for the sonatype release/staging areas (stored in .m2/settings.xml)
3. mvn clean package verify gpg:sign deploy -Dgpg.passphrase=yourpassphrase -Dgpg.keyname=yourgpgkeyname
4.Validate the deployed package with https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt
5. mvn release:prepare release:perform -DautoVersionSubmodules=true -DdevelopmentVersion=0.0.2-SNAPSHOT
4. git push
5. Update javadoc in gh-pages (http://softhouse.github.com/jargo/javadoc/jargo/) (should be done automatically sometime in the future)