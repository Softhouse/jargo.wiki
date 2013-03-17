1. (Only the first time) Install gpg from http://www.gnupg.org/
2. Ask me for credentials for the sonatype release/staging areas (stored in .m2/settings.xml)
2. mvn clean --batch-mode release:update-versions -DautoVersionSubmodules=true -DdevelopmentVersion=0.0.2-SNAPSHOT