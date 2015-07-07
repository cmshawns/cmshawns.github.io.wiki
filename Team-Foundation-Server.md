## Unshelve to a different location

```cmd
tfpt unshelve "Name of shelveset" /migrate /source:$/path/to/source /target:$/path/to/target
```

### Reference

+ [Unshelving a Shelveset to a Different Branch in TFS](http://blogs.msdn.com/b/ukadc/archive/2009/10/01/unshelving-a-shelveset-to-a-different-branch-in-tfs.aspx) (MSDN Blogs - Oct 2009)

## Export a Query definition

To save a Work Item Query definition (not the results), so that it can be shared with others:

1. Open the query for editing in Visual Studio
2. **File** -> **Save As**
3. Select either a location on the TFS server or a file to save the query to. (The file extension is _.wiq_)

## Ignore NuGet packages

### Option 1:

First, tell TFS to ignore the `packages` folder with a `.tfignore` file in the solution's root folder:

```
\packages
```

Then disable NuGet's source control integration with a `.nuget\NuGet.config` file - also in the solution's root folder:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <solution>
    <add key="disableSourceControlIntegration" value="true" />
  </solution>
</configuration>
```

I've also had problem getting TFS to recognize a `.tfignore` file unless I'm working in a local [workspace](https://msdn.microsoft.com/en-us/library/ms181383.aspx).

#### Reference

+ _[TFS/VS 2013 - Ignore ALL NuGet packages](http://stackoverflow.com/a/28682534/1058872)_ on StackOverflow

### Option 2:

[_Cloak_ the `packages` folder](http://www.xavierdecoster.com/post/2011/10/17/tell-tfs-not-to-add-nuget-packages-to-source-control).
