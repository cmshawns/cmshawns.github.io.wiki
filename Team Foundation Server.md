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