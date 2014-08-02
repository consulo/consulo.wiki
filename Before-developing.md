Before start develop with Consulo IDE you should read this article and be sure that you done all steps in this article. 
If you familary with Intellij IDEA, you easy make all below steps.

### 1. Install all required(!) plugins for developing

1.1 Click `File -> Settings -> Plugins`. Click button `Browes Repository`. 

1.2 In list of plugins choose next plugins and click `[Install plugin]` button in right bar:
 * Consulo Plugin DevKit
 * Groovy (*only for consulo-groovy repo*)
 * Scala (*only for consulo-scala repo*)
 * Ruby (*only for consulo-ruby repo*)

1.3 Then click buttons `[close]` and `[OK]`. IDE automaticly install all chosen plugins and will restart itself.

### 2. Install all required(!) SDKs fro developing
2.1 First You should be sure that you install **Java** plugin before do this step

2.2 Click `File -> Project Settings`

2.3 Choose `Bundles` in `Global Settings`

2.4 Click on 'Plus' and choose `JDK`.

2.5 Choose path to JDK on your PC. Better to use JDK 1.7 or newer because some of plugins don't compile with JDK 1.6 and older. 

NOTE: Change JDK name to 1.6 to not change `modules.xml` file.

2.6 Click on 'Plus' and choose `Consulo Plugin SDK`.

2.7 Choose path to direcoty where you installed Consulo IDE. (Consulo is the Consulo Plugin SDK itself)

NOTE: Consulo SDK should has name as 'Consulo 1.SNAPSHOT'

2.8 Click `[Apply]` and `[OK]`

![Bundles](http://klikr.org/ecdf78521c854696220370b06b43.gif)

### Opening projects & building

Click `Actions -> Open project` and select dir of project.

Most of plugins have dependes on other plugins. You can see the list of plugins in `README.md` file in plugin repository.
  
![Build Status](http://must-be.org/vulcan/statusImage?name=consulo-lombok)

For downloading dependencies, right on project dir and select 'Download/Update Dependencies'

![Dependencies](http://klikr.org/ba35c4bae4a237ea9ddb6edef535.gif)

### Build  

All projects of `consulo` organ. have artifact `dist`. All plugins with depend plugins - have artifact `plugin` + `dist`

`dist` artifact - build project, in `{PROJECT}/out/artifacts/dist` and plugin ready to deploy or send to somebody

`plugin` artifact - have inside copy of `dist` and copy of `dep` directory. It used for running, when plugin have depends.

![Artifacts](http://klikr.org/d43f740c13401cae35fe8889fc3b.gif)
