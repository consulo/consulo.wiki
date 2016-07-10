## Links
##### general builds (with bundled jre)
  * [Windows x32](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-win.zip).
  * [Windows x64](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-win64.zip). 
  * [MacOS x64](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-mac.tar.gz)
  * [Linux x32](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-linux.tar.gz)
  * [Linux x64](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-linux64.tar.gz)

##### advanced builds (without jre)
  * [Windows](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-win-no-jre.zip)
  * [MacOS](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-mac-no-jre.tar.gz)
  * [Linux](http://must-be.org/vulcan/site/_consulo-distribution/out/consulo-linux-no-jre.tar.gz)

```Builds without bundled JRE, required preinstalll JRE or JDK with min. version 1.8```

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