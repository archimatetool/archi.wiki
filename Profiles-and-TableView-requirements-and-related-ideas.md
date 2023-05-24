## Profiles

As per ArchiMate specifications, a profile is a named group of properties that can be defined and use (applied) on concepts.

A Profile can be empty (i.e. it has a name but contains no properties).

A Profile can be generic (i.e. can be deployed onto any type of concept) or specific (i.e can be deployed only on a specific type of concept).

### Example
One could define a "Cost" profile which contains two properties:
- "Development Cost" (optional)
- "Running Cost" (mandatory)

These two properties uses the custom type/structure "Currency" which is defined as a number (value) and a string (currency)

When applied to a concept, for example a "SAP" Application Component, then the user should see these two properties somewhere and be forced to enter a value for "Running Cost".

### Relation with Specialization
A specialization is in fact nothing more than a (potentially empty) Profile. In such case it is called a Specialization Profile. A Specialization Profile is always specific (relates to a specific type of concept).

### Implementation Guidelines
The Specializations Manager should be renamed Profile Manager and should support the following feature:
- Allow definition of custom/structured types. A new structured type has a name (e.g. 'Cost') and a list of typed, named attributes (e.g. 'Value' as number and 'Currency' as string). Attributes types are native/simple types such as number, string, date...
- Allow definition of Profiles, which have
  - a name,
  - an optional ArchiMate type,
  - an optional 'Is Specialization' boolean attribute (if set to 'true', then the ArchiMate type becomes mandatory, and an optional image can be defined),
  - a (potentially empty) list of properties, each of which is defined by a name, a type (which can be either native/simple type of a custom/structured type), an optional default value, and an optional 'Mandatory' boolean attribute.

On each ArchiMate Element, it is still possible to set a specialization (taken from the list of profiles having the 'Is Specialization' attribute set to 'true'). In such case it also applies the Profile to the concept (see below).

In addition, a new 'Profiles' sub tab of the Properties view should be added (ie. alongside the usual 'Main', 'Properties' and 'Annalysis' sub tabs). This could be very similar to the current 'Properties' tab and should support the following feature:
- on the right...
  - a '+' (add) button allows the user to apply a Profile on the concept.
  - a 'x' (remove) button allows the user to remove a Profile from the concept.
  - a 'cog' button allows the user to access the Profiles Manager.
- on the left...
  - a table shows three columns: Profile, Property Name, Property Value
  - as soon as a Profile is applied to a concept, each of its properties is shown on this table (one row each), and the user can then enter a value for each of them. If a mandatory property is unset, then the user should not be allowed to select another concept or another UI element.

### Known challenges
- Managing custom/structured types can be painful: how does it look like when the user enter a 'Cost' value? Maybe a small dialog appears when the user clicks somewhere into the 'Property Value' cell, and shows the list of attributes ('Value' and 'Currency')?


## TableView