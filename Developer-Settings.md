## Git 
Setting up your user information  
```git config --global user.email "me@here.com"```  
```git config --global user.name "My Name (UTF-8 characters allowed)"```  
Avoiding commits such as [Merge commit](https://github.com/Softhouse/jargo/commit/c1218a4e1cacc30f2d869cf295961ee6a8f064eb) (it makes you use rebase by default instead of merge)  
```git config branch.master.rebase true```  

## Eclipse
See [Plugins](https://github.com/Softhouse/jargo/blob/master/config/eclipse.txt)  
Set up workspace mechanic to use [config/workspace-mechanic-tasks](https://github.com/Softhouse/jargo/tree/master/config/workspace-mechanic-tasks). Versioning how to edit code together with the code makes it easy to edit code in an old branch with the settings that was used then. This avoids big diffs when only fixing small things.  

## Building with maven:
```bash
mvn -o -T 1C -am -pl jargo install #-o can only be used the second time you build (offline mode)
```