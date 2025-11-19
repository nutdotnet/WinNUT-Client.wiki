- [Visual Basic.NET](https://learn.microsoft.com/en-us/dotnet/visual-basic/)
- [.NET Framework](https://learn.microsoft.com/en-us/dotnet/framework/get-started/overview) [4.8](https://learn.microsoft.com/en-us/dotnet/framework/install/versions-and-dependencies#net-framework-48)
- [Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/releases/2022/compatibility) is the preferred environment for development
  - Download the [Community edition](https://visualstudio.microsoft.com/vs/older-downloads/#visual-studio-2022-and-other-products) for free. Install recommended extensions as needed for your purposes.

# Goals
* MVC design adherence
* Modularization
* Separate worker and GUI threads
* Use DataBinding when possible

# IDE Extensions
- [Microsoft Visual Studio Installer Projects 2022](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2022InstallerProjects) - *Build MSI Installers. Not necessary unless you're creating a distribution/release.*
- [Multilingual Application Toolkit v.4.2.4](https://web.archive.org/web/20250914224729/https://marketplace.visualstudio.com/items?itemName=dts-publisher.mat2022) - *Useful extension for previewing translations in WinNUT. Not required for contributing translations. See [Localization](#localization).*

## Useful
- [Stack Trace Explorer 2019/2022](https://marketplace.visualstudio.com/items?itemName=SamirBoulema.StackTraceExplorer) - *View stack traces in Visual Studio from the pasted contents of a stack trace.*
- [Focus](https://marketplace.visualstudio.com/items?itemName=vmatuzau.focus) - *Save and load your open Visual Studio tabs. Useful for when you need to switch to another branch, and want to stash your progress in the current branch with notes on what you were doing at the time.*

# Build & Release Procedure
The Assembly version is automatically incremented, as defined in `SharedAssemblyInfo.vb`. The build number is automatically set as the number of days since January 1 2000, and the revision is the number of seconds since midnight divided by two. Major and minor versions are determined manually.

## Procedure
Manual releasing is done after desired branches have been merged into the current Dev branch.

1. Make a build with the (Pre)Release configuration
  a. Version information is no longer statically specified. Use `msbuild -p:"Configuration=[configuration string];Version=[major.minor version].*" .\WinNUT_V2.sln` to build instead.
2. Confirm the version of the client assembly
3. Edit the properties of the `WinNUT-Setup` project:
    * Update `Version` to the *major.minor.build* of the built client assembly
    * Let the `Product` and `PackageCode` fields be regenerated automatically when prompted
    * Go down the *Detected Dependencies* list in the Solution Explorer, and Exclude any the .NET assemblies that it decided to include
4. Commit the Setup project changes (and any other uncommitted changes) in git
5. Make sure the Setup project is built with the latest modifications
6. Test an MSI upgrade with the built installer on the developer's system
7. Uninstall WinNUT, then reinstall the previous version (downloading from GitHub if necessary)
8. Tag and push the commit with the version in the format **v***major.minor.build*.
9. Compress the contents of the WinNUT Client output, giving the archive file a name including the word **NoInstaller**.
10. Generate a new release on GitHub, generate release notes and add other details as necessary.
11. Upload the archive and the generated Setup.msi file.
12. After publishing the release, test an update from the previous version of WinNUT on the developer's machine to verify automatic update functionality.

# Technologies
## Localization
WinNUT uses the [Multilingual App Toolkit](https://web.archive.org/web/20250509180943/https://learn.microsoft.com/en-us/windows/apps/design/globalizing/mat-announcements) as a part of the Globalization and localization process for .NET applications. If you're interested in contributing translations, please see [[Translations]].

### Resources
* [Globalizing Windows Forms applications](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/advanced/globalizing-windows-forms?view=netframeworkdesktop-4.8)
* [Globalize and localize .NET applications](https://learn.microsoft.com/en-us/dotnet/core/extensions/globalization-and-localization)
* [Walkthrough: Localizing Windows Forms](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2010/y99d1cd3(v=vs.100))

## UI
[Windows Forms](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/?view=netframeworkdesktop-4.8) is the toolkit from Microsoft for creating UI applications in Windows. There are many design patterns for Windows Forms, but the WinNUT project will try to standardize on an MVC pattern, and likely shift between passive views and supervising controllers as convenient. The goal will be to take advantage of the tools provided by Microsoft.

[WinNUT's mascot](https://github.com/nutdotnet/WinNUT-Client/blob/dev-2.3/WinNUT_V2/images/Jpg/ups.jpg) has a distinct gradient-based design. Combined with the use of Windows Forms, WinNUT will standardize on the Windows XP-era icons included in the [Visual Studio 2005 Icon pack](https://archive.org/details/vs-2005-image-library).

### Resources
* **Microsoft Learn** [*Windows Forms documentation*](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/?view=netframeworkdesktop-4.8)
* **Microsoft Learn** [*Windows Forms Data Binding*](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/windows-forms-data-binding?view=netframeworkdesktop-4.8)
* **BlogSpot, aviadezra** [*MVP-VM Design Model, Design Codes*](http://aviadezra.blogspot.com/2009/08/mvp-mvvm-winforms-data-binding.html)
* **SoftwareEngineering** [*How to properly structure a project in winform?*](https://softwareengineering.stackexchange.com/questions/144423/how-to-properly-structure-a-project-in-winform)
* **Microsoft Learn** [*Walkthrough: Debug Custom Windows Forms Controls at Design Time*](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/walkthrough-debugging-custom-windows-forms-controls-at-design-time?view=netframeworkdesktop-4.8)
* **BlogSpot, aviadezra** [*Twisting the MVC Triad - Model View Presenter (MVP) Design Pattern*](http://aviadezra.blogspot.com/2007/07/twisting-mvp-triad-say-hello-to-mvpc.html#_ednref3)
* **Microsoft Learn** [*Win32 User Experience Design Guidelines*](https://learn.microsoft.com/en-us/windows/win32/uxguide/guidelines)

## Framework
- **Microsoft Learn** [.NET Framework development guide](https://learn.microsoft.com/en-us/dotnet/framework/development-guide) - *Broad overview of different features of the .NET Framework*



