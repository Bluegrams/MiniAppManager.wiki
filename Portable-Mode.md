## Introduction to Application Settings
Windows Forms and WPF provide an integrated way of storing application and user settings which makes it easy to handle this data. However, user specific settings (such as the data handled by MiniAppManager) are stored in the file `user.config` hidden in the users' AppData folder by default. This prevents portability. For this reason, MiniAppManager includes a way to make user settings portable on behalf of a portable mode since v.0.3.

## Use the Portable Mode
There are actually two possibilities of portable usage:
1. A 'real' portable app using MiniAppManager stores it's settings in an XML-style file named `portable.config` in the app's folder.
2. A non-portable app may support the command line options `/portable` and `--portable`. This app uses the AppData folder by default and switches to 'real' portable mode if one of the options is given on startup.

## How to Make an App Portable
### Make MiniAppManager portable
Making MiniAppManager portable means that all settings handled by the manager (**not** custom settings) are stored in the portable settings file. This is pretty easy:
1. To switch the manager to portable-only mode, just set the second parameter to `true` in the constructor
```csharp
MiniAppManager man = new MiniAppManager(this, true);
```
2. To enable the `/portable` command line option for on-demand switching, add this **before** initializing the manager:
```csharp
man.PortableModeArgEnabled = true;
```
### Make custom settings portable
An application may have further settings not handled by MiniAppManager. Making these settings portable together with the manager also can be done in one line:
```csharp
man.MakePortable(Properties.Settings.Default, ...);
```
Alternatively (and more flexibly), add the following attribute to every custom settings property:
```csharp
[System.Configuration.SettingsProvider(typeof(Bluegrams.Application.VariableSettingsProvider))]
```
This is equivalent to specifying `Bluegrams.Application.VariableSettingsProvider` in the 'Provider' field of a settings' properties in the settings designer of Visual Studio.

***

## Links
* [CodeProject article about portable settings](https://www.codeproject.com/Articles/1238550/Making-Application-Settings-Portable)
* [Microsoft Docs about application settings](https://docs.microsoft.com/en-us/dotnet/framework/winforms/advanced/application-settings-overview)