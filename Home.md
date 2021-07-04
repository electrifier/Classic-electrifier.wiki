# electrifier Development Wiki

Anyone has to make a start, so I will do with just a collection of links that may become handy.  
>_Last Update: 31.10.2018_

## Friends @ GitHub
* [WindowsRibbon](https://github.com/harborsiem/WindowsRibbon)

## Miscellaneous Acknowledgement
* [Bernhard Elbl: Windows Ribbon For Winforms In Visual Studio 2013](https://bernhardelbl.wordpress.com/2013/11/26/windows-ribbon-for-winforms-in-visual-studio-2013/)

## Release Management
* [GitHub: Release Your Software](https://github.com/blog/1547-release-your-software)
* [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
* [Semantic Versioning](http://semver.org/spec/v2.0.0.html)
* [WiX: A Developer's Guide to Windows Installer XML : Create a Hassle-free Installer for Your Windows Software Using WiX](https://books.google.de/books?id=IxD182o_jQMC&printsec=frontcover&hl=de#v=onepage&q&f=false)

## Visual Studio How Tos
* [MSDN - How to: Reset Your Settings](https://msdn.microsoft.com/en-us/library/ms247075(v=vs.90).aspx)
* [Remove Unused/Dead Code Using Visual Studio](http://www.c-sharpcorner.com/UploadFile/biswapinky/remove-unused-codedead-code-using-visual-studio/)

## C# In General
* [Compiling Apps with .NET Native](https://docs.microsoft.com/en-us/dotnet/framework/net-native/index)
* [StackOverflow.com - #if DEBUG vs. Conditional(“DEBUG”)](https://stackoverflow.com/questions/3788605/if-debug-vs-conditionaldebug)
* [StackOverflow.com - Why does my application crash in release mode but not in debug mode?](https://stackoverflow.com/questions/12124633/why-does-my-application-crash-in-release-mode-but-not-in-debug-mode)
* [Application Settings Overview](https://docs.microsoft.com/en-us/dotnet/framework/winforms/advanced/application-settings-overview)
* [MSDN: Developer code samples - Search](https://code.msdn.microsoft.com/)
* [Duncan Mackenzie - Articles (incl. "Advanced Basics: Creating A Breadcrumb Control")](http://www.duncanmackenzie.net/articles/)

## Windows API Development

### Microsoft Developer Network
* [Windows 7 Features and Windows Forms](https://msdn.microsoft.com/de-de/library/ff356173(v=vs.110).aspx)
* [Shell SDK Samples](https://msdn.microsoft.com/en-us/library/windows/desktop/dd940376(v=vs.85).aspx)
* [Explorer Browser Search Sample](https://msdn.microsoft.com/en-us/library/windows/desktop/dd940358(v=vs.85).aspx)
* [Explorer Browser Custom Contents Sample](https://msdn.microsoft.com/en-us/library/windows/desktop/dd940357(v=vs.85).aspx)
* [ICommDlgBrowser interface](https://msdn.microsoft.com/en-us/library/windows/desktop/bb776141(v=vs.85).aspx)
* [IShellFolderViewCB interface](https://msdn.microsoft.com/en-us/library/windows/desktop/bb774967(v=vs.85).aspx)
* [IFileOperation interface](https://docs.microsoft.com/en-us/windows/desktop/api/shobjidl_core/nn-shobjidl_core-ifileoperation)
* [Windows Ribbon Framework](https://msdn.microsoft.com/en-us/library/windows/desktop/dd371191(v=vs.85).aspx)
* [Windows Ribbon Framework Reference](https://docs.microsoft.com/en-us/windows/desktop/windowsribbon/windowsribbon-reference-entry)
* [Windows Ribbon Framework Samples](https://docs.microsoft.com/en-us/windows/desktop/windowsribbon/windowsribbon-samples-entry)
* [Reconfiguring the Ribbon with Application Modes](https://docs.microsoft.com/en-us/windows/desktop/windowsribbon/ribbon-applicationmodes)

### Undocumented Windows API-stuff
* [WineHQ: ShlObj.h - SHCreateShellFolderViewEx callback messages](https://source.winehq.org/source/include/shlobj.h#0842)
* [Google Drive Shell Extension: ShellFolderViewCBHandler.cpp - SHCreateShellFolderViewEx callback messages](https://github.com/google/google-drive-shell-extension/blob/master/DriveFusion/ShellFolderViewCBHandler.cpp)

# Getting Windows 7 SDK Samples

Many people, including me, upgraded to Windows 10. The Windows 10 SDK, however, does not contain all those nice native UI SDK-Samples from Windows 7 SDK (...or I just didn't find them). Since many native Windows SDK-Documents still refer to those Samples, getting them onto your machine would become handy.

Sadly, trying to install Windows 7 SDK on Windows 10-Machines won't work cause of .NET-framework version conflicts. But you can still install those samples standalone by following these steps:

* Download [Microsoft Windows SDK for Windows 7 and .NET Framework 4 (ISO)](https://www.microsoft.com/en-us/Download/confirmation.aspx?id=8442) from Microsoft
* Extract the contents of the ISO-File to a folder (or burn to CD)
* Directly execute `Setup\WinSDKSamples\WinSDKSamples_x86.msi`

Done. If everything worked fine you can find the samples in folder `C:\Program Files (x86)\Microsoft SDKs\Windows\v7.1\Samples`. Another option is to browse them on [github.com/Microsoft/Windows-classic-samples](https://github.com/Microsoft/Windows-classic-samples)