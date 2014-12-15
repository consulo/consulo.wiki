  * [Windows](http://must-be.org/vulcan/site/consulo/out/artifacts/dist/consulo-win.zip)
  * [MacOS](http://must-be.org/vulcan/site/consulo/out/artifacts/dist/consulo-mac.zip)
  * [Linux](http://must-be.org/vulcan/site/consulo/out/artifacts/dist/consulo-linux.zip)

If Consulo doesn't launch on **Mac OS**, open the terminal and set up the rights:
```
cd /Applications/Consulo.app/bin/
chmod 755 fsnotifier
chmod 755 restarter

cd /Applications/Consulo.app/Contents/MacOS/
chmod 755 consulo
chmod 755 consulo_appLauncher
```

If on **Mac OS** you are using other version of Java than 1.6, change *Consulo.app\Contents\Info.plist* from
```
<key>JVMVersion</key>
<string>1.6*</string>
```
to your JVM version ("1.7*" or other).

# Attention
#### While [Vulcan] (http://must-be.org:8080/vulcan_web/) is building Consulo & plugins, builds are not available. Please wait for 10 minutes and try again.