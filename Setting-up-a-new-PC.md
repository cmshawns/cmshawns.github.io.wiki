## Windows

### Use [Chocolatey](https://chocolatey.org) to install core apps

```bat
cinst sysinternals gow conemu flashplayeractivex flashplayerplugin javaruntime 7zip 7zip.commandline putty PartitionAssistant winscp ccleaner ransack poweriso speccy vlc notepadplusplus notepad2-mod FileTypesMan paint.net LinkShellExtension
```

To install virus protection:

```cmd
cinst microsoftsecurityessentials
```

or, if setting up a WindowsXP box (apparently, Microsoft Security Essentials will no longer install on XP):

```cmd
cinst avgantivirusfree
```

### Additional core utilities

+ [Firefox](http://getfirefox.com)
+ Google [Chrome](https://www.google.com/chrome/browser/)
+ [Foxit Reader](http://www.foxitsoftware.com/Secure_PDF_Reader/)
+ [AxCrypt](http://www.axantum.com/axcrypt/) (if file shredding is the only feature you're interested in, this is not needed if `avgantivirusfree` was installed)
+ Nirsoft's [MyUninstaller](http://www.nirsoft.net/utils/myuninst.html)
+ [WinMTR](http://winmtr.net/)
+ [DigestIT 2004](http://www.colonywest.us/digestit/)

### Install Dev Tools

Using Chocolatey:

```
cinst linqpad4 winmerge NuGet.CommandLine ScriptCS git gitextensions poshgit expresso StarUML markdownpad2 fiddler4 queryexplus xmlstarlet HeidiSQL pandoc pandocpdf logparser logparser.lizardgui GitScc Pencil

baretail err HxD IcoFx prototyper sqlcop SQLSentryPlanExplorer
```

### Additional dev installs

+ JDK