#### If you read this - please note, this article is draft, and wrote with many errors

# start of 2013
Three year ago i started Consulo ([first commit](https://github.com/consulo/consulo/commit/03258fe65008cbc31e6dd9ea23b7a22090351982)).

First of all i wanted to create IDE where i will work all day, without opened two(or more) IDE instances. My primary IDE was IDEA(7 or 8), but it was only for Java. I worked with C#(or C++) in VS too. It was really painful - trying setup different IDEs for one style.

Sometimes i catch some painful bugs in closed plugins. And waited few month for next versions with fix. At that moment i really became "hater" of closed source.

When JetBrains opened IDEA 9, i was really thankful for that. At that moment i tried write more powerful plugins for IDEA. And i found some problems of IDEA:

* Micro IDEs. When you write a IntelliJ plugin, and want cover IDEA + Micro IDE you need write "badcode" for it. It's because IntelliJ platform don't known anything about IDEs - and you need always handle different platforms by own code. IDEA for example have more powerful **Project Stucture** window and you can provide self settings in it, but micro IDEs don't have it, and *dance as you wish*.

* Java inside platform code. At 2013(and today 2016) - java implementation packed in platform jar. And that not bad. But. All class names are legacy, and don't have prefix(or suffix) **java**. And you can't say where *java* implement and where *platform*. Furthermore **java impl** provided few bad hacks inside platform - and you can't change it.

* Not flexable module settings. Bad guys aka **ModuleTypes** & **Facets** & **Frameworks**. All modules in IDEA have **type**. It can be for example **Java module** or **Plugin Module**(idea plugin dev module). Oh wait, what you mean **Plugin Module**? It's a **Java module** with **intellij classpath**. But in IDEA - it's own substance. And when you write some **java** extend plugin you need write check like this:
 ```
 if(type.equals("JAVA_MODULE") || type.equals("PLUGIN_MODULE") 
   return true;

 return false
 ```
But, anybody can create own type with Java - and will lose all support handled with _JAVA_MODULE_ check. Facets was created to fix this problem (and others). But **Java** implement was not rewrited intro new API. Later JB introduced **Frameworks** as replacement of **Facets**. But they stopped at midway. And now we have a zoo of many module extensible api

* SDKs. At 2013(and today 2016) - every module can have only one SDK, as example java module - JDK. But we live in not ideal world, where that not work. For example Android module contains JDK + ADK(android developer kit), and now IDEA created two-faced SDK (inherit java, but looks like Android). That not bad - but not good too, for example when you have **three** SDKs in module. This way is really bad, and not changed in years - because platform code depend on it.

* Missed documentation (its now documentation is more powerful). Sometimes you have few roads for implement feature. Almost all Jetbrains plugin examples is really bad, their way(for example reference implement) is not used in real life.

* and more

# end of 2013
When i created stable version of Consulo, i started working on C# plugin.

# end of 2016
I stabilized Consulo(and their plugins) and decided to get grid of my legacy code and services. At this moment i started **2.0** version.
And now you can see new domain **consulo.io**
