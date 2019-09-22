## Eclipse Environment
Archi is built upon the <a href="http://wiki.eclipse.org/index.php/Rich_Client_Platform" target="_blank">Eclipse Rich Client Platform</a> (RCP) version 4.13 (September 2019) and is also developed using the <a href="http://www.vogella.de/articles/Eclipse/article.html" target="_blank">Eclipse Integrated Development Environment</a> (IDE). This section deals with setting up the Eclipse IDE ready for development.

## Make sure you have the correct Java JDK installed
Eclipse runs on top of Java so you need to ensure that you have installed the correct Java Development Kit (JDK). Which distribution you use is up to you, but we recommend <a href="https://adoptopenjdk.net/" target="_blank">AdoptOpenJDK</a>. Make sure you choose the right version for your platform and that you choose Java 8 or 11. Archi does not yet support Java 12. Linux users may prefer to install OpenJDK from their Install Manager. JDK 11 is the preferred version supported.

## Download Eclipse
Download the Eclipse IDE version 4.13 (September 2019) from <a href="https://www.eclipse.org/downloads/packages/release/2019-09/r" target="_blank">Eclipse Downloads</a>. Ensure that you download a package that is correct for your OS and includes the Git client and support for Eclipse plug-in and RCP (Rich Client Platform) development. If you choose a basic package you will have to manually install additional Eclipse plug-ins (for example, Git integration).

To be honest, the variety of packages available is confusing for a beginner. You need a package that supports both Java and RCP (Rich Client Platform) development. If you're not sure, choose the <a href="https://www.eclipse.org/downloads/packages/release/2019-09/r/eclipse-ide-rcp-and-rap-developers" target="_blank">Eclipse for RCP and RAP Developers</a> package.

Note - I find that the Eclipse packages are not really suited to my needs. I use the <a href="https://download.eclipse.org/eclipse/downloads/drops4/R-4.13-201909161045/" target="_blank">Eclipse SDK</a> and manually add Git integration as described below.

## Setting up Eclipse
* Extract the Eclipse IDE files somewhere on your development machine. This will create an "eclipse" folder (Or an "Eclipse" app on Mac)
* Launch Eclipse from the "eclipse" executable file, or "Eclipse" app on Mac
* You will be asked to select a "Workspace". If you're not sure, select the default and check "Use this as the default and do not ask again"
* Dismiss the Welcome Screen
* Set up Eclipse just how you would like to work with it.

> Important!
> Ensure that you set Eclipse to use the JDK installed on your system, otherwise you won't be able to debug Java code. Set this up in Preferences, Java, Installed JREs and add the JDK.
> 
> **Note - Archi does not currently support Java 12.**

## Adding additional plug-ins
You might want to set up your Eclipse installation with more Eclipse plug-ins. Some Eclipse packages don't include Git integration. If this is the case you can add more plug-ins to your Eclipse IDE.

You can add these plug-ins from within Eclipse itself:

1. Choose Help-->Install New Software... to invoke the wizard
2. In the "Work with" combo box select `2019-09 - http://download.eclipse.org/releases/2019-09`
3. Wait for the dialog list to populate (You will see a "Pending..." message. Sometimes this can take a long time...)
![2019-09](https://user-images.githubusercontent.com/600504/65391683-e7162600-dd63-11e9-9594-e3213f01e841.png)
4. From the list under "Collaboration" select "Git integration for Eclipse"
5. Click "Next" and Accept all terms to Finish the wizard.
6. Note - sometimes this can take a long time...keep trying...
7. The libraries should then be installed and you will need to restart Eclipse

## Next steps
Now you are ready to move onto the next stage, [[Importing the Code|Importing-the-Code]].