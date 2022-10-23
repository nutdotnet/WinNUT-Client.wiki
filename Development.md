## Useful links
* [Windows Forms documentation, on Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/?view=netframeworkdesktop-4.8)
* [MVP-VM Design Model, Design Codes](http://aviadezra.blogspot.com/2009/08/mvp-mvvm-winforms-data-binding.html)
* SoftwareEngineering: [_How to properly structure a project in winform?_](https://softwareengineering.stackexchange.com/questions/144423/how-to-properly-structure-a-project-in-winform)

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