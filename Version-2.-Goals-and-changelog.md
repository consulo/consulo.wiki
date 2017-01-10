## Main goals
 * Fully migrate to new domain **consulo.io**
 * Rewrite all web services
   * Migrate from Vulcan to Jenkins
   * Write & Migrate to new error reporter
   * Write & Migrate to new plugin & platform repository
   * Write service for cloud setting storage (not done)
 * Massive code cleanup in all organization.

## Web services
 * **https://consulo.io** main site
 * **https://ci.consulo.io** Jenkins
 * **https://hub.consulo.io** user area service
    * **https://hub.consulo.io/repo** platform & plugin repository
    * **https://hub.consulo.io/dash** user access to error reports (settings, etc in future)

## Short list of changes

### Platform
 * Support for auto-updates https://github.com/consulo/consulo/issues/112
 * Support for plugins advertisement https://github.com/consulo/consulo/issues/61

### Unity
  * Support method references inside special Unity methods https://github.com/consulo/consulo-unity3d/issues/98
  * Debugger hung. https://github.com/consulo/consulo-dotnet/issues/72
  * Double click on error message in Unity console gets you to "+1" line https://github.com/consulo/consulo-unity3d/issues/96
  * Consulo not start on double click https://github.com/consulo/UnityEditorConsuloPlugin/issues/6
Some others
 * Cannot debug Coroutines https://github.com/consulo/consulo-unity3d/issues/91
 * Debugging - Code Selection Debug Tooltips are not showing up https://github.com/consulo/consulo-unity3d/issues/88

### C# 
 * Commenting at first line https://github.com/consulo/consulo/issues/243
 * Initial support for C# 7

### Java
 * Initial support for Java 9 (without compiler support)