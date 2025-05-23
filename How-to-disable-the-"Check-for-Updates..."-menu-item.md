You may wish to disable the "Check for Updates..." menu item.

This can be achieved by editing the user's Archi prefs file.

On Windows:

`<user home>\AppData\Roaming\Archi\.metadata\.plugins\org.eclipse.core.runtime\.settings\com.archimatetool.editor.prefs`

On Linux:

`<user home>/.archi/.metadata/.plugins/org.eclipse.core.runtime/.settings/com.archimatetool.editor.prefs`

On Mac:

`<user home>/Library/Application Support/Archi/.metadata/.plugins/org.eclipse.core.runtime/.settings/com.archimatetool.editor.prefs`

Ensure Archi is not running and edit this file by adding this line:

`updateURL=`

Restart Archi.