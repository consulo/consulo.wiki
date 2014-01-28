### List of required plugins
 * Java
 * Xml
 * Properties
 * DevKit
 * Lombok
 * Groovy (*only for consulo-groovy plugin*)
 * Scala (*only for consulo-scala repo*)
 * UI Designer

### Sdks
 * need register JDK6(or JDK7) as JDK with name `1.6`, and add `JDK_HOME/lib/tools.jar` to classpath. (this is need?)
 * need register JDK7 as JDK with name `1.7`, and add `JDK_HOME/lib/tools.jar` to classpath.
 * need register Consulo as Consulo SDK with name `Consulo 1.SNAPSHOT`

### Opening projects & building

Click `Actions -> Open project` and select dir of project.

Sometimes plugins have depend on other plugins. You can see in module setup, librarties ill named like `consulo:PLUGIN_NAME`:

`image TODO`

If u found this depend. Create `dep` directory in root of project, and copy depend plugins. For example if u have like:

 `consulo:Java` - it ill look like `dep/java` dir.

