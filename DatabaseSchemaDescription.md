# Overview of the database schema

What's described here is a new database schema which is set out to replace an older schema inherited from an old Perl code base. Before the whole IETF system is migrated, you will need to go through the [DatabaseSchemaConversion](https://github.com/ietf-svn-conversion/datatracker/wiki/DatabaseSchemaConversion) to import data into these models.

The base of the new schema is in three parts, document, person and group models. Note that in Django terms, a model is a table in the database.

To illustrate the differences between the old and new schema, you could take a
peek at a diagram of the [old](http://merlot.tools.ietf.org/src/db/new/redesign/old-models.png) and [new](http://merlot.tools.ietf.org/src/db/iola/conversion/redesign/models.png) schema.

## Document models

These models keep track of various kinds of documents and the changes that happen to them. The `Document` model represents an Internet Draft or RFC or various other kinds of documents such as WG charters. Most information on a document is in the attributes on this model, although some state that results from the interactions with the documents is tracked through `DocEvent`, e.g. if the document has been scheduled for an IESG agenda.

Old document state is saved in `DocHistory` as with a version control system - to avoid duplicating the attribute definitions, `Document` and `DocHistory` actually share a common base class `DocumentInfo` where you can find the attributes (this is just a Django trick, the tables are entirely separate).

`DocEvent` models changes to a document. Each time something occurs in connection to a document, e.g. a new revision of an I-D or a change of IESG state, a `DocEvent` is generated capturing a description and who did the change when. In some cases, it's necessary to capture more information for later use, e.g. for new revisions the revision number is saved. This is handled by inheriting a new model from `DocEvent` (the inheritance is different from the `DocumentInfo` one, the new model actually shares a table with `DocEvent`).

Generally, no `DocEvents` are ever modified, instead a new event overriding the old one should be created. For instance, ballot positions for Area Directors are handled through a derived `BallotPositionDocEvent`. When an AD vote, a new ballot event is added to the database so for each AD we can find the AD's current position as the latest (if any) ballot position added for the AD for the document.

`DocAlias` is used as a lookup table for documents since some documents can have multiple names and `RelatedDocument` tracks various relationships (updates, replacements, etc.) between documents in a generic manner.

## Person models

These models keep track of IETF'ers and their email addresses. The main entity is `Person` with `Alias` as a lookup table with a related `Email` model. `Email` is in some places used as the link to the person to indicate that the person is associated through this particular email.

Persons are optionally linked to `User` which is the standard Django class for representing someone who can log in, available in most views as `request.user`.

## Group models

These models keep track of the various kinds of groups in IETF: WGs, areas, etc. Each `Group` model has a name and an acronym and can have a parent, e.g. a WG will usually have an area as parent. Groups have a `GroupHistory` model with a copy of the attributes and a `GroupEvent` model for tracking what has happened to the group. These work in the same manner as for documents. Persons and groups are connected through `Role` that captures that a given person has a given role within a group, e.g. being the chair.

Access control is handled implicitly through the roles. For instance, functionality that is only available to Area Directors is guarded by a test that looks up the logged-in person and only allows the view to continue if the person has an Area Director role.

## Some notes

A general principle in these models is that multiple related concepts sometimes map to the same model. As a consequence, not all fields are used in all instances. The advantage of this intentionally somewhat loose mapping is fewer models (i.e. a much easier to understand schema) and code reuse.
