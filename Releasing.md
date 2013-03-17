1. (Only the first time) Install gpg from http://www.gnupg.org/
2. Ask me for credentials for the sonatype release/staging areas (stored in .m2/settings.xml)
3. mvn clean verify deploy release:prepare release:perform -DautoVersionSubmodules=true -Dgpg.passphrase=yourpassphrase -DdevelopmentVersion=0.0.2-SNAPSHOT
4. git push
5. Update javadoc in gh-pages (http://softhouse.github.com/jargo/javadoc/jargo/) (should be done automatically sometime in the future)