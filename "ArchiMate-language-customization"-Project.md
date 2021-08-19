## Context
The projet [ArchiMate language customization (specialization and custom notation)](https://github.com/archimatetool/archi/projects/6) has been launched in 2021 to support language customization [as described in the specification](https://pubs.opengroup.org/architecture/archimate3-doc/chap15.html#_Toc10045464).

It borrows ideas from and should cover or replace:
- Herve's [specialization plugin](https://github.com/archi-contribs/specialization-plugin)
- https://github.com/archimatetool/archi/wiki/ArchiMate-language-customization-in-Archi
- https://github.com/archimatetool/archi/wiki/Ideas-for-a-nice-and-elegant-way-to-implement-profiles-and-concepts-customization
- https://github.com/archimatetool/archi/wiki/Pattern-based-modelling-with-Archi

## Requirements

Language customization in Archi should cover:
- **Definition of profiles.** in ArchiMate, a profile is a named set of properties that can be then _applied_ to any kind of concept. Profiles are often used to centrally manage sets of properties with a common goal. For example, one could define a "Cost" profile containing two properties "One-time Cost" and "Running Costs" and apply them to elements used to model company assets such as servers, applications, facilities... You can also see profiles as name spaces for properties.
- 

[2021/08/19] Status update

