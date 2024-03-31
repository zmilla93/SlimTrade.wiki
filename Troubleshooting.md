**How do I run SlimTrade?**
* SlimTrade is a java program, so make sure you have [java installed](https://www.java.com/) (Java 8 or newer).
* Download `SlimTrade.jar` from the [latest releases](https://github.com/zmilla93/SlimTrade/releases/latest).
* If the .jar file doesn't run when double clicked, then right click the jar file, open with, choose another app, and select Java Platform Binary. 
* Check "Always use this app to open .jar files" to allow you to double click the file in the future.

***

**How can I run SlimTrade as an administrator?**
1. Download `SlimTrade.bat` from [this link](https://github.com/zmilla93/SlimTradeUtils/releases/tag/v1.0.0).
2. Place `SlimTrade.bat` in the same folder as `SlimTrade.jar`.
3. *(Optional) Create a shortcut to `SlimTrade.bat`.*
4. Double click `SlimTrade.bat` (or the shortcut).

***

**Messages from some players aren't showing up, especially from people with Korean characters in their name.**
* Certain parts of Korea have legal restrictions preventing companies from logging the chat of users online. Their trade messages never appear in POE's client.txt file, so they cannot be parsed by SlimTrade. The issue can only be resolved on GGG's end. If SlimTrade misses a message that does appear in the client.txt file, report the bug [here](https://github.com/zmilla93/SlimTrade/issues).

***

**Incoming and outgoing trades are not appearing at all.**
* Make sure SlimTrade is set to POE's client.txt file. Check for correct hard drive and steam vs standalone.
* Options > General > Path of Exile.
* Steam Example `C:/Program Files (x86)/Steam/steamapps/common/Path of Exile/logs/Client.txt`
* Standalone Example `C:/Program Files (x86)/Grinding Gear Games/Path of Exile/logs/Client.txt`

***

**SlimTrade doesn't seem to save correctly, or it stops working after a while.**
* This means the program likely crashed, and the error should be reported.
* Run SlimTrade from the [command line](https://github.com/zmilla93/SlimTrade/wiki/Running-from-Command-Line).
* Repeat the actions that caused the crash to see if any errors are printed out.
* If so, open a new [issue thread](https://github.com/zmilla93/SlimTrade/issues) with the crash report.

***

_**Didn't find your issue? Consider opening an [issue thread](https://github.com/zmilla93/SlimTrade/issues) or joining the community [Discord](https://discord.com/invite/yKdExMe).**_

***
