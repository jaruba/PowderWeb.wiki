On this page we'll attempt to troubleshoot common AceStream errors in Powder Web.

**Important things to note:**

- AceStream is downloaded through Powder Web's Interface on OSX and Windows, on Linux you will need to use: `sudo snap install acestreamplayer` in your terminal to install it manually
- You cannot run multiple instances of AceStream Engine on any operating system, please make sure to close your Engine before attempting to connect

### Can't Start Acestream, Exit Code: 2

If you're on OSX and receiving this error, then it most probably means that you have previously used a different application that supports AceStream links. Because AceStream can only be ran through Wine on OSX, multiple applications using the AceStream Engine might create conflicts between themselves.

**Possible Solutions:**

- Restart your device and try again.
- If restarting did not solve your issue, then follow these steps:
1. Open Activity Monitor, write `wine` in the search field and kill all processes named `wine` or `startwine`
2. Open `~/Library/Application\ Support/PowderWeb/acestream/Contents/Info.plist` with any text editor and change the value from `CFBundeIdentifier` (ie: from `com.aceengine.powderweb_dep3` to `com.aceengine.powderweb_dep5`), in the same file, change the value from `CFBundleName` (ie: from `aceenginepowderweb3` to `aceenginepowderweb5`)
2. Open `~/Library/Application\ Support/PowderWeb/acestream/Contents/MacOS/startwine` with any text editor and look for the line that starts with `export WINEPREFIX=`, now change the ending of this line from `com.aceengine.powderweb_dep3` to the same value that you've set for `CFBundeIdentifier` in the previous file edit (in the example, this is `com.aceengine.powderweb_dep5`)
3. Start Powder Web (if it isn't started already, these changes do not require restarting the application) and attempt to add an AceStream Link again

**If the solutions on this page did not solve your issues, please create a ticket on [this page](https://github.com/jaruba/PowderWeb/issues)**