## Creating Import and Export Plug-ins

To create a plug-in for Archi that allows you to export or import certain file types into or out of Archi take a look at the example plug-in, `com.archimatetool.importexportexample` in the source code [here](https://github.com/archimatetool/archi/tree/master/other/com.archimatetool.importexportexample).

There are two example classes, `MyExporter.java` and `MyImporter.java` that illustrate how to achieve this.

You can copy this plug-in but you need to rename the project name in the `.project` file and rename the bundles, namespaces and packages in the files `plugin.xml` and `MANIFEST.MF` to match yours.

These are simple examples meant to get you started. Other examples of import and export can be found in Archi's [CSV](https://github.com/archimatetool/archi/tree/master/com.archimatetool.csv) and [Exchange Format](https://github.com/archimatetool/archi/tree/master/org.opengroup.archimate.xmlexchange) bundles.


## Deploying the Plug-in

The instructions given so far show you how to develop and run the plug-in from within Eclipse as a developer. The end-user will need to deploy your plug-in in their Archi installation separately in their "plugins" folder. You will therefore need to:

1. Export the plug-in as a jar file from Eclipse (File -> Export -> Deployable plug-ins and fragments)
2. Make the plug-in jar available to Archi users

The Archi user will need to:

1. Close Archi if it is open
2. Copy the plug-in to the Archi's "dropins" folder (if this does not exist you will need to create it)
3. Relaunch Archi
4. After relaunching Archi, the new export or import menu will be available in Archi.

Note:

The default "dropins" folder is located in the following places:

```
Windows: ~/AppData/Roaming/Archi/dropins
Mac: ~/Library/Application Support/Archi/dropins
Linux: ~/.archi/dropins

("~" denotes the home directory.)
```

Or you can manually create a "dropins" folder alongside the Archi installation's "plugins" folder.