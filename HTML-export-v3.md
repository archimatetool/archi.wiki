## History
HTML export has been redesign accross the years:
- HTML export v1 was a simple, one page export of the model content and should be concidered a POC. It was superseeded by v2 in 2014.
- HTML export v2 is the current version (as of writing in 2019) and offers a UI similar to Archi itself with a model tree (top left), a preview of selected concept (bottom left) and the current view (right). A query tool has been added lately and is available on the "model purpose" page:
  ![image](https://user-images.githubusercontent.com/5757396/65491644-c4912380-deaf-11e9-8822-be3174d63931.png)

## HTML export v3
A new version (v3) is being developped and will address the following...

### A more "modern" look (think material design or similar "flat" design):
![](https://pbs.twimg.com/media/DcX5q3OWAAAnuTP?format=jpg&name=large)

### A search engine:
  ![](https://pbs.twimg.com/media/DcX5q70WkAAo3K4?format=jpg&name=large)

### A better query tool:
- Will be still powered by [AlaSQL](http://alasql.org/)
- Will provide a better way to explore data (for example using [DataTables](https://datatables.net/)):
  ![image](https://user-images.githubusercontent.com/5757396/65493045-569a2b80-deb2-11e9-86d7-7e86e4f6c0db.png)
- Will provide a way to reorganize data through [pivot tables](https://pivottable.js.org):
  ![image](https://user-images.githubusercontent.com/5757396/65493648-8990ef00-deb3-11e9-935a-cfc8157a22d2.png)
- Will provide a way to convert a pivot table to a chart:
  ![image](https://user-images.githubusercontent.com/5757396/65493764-cceb5d80-deb3-11e9-9bae-cd140970da76.png)
- Will allow to save a report (query+presentation): a URL will be created with all needed information url-encoded

### Deep links
It should be possible to bookmark a view or a concept

### Export notes' content
It sould be possible to access the content of notes (to be able, for example, to copy/paste their content)

### Encryption and password
It should be possible to have the content encrypted and readable only after password input.

### Theme
It should be easy for an end user to choose between several themes (and maybe to create his own theme).


## Software design and Technology stack

### Single Page Application
The new report should be designed as a Single Page Application (SPA). The SPA should load the model content from a `model.js` file which is the (encrypted) JSON serialization of the (AlaSQL) database. Images (ArchiMate views, Canvas...) should be separate files (encrypted version of the base64 PNG).

### Frameworks and libraries
Asof writing, the following frameworks and libraries are being evaluated:
- [Semantic UI](https://semantic-ui.com/) or [Bootstrap](https://getbootstrap.com/) for the UI. Semantic UI requires jQuery which is also needed for both [DataTables](https://datatables.net/) and [PivotTable.js](https://pivottable.js.org)
  > I personnaly (JB Sarrodie) don't think jQuery should be mandatory as it is now possible to work without it in most cases with recent browsers and frameworks. That being said, as several components rely on it, why not leverage it? (and, BTW, we like jQuery's API as we use a similar one with jArchi;-)
- [Bootswatch themes](https://bootswatch.com/materia/) and especially "Materia" which (loosely) follows material design guidelines if Bootstrap is choosen for the UI.
- [DataTables](https://datatables.net/) with Sematic UI or Bootstrap integration.
- [PivotTable.js](https://pivottable.js.org). CSS can be tuned a bit ([this](https://react-pivottable.js.org/) can be an inspiration)
- [jQuery](https://jquery.com/) has to be included because it is needed for both [DataTables](https://datatables.net/) and [PivotTable.js](https://pivottable.js.org)
- [jQueryUI](https://jqueryui.com/) has to be included because it is needed for [PivotTable.js](https://pivottable.js.org)
- A simple hash router like: [Routie](https://github.com/jgallen23/routie), [Navigo router](https://github.com/krasimir/navigo) or [Vaadin](https://vaadin.com/router). Small frameworks like [Backbone.js](https://backbonejs.org/), [Riot.js](https://riot.js.org/) or [Preact](https://preactjs.com/) have been evaluated but are still too big and complex.
- A simple template system like [JsRender](https://www.jsviews.com/#jsr-quickstart), [EJS](https://ejs.co/) or the one included in [Underscore.js](http://underscorejs.org/). This is a prefered approach over simply binding some parts of the DOM to variables using [DisplayJS](https://github.com/arguiot/DisplayJS). Note that the choosen template system shoujld support _includes_ as this will be needed for headers and footer and in some other cases. Another option could be to use a template system which also provides HTML preprocessing (similar to [Pug](https://pugjs.org)): this approach would simplify the markup and is less error prone.
- [Stanford Javascript Crypto Library](http://bitwiseshiftleft.github.io/sjcl/) for encryption
