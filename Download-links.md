  * [Windows](http://must-be.org/vulcan/site/consulo/out/artifacts/dist/consulo-win.zip)
  * [Mac](http://must-be.org/vulcan/site/consulo/out/artifacts/dist/consulo-mac.zip)
  * [Linux](http://must-be.org/vulcan/site/consulo/out/artifacts/dist/consulo-linux.zip)

If on **Mac OS** Consulo dont started, open terminal and set rights:
```
cd /Applications/Consulo.app/bin/
chmod 755 fsnotifier
chmod 755 restarter

cd /Applications/Consulo.app/Contents/MacOS/
chmod 755 consulo
chmod 755 consulo_appLauncher
```

If on **Mac OS** u use not Java 1.6 - change *Consulo.app\Contents\Info.plist* **1.6*** to **1.7***


# Attention
#### When [Vulcan] (http://must-be.org:8080/vulcan_web/) is building Consulo & plugins - builds are not avaliable. Wait 10 minutes and try again