# New Developers
Welcome to the WinNUT project, and thank you for your interest in contributing. The project is constantly evolving, and new procedures or standards may be introduced at any time. See below for the most current information.

### Development Environment Setup

This project is built for .NET Framework 4.8, which is supported up to [Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/releases/2022/compatibility).

### Get the latest version of Visual Studio (Community, Free)
The WinNUT project is currently built in Visual Studio 2022. You can download the [Community edition](https://visualstudio.microsoft.com/downloads/) for free. Install recommended extensions as needed for your purposes.

### Recommended Extensions
* [Microsoft Visual Studio Installer Projects 2022](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2022InstallerProjects)

*Build MSI Installers. Not necessary unless you're creating a distribution/release.*
* [Stack Trace Explorer 2019/2022](https://marketplace.visualstudio.com/items?itemName=SamirBoulema.StackTraceExplorer)
    
*View stack traces in Visual Studio from the pasted contents of a stack trace. **Free.***
* [Focus](https://marketplace.visualstudio.com/items?itemName=vmatuzau.focus)

*Save and load your open Visual Studio tabs. Useful for when you need to switch to another branch, and want to stash your progress in the current branch with notes on what you were doing at the time. **Free.***

## Build & Release Procedure

The Assembly version is automatically incremented, as defined in `SharedAssemblyInfo.vb`. The build number is automatically set as the number of days since January 1 2000, and the revision is the number of seconds since midnight divided by two. Major and minor versions are determined manually.

When releasing, make a Release build and check the version of the client after it's built. Edit the properties of the `WinNUT-Setup` project:

* Update `Version` to the *major.minor.build* of the built client assembly
* Let the `Product` and `PackageCode` fields be regenerated

Commit the Setup project changes (and any other uncommitted changes) in git, and tag the commit with the version in the format **v***major.minor.build*. Push and merge forks as necessary. Build the Setup project (in Release mode), then upload that and an archive of the client build output to a new GitHub release.

## WinForms
[Windows Forms](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/?view=netframeworkdesktop-4.8) is the toolkit from Microsoft for creating UI applications in Windows. There are many design patterns for Windows Forms, but the WinNUT project will try to standardize on an MVC pattern, and likely shift between passive views and supervising controllers as convenient. The goal will be to take advantage of the tools provided by Microsoft.

### Design goals
* MVC design adherence
* Modularization
* Separate worker and GUI threads
* Use DataBinding when possible

### Thirdparty framework
Consider using a thirdparty framework to help with Forms management and design.

* [WindowsFormsMvc](https://github.com/averrunci/WindowsFormsMvc)

### References
#### Windows Forms-specific
* **Microsoft Learn** [*Windows Forms documentation*](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/?view=netframeworkdesktop-4.8)
* **Microsoft Learn** [*Windows Forms Data Binding*](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/windows-forms-data-binding?view=netframeworkdesktop-4.8)
* **BlogSpot, aviadezra** [*MVP-VM Design Model, Design Codes*](http://aviadezra.blogspot.com/2009/08/mvp-mvvm-winforms-data-binding.html)
* **SoftwareEngineering** [*How to properly structure a project in winform?*](https://softwareengineering.stackexchange.com/questions/144423/how-to-properly-structure-a-project-in-winform)
* **Microsoft Learn** [*Walkthrough: Debug Custom Windows Forms Controls at Design Time*](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/walkthrough-debugging-custom-windows-forms-controls-at-design-time?view=netframeworkdesktop-4.8)
* **BlogSpot, aviadezra** [*Twisting the MVC Triad - Model View Presenter (MVP) Design Pattern*](http://aviadezra.blogspot.com/2007/07/twisting-mvp-triad-say-hello-to-mvpc.html#_ednref3)

#### General UI design reference
* **Microsoft Learn** [*Win32 User Experience Design Guidelines*](https://learn.microsoft.com/en-us/windows/win32/uxguide/guidelines)

## Translations
* [Globalizing Windows Forms applications](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/advanced/globalizing-windows-forms?view=netframeworkdesktop-4.8)
* [Globalize and localize .NET applications](https://learn.microsoft.com/en-us/dotnet/core/extensions/globalization-and-localization)
* [Walkthrough: Localizing Windows Forms](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2010/y99d1cd3(v=vs.100))

This program uses the [Multilingual App Toolkit 4.0](https://learn.microsoft.com/en-us/windows/apps/design/globalizing/use-mat) to provide translation support.

### Applying translations
When a translation CSV is updated in the Translations/ folder, some manual work needs to be done in order to apply the translation to the program.
1. Open the CSV file in an editor (Excel), and the related *.xlf file in the Multilingual toolkit.
2. Copy and paste new/changed translations to their equivalent resource in the multilingual toolkit.
3. Build the solution and make sure all resource files have been automatically updated.