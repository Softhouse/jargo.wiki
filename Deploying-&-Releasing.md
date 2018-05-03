1. (Only the first time) Install gpg from http://www.gnupg.org/  
  Tip: If you choose a gpg.passphrase you can put into .m2/settings.xml to avoid entering it all the time
   * If you're like me and use OS X you should probably install [https://www.gpgtools.org/](https://www.gpgtools.org/)
   * For Ubuntu, check [https://help.ubuntu.com/community/GnuPrivacyGuardHowto](https://help.ubuntu.com/community/GnuPrivacyGuardHowto)
  2. Ask me for credentials for the sonatype release/staging areas (stored in .m2/settings.xml)
2. mvn --batch-mode clean release:prepare release:perform -DautoVersionSubmodules=true -DdevelopmentVersion=NEXT.VERSION-SNAPSHOT  
  Tip: use -DdryRun=true one time first to avoid unnessecary commits such as [this](https://github.com/Softhouse/jargo/commit/e4e5bdf0b8bda7d66cadfe166ffa804e33fe287f). If you run with dryRun and get _error: pathspec 'jargo-parent-...' did not match any file(s) known to git_, then it's very likely that the command will succeed without dryrun. Just make sure to clean temporary files with _git clean -f_before running the command without dryrun.
3. Whilst waiting for the release to be in maven central issue mvn clean install to use the local copy
4. Update version in [readme.md](https://github.com/Softhouse/jargo/blob/master/readme.md) when [maven central](http://search.maven.org/#search|gav|1|g%3A%22se.softhouse%22%20AND%20a%3A%22jargo%22) has been updated

See [Guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt) for a manual release.