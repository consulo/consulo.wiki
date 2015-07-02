<!-- Type: FAQ page -->
<!-- Target audience: new and experienced users of Consulo -->
<!-- Document purpose: provide instructions on most common issues with Consulo installation and setup -->
<!-- Client: Consulo developers -->


**Q. Consulo has low performance (e.g. freezes) when working on a large project. How do I make it faster?**

A. This may be a memory-related issue. By default memory available to Consulo is limited at 512 Mb on x32 bit OS or 750 Mb on x64 bit OS. Often when working on a project which is large or has many dependencies Consulo requires more available memory for higher performance.

To see current memory usage enable `Show memory indicator` in `File` > `Settings(Preferences)` > `Appearance` > `Show memory indicator` 

![](http://klikr.org/843f0cef2655e139393575af032c.png)

You can extend the limit by editing file `consulo[x64].vmoptions`(or `idea.vmoptions` on OS X) in `bin` directory (`Applications/Consulo.app/Contents/bin` for OS X).
 
Find the line starting with `-Xmx`:

```
-Xmx750m
```
replace it with the following:

```
-Xmx1024m
```
This will raise available memory limit to 1024 Mb.

**Q. I can not download a plugin for Consulo. What should I do?**

A. Sometimes latest plugin builds are unavailable for download. There's an [instruction on resolving this issue](https://github.com/consulo/consulo/wiki/Plugins-unavailable-for-download).

