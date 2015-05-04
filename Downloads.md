

## Download links

  * [Windows](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-win-no-jre.zip)
  * [Windows (includes 32-bit JRE)](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-win.zip). (Pick this build if you don't need a JRE installed on your system. Consulo will use its own preinstalled copy of JRE.)
  * [MacOS](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-mac-no-jre.tar.gz)
  * [Linux](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-linux.tar.gz)

## If download is unavailable
We use the [Vulcan] (http://must-be.org/vulcan) build server. While it builds Consulo and its plugins, downloads may be unavailable. That is indicated with a [BUILDING] label next to the module name.
If that is the case, please wait for 10 minutes and try again.

## Updating Consulo
Consulo doesn't support auto-updating yet. To update it, just download the latest build and install it over the previous version.

If Consulo starts with an error after an update, this may be due to some old plugin. Delete the plugins directory and reinstall plugins.

## Warning on updating plugins
Plugins in Consulo are updated separately. To update a plugin (or all of them), follow the instructions:

1. Update your Consulo to the latest version.
2. Update the plugin(s) from the Consulo preferences.

Don't update plugins with an outdated version Consulo, if you don't know what exactly has been changed in the plugin. The new plugin build might require a newer version of Consulo than you have, resulting in a launch-time error.

## For Mac users:

If you have a different version of Java than 1.6, Consulo may produce a launch-time error. (Use ```$java -version``` to check your Java version.)
To fix the issue, follow the instructions:


1. Open the Info.plist file. There are several options:

	* Open the */Applications/Consulo.app/* as package ("Show package contents"). Open the */Applications/Consulo.app/Contents/Info.plist* in a text editor.

	* Open the Terminal app. Enter the following command to open the document: ```open /Applications/Consulo.app/Contents/Info.plist```

2. Find the following text in the document.
```
<key>JVMVersion</key>
<string>1.6*</string>
```
3. Change the number between ```<string> </string>``` to your JVM version ( ```1.7*``` or other).
4. Save the document and check, if Consulo launches correctly.