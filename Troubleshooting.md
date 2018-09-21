**Q:**  When I start the .exe I get an error message: _The osm2xp executable launcher was unable to locate its companion shared library_

**A:** Some unzipping tools are truncating file paths, which are too long, program can't find necessary jar library because of that. To avoid this, use for example [7zip](https://sourceforge.net/projects/sevenzip/files/latest/download), a free unzipping tool which doesn't have such a problem. Besides that, try to use short path for installed program (like _D:\osm2xp_). Also, it's usually better to use paths without spaces.
For other options and additional info, please read:
* https://stackoverflow.com/a/21139453/1550985
* https://stackoverflow.com/questions/39134765/the-eclipse-executable-launcher-was-unable-to-locate-its-companion-shared-librar

**Q:** I'm generating map based on large file (300-500mb and more), and encountered a memory problem like "GC overhead limit exceeded" or "Java Heap Space"

**A:** This is a known issue, which is unfortunately not yet resolved - it's caused by PBF parser creating too much objects and keeping them even when it's not necessary. For now an only way to avoid this is using smaller PBF files. As one of the other options, you can change file _osm2xp.ini_ in program root folder to look like following:

`
-startup
plugins/org.eclipse.equinox.launcher_1.4.0.v20161219-1356.jar
--launcher.library
plugins/org.eclipse.equinox.launcher.win32.win32.x86_64_1.1.551.v20171108-1834
--launcher.XXMaxPermSize
256m
-vmargs
-Dosgi.requiredJavaVersion=1.8
-Xms512m
-Xmx8192m
-XX:+UseParallelGC
-XX:PermSize=256M
-XX:MaxPermSize=512M
`
(Please don't change _--startup_ and _launcher.library_ entries, add only arguments below them.)
