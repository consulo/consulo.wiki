Before start develop with Consulo IDE you should read this article and be sure that you done all steps in this article. 
If you familary with Intellij IDAE, you easy make all below steps.

### 1. Install all required(!) plugins for developing

1.1 Click `File -> Settings -> Plugins`. Click button `Browes Repository`. 

1.2 In list of plugins choose next plugins and click `[Install plugin]` button in right bar:
 * Java
 * Xml
 * Properties
 * Plugin DevKit
 * Lombok
 * Groovy (*only for consulo-groovy repo*)
 * Scala (*only for consulo-scala repo*)
 * Ruby (*only for consulo-ruby repo*)
 * UI Designer

1.3 Then click buttons `[close]` and `[OK]`. IDE automaticly install all chosen plugins and will restart itself.

### 2. Install all required(!) SDKs fro developing
2.1 First You should be sure that you install **Java** plugin before do this step

2.2 Click `File -> Project Settings`

2.3 Choose `Bundles` in `Global Settings`

2.4 Click on 'Green Plus' and choose `JDK`.

2.5 Choose path to JDK on your PC. Better to use JDK 1.7 or newer because some of plugins don't compile with JDK 1.6 and older. 

NOTE: Change JDK name to 1.6 to not change `modules.xml` file.

2.6 Click on 'Green Plus' and choose `Consulo Plugin SDK`.

2.7 Choose path to direcoty where you installed Consulo IDE. (Consulo is the Consulo Plugin SDK itself)

NOTE: Consulo SDK should has name as 'Consulo 1.SNAPSHOT'

2.8 Click `[Apply]` and `[OK]`

### Opening projects & building

Click `Actions -> Open project` and select dir of project.

Most of plugins have dependes on other plugins. You can see the list of plugins in `README.md` file in plugin repository.
  
![Build Status](http://must-be.org:8080/vulcan_web/statusImage?name=consulo-lombok)

For build plugin first of all you should add to `{TARGET_PROJECT_DIR}` on your PC next directory:
* {TARGET_PROJECT_DIR}/
 * dep/

and into `dep/` directory you should copy dependes plugins.
You may get it from `{~|USER_HOME}/.ConsuloData/config/plugins/` directory or if you don't install this plugins or they aren't in plugins repositories you should clone git repositories and make it from source.

### Build  

All projects of `consulo` organ. have artifact `dist`. All plugins with depend plugins - have artifact `plugin` + `dist`

`dist` artifact - build project, in `{PROJECT}/out/artifacts/dist` and plugin ready to deploy or send to somebody

`plugin` artifact - have inside copy of `dist` and copy of `dep` directory. It used for running, when plugin have depends.