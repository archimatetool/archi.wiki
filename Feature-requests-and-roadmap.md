_The goal of this section is to collecte as many feature requests as possible and group them into topics that make sens as a whole. Grouping them by use case could also be a potential reusable material for the ["Tips & Tricks"](http://www.archimatetool.com/res/tips) website section. The idea being to see the whole enterprise and thus focus on several workflows/use cases Architects develop around Archi._

_Please read the [guidelines](Feature-requests-and-roadmap-\(guidelines\)) before contributing._

_If you want to discuss some potential edits before doing them, you can use the [discussion page](Feature-requests-and-roadmap-\(discussion\))._

# THIS IS STILL IN CONSTRUCTION
_I'm basically copying here all answers I got to my posts on LinkedIn and Archi's user forum. This will obviously take some time to make all this digest._
_Jean-Baptiste Sarrodie (17/3/2014)_

## Uncategorized feature request
This is the default category used when collecting information from various sources

#### Model repository, 
* **Rationale:** This will allow team to collaborate on a common models set. Models in repository are easy to be integrated, exported, imported, analyzed, reported and trustworthy.
* **Use cases:** Team cooperation
* **Description:**
 * Need collaborations and Versioning.
 * A repository with 'tagging' so that multi-version models and model elements can be maintained. This will allow for multiple versions of a model to be in production at any point-in-time.
 * Secondly, any quantitative performance analysis of models as they are adapted will be more easily compared against performance analysis of past models, for example, if particular bottlenecks in different tagged versions are able to be compared (the Properties of the Elements can be captured n the repository at each point-in-time based on the 'tags', and these Properties could hold Response Times, Frequency of events being triggered, etc.). See [this post on LinkedIn](http://www.linkedin.com/groups/Is-there-anyone-who-uses-50758.S.5831485904207773699)

#### Miscellaneous UI enhancements
_This has to be sorted/splitted_
* **Rationale:** 
* **Use cases:** 
* **Description:**
 * Ability to change the start/end position of a relationship "line" within the concept symbol. Another small improvement to the UI would be that when I have manually changed the relationship line to be angled (e.g. two 90-degree angles), and I then move one of the concepts it connects, the angles should remain unchanged.
 * If Manhattan option is selected in Connection Router, then add 'handles' to relation line in order to adjust route. 
 * Add Print Preview to File Menu 
 * Add Page Orientation selection (Landscape, Portrait)
 * Customizable default size for symbols in diagrams when pulled from the palette.
 * A "replace" function to go along with "search".
 * Add the following standard attributes to elements, relationships, and connectors: timestamp and user initials for creation, timestamp and user initials for last update. These would be displayed on the Main section of the Properties tab. The user initials could be saved in the preferences.
 * Manual addition of user-defined properties is time-consuming and error-prone. It would be helpful if, for example, a set of properties could be defined for a folder and each new element added to the folder automatically inherited them. Other option: re-usable Property templates.
 * Controlled manipulations: merge and split operations, type change - so I can change the type of an object, merge two objects, make two connected objects from one... This includes promotion of objects from the Sketch views and Canvases. And why not use model objects in Sketch Views and Canvases.
 * Present all relations in navigators and magic connector without regard to direction (so I stand on one object and choose either "uses" or "used by", or similar).
 * Copy views between one model to another model
 * Merging two elements together (to remove duplicates elements eg)
 * Find items / relationships / models with property values
 * The searchbar should search into properties keys **and** values
 * Add left and right scroll to SHIFT-MOUSEWHEEL-DOWN and SHIFT-MOUSEWHEEL-UP respectively.  This is common to Visio, Adobe and other tools.


#### Reporting
* This section is further worked out in: [[Generate Delivarbles (Reporting) Requirements|Generate Delivarbles (Reporting) Requirements]] 
* **Rationale:** 
* **Use cases:** 
* **Description:**
 * Been able to produce a view centric only report with details and PDF index (Olivier_Rey@LinkedIn created such report)
 * Make Jasper report use SVG/Vector Graphics
 * Add option to render documentation items as Markdown in JasperReport wizard
 * We should model a report structurally and semantically by defining the structure of the report (chapters, sections, sub-sections, paragraphs) and the structure of the view which this report has on the model, and the relationships between syntactical elements of the reports with the filling of content coming from the nodes navigation within the model (without forgetting the necessary definition of the initial context of the report).
 * Catalogs, Reports, Matrices, based on queries: All ApplicationComponents, Flow relations with X in property Y. Maybe even diagrams that have a specification for what elements to include in the form of a query: A Collaboration View including everything tagged as "ToBe"

#### Integration, import/export capability
* **Rationale:** 
* **Use cases:** CMDB synchronization
* **Description:** Import capability with possibility to customize the import with data mapping is a key.

#### Scripting engine
* **Rationale:** 
* **Use cases:**
 * Model analysis.
 * Locate and report unused objects.
 * [Heatmaps](http://sourceforge.net/p/archimate/feature-requests/88/)
 * CMDB synchronization.
 * Scripts in read only mode. This would be mainly for extraction/reporting purposes, offering a similar feature as what BIZZdesign Architect include. No issues with undo/redo stack so can be seen as a potential Archi feature or plugin. If GroovyConsole doesn't integrate well with eclipse, a simple UI can be created.
 * Scripts in update mode. This would be mainly for model maniulation purposes. Undo/redo stack could be an issue, so this could be (at least at the begining) a companion tool, but not integrated into Archi itself. In this case, GroovyConsole UI is  perfect so we just have to focus on EMF integration through [Beans](http://groovy.codehaus.org/Using+the+Eclipse+Modeling+Framework+\(EMF\)) and/or [EMF Builder](http://dinkla.net/en/programming/groovy-emf.html).
 * A tool for content analysis so that the result could create a color view or text view for instance : What are the application components used by this process ? what processes are impacted by a device failure ? This kind of query should be possible with any element of the base ARCHI.
* **Description:** After some research, it seams that groovy is a good candidate (can be used as a standalone script engine) and a cool way of doing it is through an embedded groovy console. This would allow us to work on EMF model with the help of EMF Builder and thus access all elements and properties without (to many) issues.

#### Add Images to ArchiMate Views
* **Rationale:** 
* **Use cases:** 
* **Description:** 

#### Concepts specialization through properties and "stereotypes"
* **Rationale:** Ease specialization of concepts without the need to change the meta-model.
* **Use cases:** 
* **Description:**
 * As of today, Archi comes with no predefined list of property name. I suggest to add one named "Stereotype". It could then be used by users to better define some concepts. The goal here is just to avoid users having to type it (and misspell it).
 * Create a new option in preference to either:
    * do nothing (same as now),
    * add "<< _stereotypename_ >>" under all figures and use concept name if no stereotype defined (this would be very close to Gerben naming suggestion to ease readability,
    * add "<< _stereotypename_ >>" only under figures that are linked to concepts having the "Stereotype" property set.
<br>![](https://googledrive.com/host/0B0WsokejBIkgQ2d2Tk9ZUXhDWVk/groups/stereotype.png)

#### Pattern Library
* **Rationale:** 
* **Use cases:** 
* **Description:** This would then open a new tab on Archi, listing all views contained on that model. At first  each view would be collapsed, but with ability to be "opened" to see a small version of the view:
<br>![](http://gdriv.es/miscellaneous/github/PatternFeatureRequest.png)
<br>The pattern name would be the view name, and hovering would display the view documentation...
<br>With this "Pattern Library", it could then be really easy to add a whole bunch of elements and relation to a new model (without having to open a model, the view, selecting all, copying, switch to the model being edited, pasting, removing unwanted "(copy)" suffixes...).
<br>So basically its a kind of enhanced copy/past buffer.
<br>It could also be uses as a layout template. So, if you have modeled a server by hand in a certain way and it has minimally the same types of elements and relations as the one of the pattern, you could select one of the elements of what you have modelled and right click it to say “layout as pattern” further extending in a popup of all the patterns that can be used for this elements.

#### Enhanced Visualizer / Virtual Views
* **Rationale:** 
* **Use cases:** 
* **Description:**
 * Use real archimate figures. This would make image export more attractive.
 * Filter element types through archimate viewpoints. On rich models, the Visualizer output gets clutter. Been able to apply dynamic viewpoint would allow to focus on context dependent needs.
 * Group elements on subgraphs based on architecture layers and use a Tree Layout Algorithm. This would allow to create a layered view.
 * With all these enhancements, we could create a new concept: the "virtual view". A "virtual view" could be seen as a saved Visualizer context (selected object, rendering configuration). Of course the rendering would never be as good as a manually created view, but this could help managing big models.

#### Matrices
* **Rationale:** 
* **Use cases:** 
* **Description:** A customizable tabular view that can display selected propetries and relations between one or two types of elements. "For all Requirements, show me the content of property Name and property X",  "For all Business Functions and all Actors, show me for which combinations a Assignment Relations excist".
The tabular view could be editable to allow for each update of properties across many elements, or deletion of unwanted properties. The tabular view could be exportable as a rtf document.

#### Custom/Property based Viewpoint
* **Rationale:** 
* **Use cases:** For example, that way a property "Plateau" could be defined with values "as-is" or "to-be". The respective viewpoint would then hide/ghost those elements that are not in the corresponding plateau.
* **Description:** 

#### Shortcut References to Elements in Different Models
* **Rationale:**
Enabling of model re-use and team editing by supporting shortcut model elements that reference elements that are defined in different (external) Archi  models.
* **Use Cases:** Define elements (ArchiMate objects & relationships) in one model and reference them from within other model(s).
* **Description:**
Currently, Archi only supports manipulation of elements (ArchiMate objects or relationships) that are stored within the current model file (.archimate). The addition of “shortcut” type elements that reference elements stored in different models allows elements to be defined in specialized model files, and be used by (i.e. referenced) from multiple model files.

**Example scenario:**

*Shared Model*
Masters the following Motivation model elements:
* Drivers
 * Profit
 * Revenues
 * Expenses
* Goals
 * Reduce IT Operations Costs
* Relationships
 * Aggregation relation (Profit – Revenues)
 * Aggregation relation (Profit – Expenses)
 * Influence relation (Reduce IT Operations Costs - Expenses)

*Project Model*
Masters the following Motivation mode elements:
* Goals
 * Consolidate Datacenters
 * Consolidate Duplicate Applications
* Relationships
 * Influence relation (Consolidate Datacenters - Reduce IT Operations Costs)
 * Influence relation (Consolidate Duplicate Applications - Reduce IT Operations Costs)

Currently in Archi, if “Project Model” would want to use the model elements defined in “Shared Model”, they would need to be copied (by value) to the “Project Model”, resulting in duplicate elements in both models. Any changes to these elements in either model would not be reflected in the other model, since they are separate copies.
The proposed enhancements add a new type of “shortcut element”, that references an element in another model. Within the Archi data model, these “shortcut elements” store the id of the model that the element is mastered in, in addition to the element id. 
When the model that the “shortcut element” references is opened in Archi in addition to the model that contains the “shortcut element”, the properties of the “shortcut element” can be synchronized with their corresponding master definitions. There should be a capability to select the master of the “shortcut element” in the model browser.

Visually, these types of “shortcut elements” could be represented as a standard ArchiMate element, overlaid by a “shortcut” icon (as illustrated). Other possible visual options include showing the text in a different color (e.g. blue), and/or in italics. Relationships would be shown without the icon, but could utilize a different line color, text color and/or font as well.
