[This document is in development]

<!-- Disclaimer!
This document is currently in development. Before contributing, please read the following guidelines and contact author if necessary -->

<!-- Instruction: How do I report a bug in Consulo -->
<!-- Target audience: Consulo users that experience a problem with using Consulo -->
<!-- Document purpose: help users make better bug reports. -->
<!-- Client: Consulo developers -->
<!-- Author: nick.volynkin@gmail.com -->
# How do I report a bug in Consulo.
## Why to report bugs?
Reporting bugs is your contribution to the open-source community and in particular, to the Consulo IDE development.
If your bug report is effective, chances are higher that it will get fixed. This instruction will help you make a most effective bug report.
## How to report bugs?
Consulo uses GitHub Issue Tracker to keep tracks of bugs and their fixes. This page will guide you through the steps required to file a good and detailed report.

## Determine if the bug is really a bug
You should not file the issue, if you are:
* Requesting support. If you have questions on installing or setting up Consulo, there's a [guide on getting support](https://github.com/consulo/consulo/wiki/Getting-support) for you.
* Proposing a new feature or idea. In this case do the same instructions as for a bug, but add a “[Feature proposal]” to the issue header.

## Check if you are using the latest version
Please check if you are using the latest commit. If not, upgrade and check if the bug still exists. You can always get the latest version on the [Downloads page](https://github.com/consulo/consulo/wiki/Downloads).

## Perform a survey of your problem
* What exactly has happened? If it's possible, make a screenshot.
* Can you reproduce the bug?
    * If you have the code that produces the bug, save it.
    * If there's an action sequence that leads to an unexpected outcome, write it down.
* Is there an error with a stacktrace? Save the stacktrace.

## Determine the right category for your problem
The following links lead to the appropriate issue trackers for your problem. (All entries are sorted alphabetically and list several naming variants for better searching.) <br>
Pick the first item in the list that best describes your problem and open it in a **new browser tab**. <br>

1. Is it connected to the [Consulo installation, preferences or GUI](https://github.com/consulo/consulo/issues)?
2. Is it connected to a certain framework?
    * [dotnet, .Net](https://github.com/consulo/consulo-dotnet)
    * [JUnit](https://github.com/consulo/consulo-junit/issues)
    * [NodeJS] (https://github.com/consulo/consulo-nodejs/issues)
    * [TestNG] (https://github.com/consulo/consulo-testng/issues)
    * [Unity3d] (https://github.com/consulo/consulo-unity3d/issues)
2. Is it connected to a language? (refactoring, reformat, highlighting, parsing, resolving dependencies etc.)
    * [Csharp, C#](https://github.com/consulo/consulo-csharp/issues)
    * [CSS](https://github.com/consulo/consulo-css/issues)
    * [Erlang] (https://github.com/consulo/consulo-erlang/issues)
    * [Groovy](https://github.com/consulo/consulo-groovy/issues)
    * [Java] (https://github.com/consulo/consulo-java/issues)
    * [JavaScript](https://github.com/consulo/consulo-python/issues)
    * [Lua] (https://github.com/consulo/consulo-lua/issues)
    * [Napile] (https://github.com/consulo/consulo-napile/issues)
    * [PHP](https://github.com/consulo/consulo-php/issues)
    * [Python](https://github.com/consulo/consulo-python/issues)
    * [Ruby] (https://github.com/consulo/consulo-ruby/issues)
    * [SQL (no issues!)] (https://github.com/consulo/consulo-sql) 
    * [Twig](https://github.com/consulo/consulo-twig/issues)
    * [XML](https://github.com/consulo/consulo-xml/issues)
3. It is connected to a Consulo plugin or tool?
    * [Handlebars] (https://github.com/consulo/consulo-handlebars/issues)
    * [Java Coverage Agent](https://github.com/consulo/consulo-java-coverage-agent/issues)
    * [BNF Grammar Kit](https://github.com/consulo/consulo-bnf/issues)
    * [Maven](https://github.com/consulo/consulo-maven/issues)
    * [UI Designer](https://github.com/consulo/consulo-ui-designer/issues)

Search for the issue on the page you just opened. Your problem may be already tracked. If you have found an issue for your problem:

* If it is closed, there's may be a solution. Try using it.
    * If that doesn't help, add a new comment and reopen the issue.
* If it's open, you can
    * Add your data in a new comment.
    * Add a "+1" comment to indicate the importance of the issue. This also subscribes you to the current issue. 
    * Hit [subscribe] button on the right to subscribe to the current issue. 

If you have not found an issue for your problem, create a new one and provide the information that you've gathered on the previous step.







