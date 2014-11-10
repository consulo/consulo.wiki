Sometimes - plugins dont have last builds for downloading. Because at website cache is not dropped, or build server is not builded last sources.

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
