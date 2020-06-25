## What is a pre-packaged version of Archi and in which cases should it be used?
A pre-packaged version of Archi is a package that doesn't require admin-right to be installed or used, already comes with some addtional plugins, and is pre-configured with chosen company defaults (grid size, default icons, defaults fonts and colors...) which is very often needed when team's members collaborate (otherwise each user should follow a written procedure to configure its local Archi install, which is long and error prone).

Reports templates and scripts can optionnaly be included in a package, which is one step less for end users.

In addition, some simple configuration tricks allow different versions of Archi to be installed at the same time, making it easier to migrate from one version to another (user can use both versions depending on their constraints).

Last, some additional tools can be added depending on your needs (e.g. a command line git client to help troubleshot some potential issues when using coArchi, the collaboration plugin for Archi).


## How does this differ from a portable software, and by the way, there is already a "Portable Zip" version on main download page...
A pre-packaged version is not necessarily _portable_. A portable software is a software which doesn't use OS registry or user profile and thus can be moved easily (including associated user configuration) from one computer to another (usually through a USB key). A pre-package version can (and in an enterprise context will often) make use of OS user profile.

The "Portable Zip" version that you can find on the [download page](https://www.archimatetool.com/download) doesn't require administration rights but stores configuration in your user profile which is useful if you often upgrade Archi and expect you configuration to be kept, but is not the intended behavior of a true portable software.


## When is a pre-packaged version of Archi needed?
- As soon as Archi is used by one (or more) teams and some specific configuration is needed.
- As soon as you company decide to distribute Archi through official channels.


## What you will get
This how-to will allow you to build a single executable. During the installation, this self-extractible ZIP archive will prompt you to select the folder in which Archi will be uncompressed. This folder should not be related to a specific version of Archi as it will be used for subsequent updates.

Assuming you've selected `C:\ArchiMate` as the target folder, you'll end up with a directory structure similar to:
````
C:\ArchiMate\
|
|--- Archi-4.x.x\
|    |--- configuration\
|    |--- docs\
|    |--- features\
|    |--- jre\
|    |--- plugins\
|    |--- [...]
|    `--- Archi.exe
.
.
````


## Instructions
Here is the main flow of operations:
1. [Setup your workspace](#setup-your-workspace)
1. [Start with an official ZIP version of Archi](#start-with-an-official-zip-version-of-archi)
1. [(Optional) Add some tools](#add-some-tools)
1. [(Optional) Use another JVM](#use-another-jvm)
1. [(Optional) Add plugins](#add-plugins)
1. [Change default configuration](#change-default-configuration)
1. [(Optional) Use custom certificates](#use-custom-certificates)
1. [Build the package](#build-the-package)
1. [Test the package](#test-the-package)

_**Note:** what follows uses some features which have been added with the version 4.5 of Archi, so it is assumed that you create a package for a recent version of Archi._


### Setup your workspace
In the following I will assume that everything is done under a "root" folder named `ROOT`.

Define a package name that will reflect the version of Archi which is being used. For example `Archi-4.6.0`. If you plan to add some plugins, you can also add their name: e.g. if you plan to add coArchi and jArchi, the package name could be `Archi-4.6.0 - coArchi+jArchi`. From now on, I'll use `PKGNAME` to refer to the choosen package name.

Under `ROOT`, create an empty folder named after `PKGNAME`.

_**If you plan to create a fully portable version:**
Under `ROOT`, create an empty folder named `LocalData`. You can then provide some custom reports under `ROOT\LocalData\jasper-reports`, or scripts (if you use jArchi) under `ROOT\LocalData\scripts`._


### Start with an official ZIP version of Archi
Download the "Windows 64-bit Portable Zip" version on the [download page](https://www.archimatetool.com/download). Unzip its somewhere and then move the **content** of its `Archi` folder to `ROOT\PKGNAME`. Make sure that you end up with a folder hierarchy similar to this one (no subfolder named _Archi_):

````
ROOT\
|--- PKGNAME\
|    |--- configuration\
|    |--- docs\
|    |--- features\
|    |--- jre\
|    |--- p2\
|    |--- plugins\
|    |--- [...]
|    `--- Archi.exe
````

_**Note:** Remember that `ROOT`and `PKGNAME` are not actual folder names, but instead refer to the folder names you choose previously._


### Add some tools
_This step is optional_

At this stage, you might want to add some additional tools in your package. If so, I suggest that you create a new folder under `ROOT\PKGNAME`.

I usually create one named `addons` containing the following tools:
- A [JGit](https://www.eclipse.org/jgit/) based command line tool (created with [Launch4J](http://launch4j.sourceforge.net)). Useful to troubleshoot issues related to git repositories when using coArchi. Download it [here](https://github.com/archimatetool/archi/files/4019889/jgit-20200103.zip).
- [Notepad2](http://www.flos-freeware.ch/notepad2.html): an old but still very useful and lightweight text editor with syntax highlighting. Here is [my configuration file](https://github.com/archimatetool/archi/files/4019909/Notepad2.ini.zip) to use Javascript syntax highlighting with jArchi scripts.
- A strip down (and portable) version of [WinFontsForAll](https://apps.walialu.com/winfontsforall/). It allows user without administration rights to load and use any font. This is especially useful if you rely on some [icon fonts](https://github.com/archimatetool/archi/issues/522#issuecomment-530726275) or [number pill](https://www.1001fonts.com/numberpile-font.html). Download it [here](https://github.com/archimatetool/archi/files/4019920/WinFontsForAll-portable.zip).


### Use another JVM
_This step is optional_

In some situation, you might want to use a different JVM than the one provided by default with Archi (which comes with the free, HotSpot based, JVM built by [AdoptOpenjJDK](https://adoptopenjdk.net/)). In such case, remove the `ROOT\PKGNAME\jre` folder and replace it with the one from your chosen JVM.

I (JB Sarrodie) have personaly tested the [OpenJ9](https://www.eclipse.org/openj9/) based JVM built by AdoptOpenJDK for more than 6 months. OpenJ9 is supposed to use less memory than other JVM, which might be useful when working on large models with Archi, but the way it manages memory can lead to some issues with jArchi scripts that are memory intensive (for example scripts loading CSV data into memory using [Papa Parse library](https://www.papaparse.com/). So I recommend to stick with default (HotSpot) JVM.


### Add plugins
_This step is optional_

If you rely on some plugins (e.g. coArchi, jArchi or some of the plugins developed by [Hervé Jouin](https://github.com/orgs/archi-contribs/people/herve91)) you can make them part of your package and deploy them in the `plugins` folder (they won't be visible in the Plugin Manager).

Plugins can come in two format:
- Jar plugins which are simple `.jar` files ready to be dropped into the `plugin` folder
- The official distribution format is based on `.archiplugin` files which are meant to be installed through the Plugin Manager. They can't simply be dropped into the `plugin` folder but have to be unpacked before. To do so, simple replace the `.archiplugin` extension by `.zip`, extract the content and remove the `archi-plugin` file.

To include plugins into your package, simply drop the `.jar` files into `ROOT\PKGNAME\plugins`.


### Change default configuration
_Note to self: explain how to configure ["check for new version"](https://github.com/archimatetool/archi/issues/438)_


### Use custom certificates
_This step is optional_


### Build the package


### Test the package


# OBSOLETE AND BEING EDITED
1. Create a subfolder `Archi\settings`
1. Create a subfolder `Archi\dropins`
1. Edit `Archi\Archi.ini` so it is as follows:
```
-clean
--launcher.defaultAction
openFile
-vmargs
-Dosgi.requiredJavaVersion=1.8
-Dosgi.instance.area=@user.dir/settings
--add-modules=ALL-SYSTEM
```

That's it, you now have a fully portable version of Archi.

### Optional
If your goal is to prepare a version that will be used by your team, you might want to include plugins and customized configuration.

1. Add additional plugins (.JAR files) inside the `Archi\dropins`folder. A nice one to add is the [Collaboration plugin](https://github.com/archi-contribs/archi-modelrepository-plugin/releases/) which allows a team to collaborate on a model.
1. If some of your plugins rely on SSL/TLS certificates, you have can add them to the `Archi\jre\lib\security\cacerts`:
   1. Open a Windows command shell (you can use the `WIN R` keyboard shortcut to open the "Run" box, enter `cmd` and press Enter)
   1. Go the the `Archi\jre\bin` folder
   1. Enter the following command: `.\keytool -keystore ..\lib\security\cacerts -importcert -alias <alias> -file <certificate_filename>`, where `<alias>` is a short description of the certificate to be added, and `<certificate_filename>`is the full path to the certificate.
   1. Type the password for the keystore at the “Password” prompt and press Enter. The default Java password for the `cacerts` file is “changeit”.
1. Run `Archi\Archi.exe` and configure it like you want (set default fonts, colors, figures...)
1. Clear the list of most recent open files (_File > Open Recent > Clear Menu_)
1. Stop Archi
1. Create a (Zip, 7z...) archive of the `Archi` folder and share it with your team