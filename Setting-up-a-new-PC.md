## Windows

### Use [Chocolatey](https://chocolatey.org) to install core apps

```
cinst sysinternals gow conemu flashplayeractivex flashplayerplugin javaruntime 7zip 7zip.commandline putty PartitionAssistant winscp ccleaner ransack poweriso speccy vlc notepadplusplus notepad2-mod FileTypesMan paint.net LinkShellExtension PureTextPlus
```

After install:

* Run `LinkShellExtension` config

To install virus protection:

```
cinst microsoftsecurityessentials
```

or, if setting up a WindowsXP box (apparently, Microsoft Security Essentials will no longer install on XP):

```cmd
cinst avgantivirusfree
```

### Additional core utilities

The following applications are available via Chocolatey, but have their own update mechanisms, which should install updates faster than your manually schedule of using Chocolatey to install updates.

+ [Firefox](http://getfirefox.com)
+ Google [Chrome](https://www.google.com/chrome/browser/)
+ [Foxit Reader](http://www.foxitsoftware.com/Secure_PDF_Reader/)

The following software does not yet have a Chocolatey package available:

+ [AxCrypt](http://www.axantum.com/axcrypt/) (if file shredding is the only feature you're interested in, this is not needed if `avgantivirusfree` was installed)
+ Nirsoft's [MyUninstaller](http://www.nirsoft.net/utils/myuninst.html)
+ [WinMTR](http://winmtr.net/)
+ [DigestIT 2004](http://www.colonywest.us/digestit/)

### Install Dev Tools

Using Chocolatey:

```
cinst linqpad4 winmerge NuGet.CommandLine ScriptCS git poshgit expresso StarUML fiddler4 queryexplus xmlstarlet HeidiSQL pandoc pandocpdf logparser logparser.lizardgui Pencil mingw baretail err HxD prototyper SQLSentryPlanExplorer dotPeek SourceTree NugetPackageExplorer
```

Includes the following:

* LINQpad, dotPeek and ScriptCS
* WinMerge
* NuGet command-line and [Package Explorer](https://npe.codeplex.com)
* mingw, git, poshgit and SourceTree
* Fiddler
* HeidiSQL, queryexplus and SQL Sentry
* baretail, logparser and LizardGUI
* Pencil, StarUML and prototyper
* err
* HxD

### Additional dev installs

+ [CuteMarkEd](http://cloose.github.io/CuteMarkEd/) - my favorite [markdown](http://daringfireball.net/projects/markdown/) editor.
+ WinMerge plugins
    + [xdocdiff](http://freemind.s57.xrea.com/xdocdiffPlugin/en/index.html) adds support for comparing MS Office documents.
+ [Java 7 Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
+ [Windows SDK](http://www.microsoft.com/downloads/details.aspx?FamilyID=c17ba869-9671-4330-a63e-1fd44e0e2505&displaylang=en) for Windows 7 ([ISO](http://www.microsoft.com/downloads/details.aspx?familyid=71DEB800-C591-4F97-A900-BEA146E4FAE1&displaylang=en)) - you shouldn't need this if you've installed Visual Studio

### Windows Server (as a workstation)

1. Enable _Windows Desktop Search_ (for Outlook, etc.) - **Server Manager -> Features -> Windows Search**
2. [Install Desktop Experience On Windows Server 2012](http://blogs.technet.com/b/rmilne/archive/2013/07/11/install-desktop-experience-on-windows-server-2012.aspx)