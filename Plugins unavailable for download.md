<!-- Warning!
This document is currently in development. Before contributing, please read the following guidelines and contact author if necessary -->

<!-- Name: Plugins unavailable for download -->
<!-- Type: Instruction -->
<!-- Target audience: Consulo users that experience a problem with installing plugins for Consulo -->
<!-- Document purpose: Help users understand why plugins can't be downloaded at certain time. Help users check if plugins are already available. -->
<!-- Client: Consulo developers -->
<!-- Author: nick.volynkin@gmail.com -->

## What is the problem?
Sometimes latest plugin builds are unavailable for download. This may happen when:

* The build server had not built the latest sources yet. Building interval is around 10 minutes.
* The webserver had not dropped the plugin cache yet. Cache drop interval is around 30 minutes.

## What is the exact name of that plugin?
Plugin name usually starts with "consulo-". In this document %plugin-name% stands for the name of plugin that is unavailable for download.

## How do I check if plugin is available for download?

**Note:** 
Screenshots in this instruction were made for "consulo-csharp" plugin. Its current build number was 174 and revision number started with 4f2ca0. These numbers will be different in your case.

### Step 1.
Go to the [build server page] (http://must-be.org/vulcan). In the table find the row with %plugin-name% in it. Find and save (or remember) the following data from this row:

* build number (column 3)
* revision number (column 4, 6 digits is enough to distinguish)
![](http://klikr.org/79269aa3638be83fc6311399c7d1.png)

### Step 2.
Go to the [repository](https://github.com/consulo) of %plugin-name% (usually consulo/%plugin-name%). Open the issues page. Look at the last commit. It has a hash code, as shown below. 
![](http://klikr.org/c0a0aed117a027e0a7e83fd18ec5.png)

* If this hash code is equal to the revision number from step (1), the build server had already built the latest sources. Proceed to next step.
* Otherwise, please wait for up to 10 minutes while the build server builds the latest sources. Then repeat this step.

### Step 3.
Open the [Consulo plugins list (XML)](http://must-be.org/consulo/plugins/list). Search for the following pattern in this document: ``` <build-project>%plugin-name%</build-project>```. Just above it there is a ```<version>%build-number%</version>``` tag.

![](http://klikr.org/390329aa0779bf63785f371e11ac.png)

* If this build number is equal to the build number from step (1), the %plugin-name% is now available for download.
* Otherwise, please wait for up to 30 minutes. Then repeat this step.


### If this doesn't solve the problem.
If this instruction doesn't solve the problem, please [make a bug report](https://github.com/consulo/consulo/wiki/How-do-I-report-a-bug-in-Consulo). Remember to choose the repository that corresponds to the troubled plugin.


<!-- #old
Sometimes - plugins don't have last builds for downloading. Because at website cache is not dropped, or build server is not builded last sources.
For checking it u need go to:

1. Build Server, and found commit hash code of last build:
![](http://klikr.org/79269aa3638be83fc6311399c7d1.png)

2. Go to repo at Consulo organization and open commit list:
![](http://klikr.org/c0a0aed117a027e0a7e83fd18ec5.png)
**If 7x code if equal - that mean build server already builded last sources**

3. And then u need check plugin repo for downloading at [website](http://must-be.org/consulo/plugins/list). It ill show XML file, search your project name:

![](http://klikr.org/390329aa0779bf63785f371e11ac.png)

**And u ill see build number, if it equal to number at build server, u can download last plugin build**

## Webserver time for drop plugin cache is about 30 minutes. 
## Build server tick is 10 minutes
-->
