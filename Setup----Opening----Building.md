### List of required plugins
 * Java
 * Xml
 * Properties
 * Plugin DevKit
 * Lombok
 * Groovy (*only for consulo-groovy repo*)
 * Scala (*only for consulo-scala repo*)
 * Ruby (*only for consulo-ruby repo*)
 * UI Designer

### Sdks
 * need register JDK6(or JDK7) as JDK with name `1.6`, and add `JDK_HOME/lib/tools.jar` to classpath. (this is need?)
 * need register JDK7 as JDK with name `1.7`, and add `JDK_HOME/lib/tools.jar` to classpath.
 * need register Consulo as Consulo SDK with name `Consulo 1.SNAPSHOT`

### Opening projects & building

Click `Actions -> Open project` and select dir of project.

Sometimes plugins have depend on other plugins. You can see in plugin repo in README.md

![Build Status](http://must-be.org:8080/vulcan_web/statusImage?name=consulo-lombok)

That why - u need first build depend plugins and then develop targeting plugin(`consulo` is not plugin, ignore it). When u build dep plugin, u need copy childs of `{DEP_PROJECT_DIR}/out/artifacts/dist` to `{TARGET_PROJECT_DIR}/dep` dir. It ill look like: 

 * consulo-lombok/
   *  dep/ 
      *  java/
      *  maven/    


### Build  

All projects of `consulo` organ. have artifact `dist`. All plugins with depend plugins - have artifact `plugin` + `dist`

`dist` artifact - build project, in `{PROJECT}/out/artifacts/dist` and plugin ready to deploy or send to somebody

`plugin` artifact - have inside copy of `dist` and copy of `dep` directory. It used for running, when plugin have depends.