_Note that this howto is related to Windows OS only_

## What is a fully portable software?
A portable software is a one:
* that you dont have to install through a setup.exe or similar installer
* that doesn't require you to have any administration right, neither for installation or usage
* that can run from any folder on your computer, including removable storage like USB key
* that stores all its files (including configuration) inside the same folder

## Why using a portable version of Archi?
There are a number of use-cases where a fully portable version of Archi is useful. Maybe you don't have the rights to install a software on your corporate computer or maybe you want to make sure that everybody in your team uses the exact same setup.

## But there is already a "Portable Zip" version on main download page...
The "Portable Zip" version that you can find on the [download page](https://www.archimatetool.com/download) doesn't require administration rights but stores configuration in your user profile which is useful if you often upgrade Archi and expect you configuration to be kept, but is not the intended behavior of a true portable software.

## What you will get
This how-to will allow you to build a single executable. During the installation, this self-extractible ZIP archive will prompt you to select the folder in which Archi and the local data (configuration, report templates, scripts...) will be uncompressed. This folder should not be related to a specific version of Archi as it will be used for subsequent updates.

Assuming you've selected `C:\ArchiMate` as the target folder, you'll end up a directory structure similar to:
````
C:\ArchiMate\
|
|--- Archi-4.4.0\
|    |--- configuration\
|    |--- docs\
|    |--- features\
|    |--- jre\
|    |--- plugins\
|    |--- [...]
|    `--- Archi.exe
|
|--- LocalData\
|    |--- .metadata\
|    |--- jasper-reports\
|    |--- [...]
.    .
.    .
````

__**TODO**: Update the whole how-to and don't explain how to configure ["check for new version"](https://github.com/archimatetool/archi/issues/438)__

## Instructions
1. Download the "Windows 32-bit Portable Zip" version on the [download page](https://www.archimatetool.com/download).
1. Unzip it somewhere. _In the following I'll assume that the root folder is named `Archi`._
1. Create a subfolder `Archi\settings`
1. Edit `Archi\Archi.ini` and change the two lines that set `osgi.instance.area` and `osgi.configuration.area`variables:
    ````
    -Dosgi.instance.area=@user.dir/settings
    -Dosgi.configuration.area=@user.dir/settings/.config
    ````

That's it, you now have a fully portable version of Archi.

### Optional
If your goal is to prepare a version that will be used by your team, you might want to include plugins and customized configuration.

1. Add additional plugins (.JAR files) inside the `Archi\plugins`folder. A nice one to add is the [Collaboration plugin](https://github.com/archi-contribs/archi-modelrepository-plugin/releases/) which allows a team to collaborate on a model.
1. If some of your plugins rely on SSL/TLS certificates, you have can add them to the `Archi\jre\lib\security\cacerts`:
   1. Open a Windows command shell (you can use the `WIN R` keyboard shortcut to open the "Run" box, enter `cmd` and press Enter)
   1. Go the the `Archi\jre\bin` folder
   1. Enter the following command: `.\keytool -keystore ..\lib\security\cacerts -importcert -alias <alias> -file <certificate_filename>`, where `<alias>` is a short description of the certificate to be added, and `<certificate_filename>`is the full path to the certificate.
   1. Type the password for the keystore at the “Password” prompt and press Enter. The default Java password for the `cacerts` file is “changeit”.
1. Run `Archi\Archi.exe` and configure it like you want (set default fonts, colors, figures...)
1. Clear the list of most recent open files (_File > Open Recent > Clear Menu_)
1. Stop Archi
1. Create a (Zip, 7z...) archive of the `Archi` folder and share it with your team