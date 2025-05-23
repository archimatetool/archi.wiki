You may wish to disable the "Check for Updates..." menu item.

This can be achieved by editing the user's Archi prefs file.

On Windows:

`<user_home>\AppData\Roaming\Archi\.metadata\.plugins\org.eclipse.core.runtime\.settings\com.archimatetool.editor.prefs`

On Mac:

`<user_home>/Library/Application Support/Archi/.metadata/.plugins/org.eclipse.core.runtime/.settings/com.archimatetool.editor.prefs`

On Linux:

`<user_home>/.archi/.metadata/.plugins/org.eclipse.core.runtime/.settings/com.archimatetool.editor.prefs`

If this file does not exist, create it.

Ensure Archi is not running and edit this file by adding this line:

`updateURL=`

Restart Archi.