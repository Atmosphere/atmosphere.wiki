For developers, if you need to release an Atmosphere version, you must do:
```bs
mvn release:prepare -DautoVersionSubmodules=true; mvn release:perform
```
If successful, go to [Sonatype](https://oss.sonatype.org/) and the `close` and `release` the artifacts. Next update [README.md](https://github.com/Atmosphere/atmosphere/blob/master/README.md) with the issue's change log (last section). Then make an announcement on the [mailing list](https://groups.google.com/group/atmosphere-framework?pli=1)