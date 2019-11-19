## Xeno App Windows new version

### Important notes
***

* **All of the following instructions have to be executed in the `NewVersion` folder.**

* **In order to create the windows package or the installer, you will have to set your environment variable to have access to the windows packaging tools, they should be located around:**
  > C:\Program Files (x86)\Windows Kits\10\bin\{build version}\x64

* **All command parameters can be edited by changing the .bat installers variables values**

### Create the app
***

Prerequisite:
* nativefier => `npm install nativefier -g`
* electron => `npm install electron -g`

Then run `XenoNativefy.bat` from a cmd and follow the end step instructions:<br/>
Go in `XenoApp-win32-x64\resources\app\lib\mains.js` and add `_electron.app.setAppUserModelId("XenoApp")` at line 133<br/>
_(it should be under electronSquirrelStartup declaration)_

This is to change the app name when notifications pop.

### Create the installer
***

Prerequisite:
* **App created**
* [InnoSetup](http://www.jrsoftware.org/isdl.php)

Open the `XenoSetup.iss` file, build and run it, it will create the installer.

**If you want to sign the installer and not have an unknown publisher:**

Open the `XenoSetup.iss` file, go to `Tools`, then `Configure Sign Tools`

Add a new SignTool and name it exactly Signtool, and the following associated command:
`{PathTo}\XenoAppWindows\NewVersion\Certificate\signtool.exe sign /fd SHA256 /a /f {PathTo}\XenoAppWindows\NewVersion\Certificate\8D9F185A-3885-4A4D-82B6-4215CABDDBA7.pfx $f`

_(replace {PathTo} with your path to the folder)_

Then just uncomment this line: `; SignTool=Signtool`, build and run

### Package the App for the Windows Store (.Appx)
***

Prerequisite:
* **App created**
* electron-windows-store => `npm install -g electron-windows-store`
* [Windows 10 SDK](https://developer.microsoft.com/fr-fr/windows/downloads/windows-10-sdk)
* [Desktop App Converter](https://www.microsoft.com/en-us/p/desktop-app-converter/9nblggh4skzw?activetab=pivot:overviewtab)
* [Desktop App Converter base image](https://www.microsoft.com/en-us/software-download/dac)

To create the windows store package, run `XenoWSPackage.bat` from a cmd.

If it's the first time you run it, you will be prompted for the following information:
* Desktop App converter path (somewhere in C:\Program Files\WindowsApps\
* Desktop App converter base image path (C:\ProgramData\Microsoft\Windows\Images\\{The build image you want})
* Publisher => CN=8D9F185A-3885-4A4D-82B6-4215CABDDBA7
* Dev certificate => leave this empty, and when prompted for password select `None`
* Windows Kit location (C:\Program Files (x86)\Windows Kits\10\bin\{build version}\x64)

The paths aren't exact but they should look like that.

Clear the electron-windows-store config in case of error:
* Remove the .electron-windows-store file in your profile folder

### Other useful links:
***

* nativefier doc: https://github.com/jiahaog/nativefier
* electron-windows-package doc: https://github.com/felixrieseberg/electron-windows-store