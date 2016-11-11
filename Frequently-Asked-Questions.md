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


# Consulo 2

**Q. Consulo has low performance (e.g. freezes) when working on a large project. How do I make it faster?**

A. This may be a memory-related issue. By default memory available to Consulo is limited at 512 Mb on x32 bit OS or 1500 Mb on x64 bit OS. Often when working on a project which is large or has many dependencies Consulo requires more available memory for higher performance.

To see current memory usage enable `Show memory indicator` in `File` > `Settings(Preferences)` > `Appearance` > `Show memory indicator` 

![](http://klikr.org/843f0cef2655e139393575af032c.png)

You can extend the limit by editing file `consulo[x64].vmoptions`(in root directory of 'Consulo', or in 'Consulo.app/Contents' on macOS).
 
Find the line starting with `-Xmx`:

```
-Xmx1500m
```
replace it with the following:

```
-Xmx2048m
```
This will raise available memory limit to 2048 Mb
