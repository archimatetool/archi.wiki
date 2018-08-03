## Eclipse Environment
Archi is built upon the <a href="http://wiki.eclipse.org/index.php/Rich_Client_Platform" target="_blank">Eclipse Rich Client Platform</a> (RCP) version 4.7 (Oxygen) and is also developed using the <a href="http://www.vogella.de/articles/Eclipse/article.html" target="_blank">Eclipse Integrated Development Environment</a> (IDE). This section deals with setting up the Eclipse IDE ready for development.

## Make sure you have the correct Java JDK installed
Eclipse runs on top of Java so you need to ensure that you have installed the correct Java Development Kit (JDK). You can download this from <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html" target="_blank">here</a>. Make sure you choose the right version for your platform and that you choose Java 8. Archi does not yet support Java 9. Linux users may prefer to install OpenJDK from their Install Manager. JDK 8 is the version supported.

## Download Eclipse
Download an Eclipse IDE version 4.7 (Oxygen) from <a href="https://eclipse.org/downloads/eclipse-packages" target="_blank">Eclipse Downloads</a>. Ensure that you download a package that is correct for your OS and includes the Git client and support for Eclipse plugin and RCP development (for example "Eclipse for RCP and RAP Developers"). If you choose a basic package you will have to install additional Eclipse plugins (for example, Git integration).

## Setting up Eclipse
* Extract the Eclipse IDE files somewhere on your development machine. This will create an "eclipse" folder (Or an "Eclipse" app on Mac)
* Launch Eclipse from the "eclipse" executable file, or "Eclipse" app on Mac
* You will be asked to select a "Workspace". If you're not sure, select the default and check "Use this as the default and do not ask again"
* Dismiss the Welcome Screen
* Set up Eclipse just how you would like to work with it. See <a href="http://help.eclipse.org/oxygen/index.jsp?nav=/0" target="_blank">here</a> for more details or search Help within Eclipse