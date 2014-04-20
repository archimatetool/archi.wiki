_**Code name:** First ArchiMate journey_

This page aims at describing Archi 2.8 features and enhancements. In an attempt to provide clear guidance for development, a "story" has been defined to help focus on features or use cases in a coordinated manner.

The choosen story is the first ArchiMate journey of an EA practitioner. Thus we will try to focus on typical workflows followed when one starts building models using ArchiMate:
* Collect material from several sources (CMDB, misc. referentials...).
* Import this material in Archi -> this leads us to the import/export request (what format...).
* Explore the model through the visualizer.
* Create a few first "high level" views. When starting EA, there's much chances that ArchiMate is not well known -> this leads us to the teaching/learning part of Archi (included ArchiMate specs, feature request around magic connector...).
* Export these views to share them with stakeholders -> This leads us to the reporting features.

You'll note that repository features are not (yet) needed at this stage because a "beginner" will not be at the maturity level which requires this kind of features. When climbing the ladder of maturity level, some more specific workflows or use-cases will appear (collaborative work, scripting engine...) but that's for another release.

Starting with these requirements, we can then try to figure how to improve Archi to best cover these needs. Here is a feature list comming in mind:
* Simple, text based (CSV), export import capability.
* Viewpoint based filter.
* Documentation enhancements.
* Enhance the magic connector to show all possible relations based on 2 elements independently of which one is the source and which one is the target (each time I use the magic connector I have to use it twice to see all possible relations). E.g the popup menu could have 2 "sections": direct and reverse.
* Reporting feature: to be honest I think it should be fully rewritten (more on this in another post when I will find time), but at least we could better document how to customize a report, how to build one from scratch... We could also add more report templates to cover matrices and catalogs (which are both popular requests). Last, the jasperreport lib included is really old and should be updated (today one has to use the old 4.5.1 version of iReport to work with Archi).