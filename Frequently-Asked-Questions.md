#### Consulo show error `'platform' directory is not found`

If you set as External Editor inside **UnityEditor** - you need install plugin for UnityEditor. Visit this page https://github.com/consulo/UnityEditorConsuloPlugin/blob/master/README.md

---
#### Consulo has low performance (e.g. freezes) when working on a large project. How do I make it faster?

This may be a memory-related issue. By default memory available to Consulo is limited at 512 Mb on x32 bit OS or 1500 Mb on x64 bit OS. Often when working on a project which is large or has many dependencies Consulo requires more available memory for higher performance.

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
