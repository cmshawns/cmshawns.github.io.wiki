## Windows

### Use [Chocolatey](https://chocolatey.org) to install core apps

```cmd
cinst sysinternals gow conemu flashplayeractivex flashplayerplugin javaruntime 7zip 7zip.commandline putty PartitionAssistant winscp ccleaner ransack MonoSnap poweriso speccy vlc notepadplusplus notepad2-mod FileTypesMan paint.net LinkShellExtension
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

+ Firefox
+ Google Chrome
+ AxCrypt (if file shredding is the only feature you're interested in, this is not needed if `avgantivirusfree` was installed)
+ Nirsoft's MyUninstaller
+ WinMTR

