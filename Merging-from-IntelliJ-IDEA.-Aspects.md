 * `com.intellij.psi.impl.source.tree.CompositeElement#createPsiNoLock` - new body
 * `com.intellij.openapi.vfs.impl.local.FileWatcher#isUpToDate`  - removed
 * `com.intellij.codeInsight.editorActions.TypedHandler#indentOpenedBrace` - public modifier
 * `com.intellij.ide.structureView.newStructureView.StructureViewComponent#addCustomActions` - new method
*  `com.intellij.execution.impl.RunConfigurable.MyToolbarAddAction#getTypesToShow` - 

```     
        if (applicableTypes.size() < allTypes.length - 3) {
          return applicableTypes;
        }
``` 
removed