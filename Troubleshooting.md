Before all - if you encounter problems when launching the app and don't even see it's the main window - ensure you have at least Java 8 installed and JAVA_HOME environment variable set.

**Q:**  When I start the .exe I get an error message: _The osm2xp executable launcher was unable to locate its companion shared library_

**A:** Some unzipping tools are truncating file paths, which are too long, program can't find the necessary jar library because of that. To avoid this, use for example [7zip](https://sourceforge.net/projects/sevenzip/files/latest/download), a free unzipping tool which doesn't have such a problem. Besides that, try to use short path for the installed program (like _D:\osm2xp_). Also, it's usually better to use paths without spaces.
For other options and additional info, please read:
* https://stackoverflow.com/a/21139453/1550985
* https://stackoverflow.com/questions/39134765/the-eclipse-executable-launcher-was-unable-to-locate-its-companion-shared-librar

**Q:** I'm generating a map based on a large file (300-500mb and more), and encountered a memory problem like "GC overhead limit exceeded" or "Java Heap Space"

**A:** This issue is caused by inefficient node and way information storage in versions prior to 3.4.0. Since 3.4.0 storage was improved and now the generation of scenery based on 500mb PBF file requires ~4Gb of RAM. If you need to generate smth larger, you can modify (or add, if it's absent) -Xmx param after -vmargs in file _osm2xp.ini_ in the program root folder to allow e.g. 8Gb:
`-Xmx8192m`
But for now, program wouldn't be able to generate very large scenarios, like whole Western Europe.

**Q:** While trying to start OSM2XP, I get an error like following:

_Error: Could not create the Java Virtual Machine._

_Error: A fatal exception has occurred/ Program will exit_

**A:** Try installing the latest JVM or JDK. With java versions prior to 8 OSM2XP wouldn't work at all.

**Q:** With Java version >=9 OSM2XP failed to start

**A:** Add `--add-modules=ALL-SYSTEM` to osm2xp.ini file. Please read more here:
* https://www.eclipse.org/forums/index.php/t/1089060/
* https://wiki.eclipse.org/Configure_Eclipse_for_Java_9#Configure_Eclipse_for_Java_9_modules

**Q:** When starting the program, I see "Java was started but returned exit code 1" 

**A:** Add the following to `osm2xp.ini` in-app folder:
```
-XX:-UseCompressedOops
-vm
{Java Install Path}\jre\bin\server\jvm.dll
```
Here `{Java Install Path}` is usually smth like `C:\Program Files\Java\jdk1.8.0_101` (on Windows)

Add this **before** `--vmargs` line

Read more here: https://troubleshooter.xyz/wiki/fix-java-was-started-but-returned-exit-code-1/

**Q:** I've closed/moved necessary view, necessary tab, goofed up window layout in another way

**A:** Since 3.5.0, you can choose the "Reset Window Layout" action under "tools" menu item (gear icon) in the main toolbar.