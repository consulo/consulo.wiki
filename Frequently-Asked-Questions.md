<!-- Disclaimer!
This document is currently in development. Before contributing, please read the following guidelines and contact author if necessary -->

<!-- Type: FAQ page -->
<!-- Target audience: new and experienced users of Consulo -->
<!-- Document purpose: provide instructions on most common issues with Consulo installation and setup -->
<!-- Client: Consulo developers -->
<!-- Author: nick.volynkin@gmail.com -->

Memory limits. For default Consulo have memory limit 512 mb(and 750 for x64 bit). But often(when u have big projects or too many dependencies) - this limit will provide perfomance issue(freeze for few seconds). You can watch memory usage when enabled *Show memory indicator* in *File* -> *Settings(Preferences)* -> *Appearance* -> *Show memory indicator*

![](http://klikr.org/843f0cef2655e139393575af032c.png)

You can extend limit by editing file **consulo[x64].vmoptions** in **bin** directory (**Applications/Consulo.app/Contents/bin** for MacOS)

And change this line

```
-Xms128m
-Xmx750m
```
to
```
-Xms128m
-Xmx1024m
```

It will give 1 Gb memory for application