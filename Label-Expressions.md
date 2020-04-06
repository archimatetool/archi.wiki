## Core Expressions

| Expression  |  Display  |
|---|---|
| `${name}` | Name |
| `${documentation}` | Documentation |
| `${content}` | Text content of a Note |
| `${type}` | Type of object |
| `${viewpoint}` | Viewpoint name (can only be set on an ArchiMate View Folder in the Model Tree and applies to its child View nodes) |
| `${strength}` | Applies only to ArchiMate Influence connections and displays its Strength, if set |
| `${linkeddoc}` | Applies only to Notes. Display the documentation of the first connected object (if it has documentation) |
| `${properties}` | Display all Property key/values in a list like "key: value" |
| `${propertiesvalues}` | Display all Properties' values in a list |
| `${properties:separator:key}` | Display the values of all instances of the given Property having "key" as key, concatenated using "separator" as separator |
| `${property:key}` | Display the value of the Property whose key is "key"|

## Reference Prefixes

`model:` - references the current Model

`view:` - references the current View

`mfolder:` - references the folder for the current ArchiMate concept in a View

`vfolder:` - references the folder for the parent View of an object


| Expression  |  Display  |
|---|---|
| `${model:name}` | Display the value of the name of the model |
| `${model:documentation}` | Display the value of the documentation of the model |
| `${model:property:key}` | Display the value of the Property in the model whose key is "key" |
| `${view:name}` | Display the value of the name of the parent View |
| `${view:documentation}` | Display the value of the documentation of the parent View|
| `${view:property:key}` | Display the value of the Property in the parent View whose key is "key" |
| `${mfolder:name}` | Display the value of the name of the parent folder of an ArchiMate concept |
| `${mfolder:documentation}` | Display the value of the documentation of the parent folder of an ArchiMate concept |
| `${mfolder:property:key}` | Display the value of the Property in the parent folder of an ArchiMate concept whose key is "key" |
| `${vfolder:name}` | Display the value of the name of the parent View of an object |
| `${vfolder:documentation}` | Display the value of the documentation of the parent View of an object |
| `${vfolder:property:key}` | Display the value of the Property in the parent folder of the parent View of an object whose key is "key" |

## Folders
Some core Label expression can be used with folders. Folder label expressions affect the display of child objects, not the folder itself. Folders inherit the label expression of their parent folder.

