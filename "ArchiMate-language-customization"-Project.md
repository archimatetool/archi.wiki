## Context
The projet [ArchiMate language customization (specialization and custom notation)](https://github.com/archimatetool/archi/projects/6) has been launched in 2021 to support language customization [as described in the specification](https://pubs.opengroup.org/architecture/archimate3-doc/chap15.html#_Toc10045464).

It borrows ideas from and should cover or replace:
- Herve's [specialization plugin](https://github.com/archi-contribs/specialization-plugin)
- https://github.com/archimatetool/archi/wiki/ArchiMate-language-customization-in-Archi
- https://github.com/archimatetool/archi/wiki/Ideas-for-a-nice-and-elegant-way-to-implement-profiles-and-concepts-customization
- https://github.com/archimatetool/archi/wiki/Pattern-based-modelling-with-Archi

## Requirements

Language customization in Archi should cover:

### Core features
- [ ] **Definition of profiles.** in ArchiMate, a profile is a named set of properties that can be then _applied_ to any kind of concept. Profiles are often used to centrally manage sets of properties with a common goal. For example, one could define a "Cost" profile containing two properties "One-time Cost" and "Running Costs" and apply them to elements used to model company assets such as servers, applications, facilities... You can also see profiles as name spaces for properties. This requirement has been removed from the MVP which focuses on specialization profiles only.
- [x] **Definition of specialization.** In ArchiMate, a specialization is a new type of concept (element or relationship) forked off a _native_ ArchiMate concept type. Even though the word is the same, this is not related at all to specialization relationship. Specialization relationships are used _inside_ your model (e.g. to model that both _Prospects_ and _Customers_ are both _Third Parties_) while specialization mecanism is used _outside_ your model but _inside_ your tool (e.g. to make it possible for you to use a new element type "Database" which inherits from "Artifact"). A specialization is a special kind of profile and this can come with a set of properties.
- [x] **Custom icon for specialization.** The most basic notation for specialized concepts uses the guillemet notation (add "<< specialization_name >>" to the concept label on views), but it is usually better to make it more explicit by replacing the default ArchiMate icon that most elements show on their top right corner. When a custom icon is set in the specialization definition, it should be used by default for "instances" of this specialization (ie. concept of this custom type). 
- [x] **Custom Image in views.** For communication purposes, it can make sense to complement or replace the default notation by using custom, arbitrary images. This feature should make it possible on a per view basis (i.e. using a custom image inside an element in a view has no impact on other views that use the same element).

### Complementary features
- [x] **User Guide**
- [x] **Model import feature.** Importing a model inside another model should also import profiles/specialization definition. A profile/specialization definition should be identified by its name and the type of concept targeted.
- [x] **Jasper Report.** Wherever we show concept type, we should add the specialization name inside parenthesis in the same field (better not to lose some screen real estate by adding another column).
- [x] **HTML Report.** I suggest to add the specialization name inside parenthesis after the concept type in "Elements" and "Relationships" tabs of views pages, but to add a dedicated line showing the specialization name in elements and relationships pages (similar to relationships' source and target)
- [x] **HTML Report (query engine).** Add a "specialization" column in tables "Elements" and "Relationships". Maybe also add a "Profiles" table listing profiles with a boolean flag to know if they are specializations or not. This table could later contain the profile/specialization documentation. 
- [x] **CSV export/import..** A Specialization column should be added on `elements.csv` and `relations.csv`. This columns should be the last one (in case someone uses the columns order) and should contain the name of the specialization of the element or relationship (or an empty string if none defined).
- [x] **Copy/Paste (inside same or different models).** Can be splitted in several categories:
  - [x] **Same model.** Everything (reference to specialization and custom image) should be copied.
  - [x] **Different model, no specialization.** Custom image (if any) should be copied.
  - [x] **Different model, specialization used.** In this case we might accept in the MVP that specialization and its image are not copied into the target model (a possible workaround would be to use model import). It would be nice in the future to let the user decide what to do (don't import specialization, use only specialization that already exist with the same type/name in the target, import all specializations needed). **Note:" using specializations if they exist in target model will be needed for toolbox support.
- [x] **Format Painter.** The format painter should take care of applying custom image (not specialization image) to target visual object (in same or different model).
- [x] **Label Expression.** First level of support (for MVP) is to add a new `${specialization}` expression that returns the name of the specialization. Other helper expressions (e.g. `${if(condition:string}` and `${if:condition:string:string}`) may be needed to support some use-cases (such as adding the guillemet notation only if a specialization is defined).
- [x] **jArchi API support:** (note: profiles, specializations and images are not similar to other objects and thus should not be manipulated through collection as no usual methods would apply. But they should all have a `type` attribute and a `delete()` method like all other objects)
  - [x] `model.createImage(data)` where `data` is the base64 representation of an image to add (which format?). Returns the newly created _Image object_. An _Image object_ is a (read-only?) structure with two attributes: `id` (_String_) and `data` (base64 representation of image data as _String_). **Note: another option is to use the image filename instead of base64 data. Implementation should make sure we don't create duplicates and return an already existing image object if the image is already known.**
  - [x] `model.createSpecialization(specializationName, type, image)` where `type` is the name of the concept type this specialization extends, and `image` is an _Image object_. Returns the newly created _Specialization object_.
  - [x] `model.specializations` should return the list of _Specializations objects_. A _Specialization object_ is a read-only structure with three attributes: `name` (_String_, no null), `type` (_String_, not null) and `image` (_Image object_, could be null).
  - [x] Elements and relationships should have a new _String_ attribute named `specialization`. Reading this attribute returns the specialization name (or null if none defined), setting this attribute to a string sets the specialization (or unsets it if null).
  - [x] Visual objects should be updated to enable access to new, image related, attributes, such as:
      - [x] `showIcon` (only for ArchiMate related objects), with new constants defined: `SHOW_ICON.ALWAYS`, `SHOW_ICON.NEVER` and `SHOW_ICON.IF_NO_IMAGE`)
      - [x] `imageSource` (only for ArchiMate related objects), with new constants defined: `IMAGE_SOURCE.SPECIALIZATION` and `IMAGE_SOURCE.CUSTOM`
      - [x] `image`, returns/sets the (_custom_ for ArchiMate related objects) image
      - [x] `imagePosition`, with new constants defined: `IMAGE_POSITION.TOP_RIGHT`, `IMAGE_POSITION.TOP_CENTER`...

## Status update

### 2021/08/23
_Most of the work has been tracked through issues [#705](https://github.com/archimatetool/archi/issues/705) and [#704](https://github.com/archimatetool/archi/issues/740)_

Features implemented to date:

#### Definition of specialization
It is now possible to access a new Specialization Manager from the `Tools` menu:

![image](https://user-images.githubusercontent.com/5757396/130416935-392443cb-569c-4ace-bdb8-9b2664636870.png)

Once defined, it becomes possible to set the specialization on an element or relationship through the new "Specialization" field in the properties tabs. Note that you can also access the Specialization Manager through the "tree dots" button on the right of the "Specialization" field:

![image](https://user-images.githubusercontent.com/5757396/130417194-16970d69-1b7e-4c07-82bf-b165d37454b3.png)

#### Custom icon for specialization
When a specialization has been set on an element, the default ArchiMate icon (on the top right corner) is replaced by the specialization's image if one has been defined in the Specialization Manager.

#### Custom Image in views
In all cases, a new "Image" property tab has been added:

![image](https://user-images.githubusercontent.com/5757396/130418142-6ebb248a-ded2-4a73-901c-15c07891530a.png)

It works as follows for ArchiMate elements:
- **Show Icon** makes it possible to show/hide the original ArchiMate icon associated with the "native" element type. possible values are: _Always_, _Never_ and _If no image defined_. This last value (which is the default one) will make sure that, by default, only the specialization image is visible if one has been defined in the Specialization Manager.
- **Image** makes it possible to define which image should be used: either the one coming _From Specialization_, or a _Custom_ one.
- **Custom Image** makes it possible to define the custom image to use (if _Image_ has been set to _Custom_).
- **Position** makes it possible to choose the location of the image inside the figure (default is top-right).

Non ArchiMate objects (e.g. visual notes) only have two options:
- **Image** makes it possible to define the image to use.
- **Position** makes it possible to choose the location of the image inside the figure (default is top-right).

#### Copy/Paste (inside same or different models)

Copy/Paste MVP has been implemented. In this version pasting a concept from another model will not import/set the specialization. **This means that toolbox views cannot be used as they rely on another model.**

#### Format Painter

The format painter now also apply custom image (not specialization).

#### Label Expression

It is now possible to reference the specialization's name through `${specialization}`.

#### Jasper Report

Jasper Report now exposes specialization.

#### HTML Report

HTML Report now show the specialization next to concept type in tables and in a dedicated line in concepts' details:

![image](https://user-images.githubusercontent.com/5757396/130464380-b6920af0-07d4-4c14-b030-895ded22c59c.png)

![image](https://user-images.githubusercontent.com/5757396/130464458-49c4d018-320d-4170-9692-7661d4c7fff0.png)

![image](https://user-images.githubusercontent.com/5757396/130464502-5efcc272-555a-48e9-be76-a2626f9c7bc0.png)

![image](https://user-images.githubusercontent.com/5757396/130464574-7d2a3e70-a490-46c2-969e-5fed3cab6ef9.png)

Embedded Alasql database now includes a new 'specialization' column in tables `Elements` and `Relationships`:

![image](https://user-images.githubusercontent.com/5757396/130464233-45d73ebf-ed62-4aa1-be2f-f01e0172a3b6.png)

## Related Public Releases

### Archi 4.9 EA 2 (August 17 2021)
#### Fixes
- Some figures shouldn't use an icon offset for text position when the position is right/top

### Archi 4.9 EA 1 (August 6 2021)
#### New Features
- [Specialization] Add "${specialization}" label expression
- [Model Importer] Add support for Specializations (this aspect is a work in progress, subject to change)
#### Fixes
- Optimisations and fixes for Specialization/Profiles

### Archi 4.9 Alpha 4 (June 30 2021)
#### New Features
- [Specialization] Can set a concept as a Specialization
- [Specialization] Add Specialization Manager to manage Specializations and associated icons/images
- [Specialization] Can add images/icons to all objects
- [Specialization] Can hide ArchiMate icons if image is shown
- [Specialization] Add "Fill" option for images
- Added a "Match Size" command to match height and width of selected objects