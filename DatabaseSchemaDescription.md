# Overview of the database schema

What's described here is a new database schema which is set out to replace an older schema inherited from an old Perl code base (before the whole IETF system is migrated, you will need to go through the [DatabaseSchemaConversion](https://github.com/ietf-svn-conversion/datatracker/wiki/DatabaseSchemaConversion) to import data into these models). 

The base of the new schema is in three parts, document, person and group models. Note that in Django terms, a model is a table in the database.

The *document models* keep track of various kinds of documents and the changes that happen to them. The `Document` model represents an Internet Draft or RFC or various other kinds of documents such as WG charters.

Most information on a document is in the attributes on this model, although some state that results from the interactions with the documents is tracked through `DocEvent`. Old document state is saved in `DocHistory` as with a version control system.

`DocEvent` models changes to a document. Each time something occurs in connection to a document, e.g. a new revision of an I-D or a change of IESG state, a `DocEvent` is generated capturing a description and who did the change when.

In some cases, it's necessary to capture more information for later use, e.g. for new revisions, the revision number is saved. This is handled by deriving a new model from `DocEvent`. For instance, ballot positions for Area Directors are handled in this manner. When an AD vote, a new ballot event is added to the database; hence, for each AD one can find their position as the latest (if any) ballot position added for them for the document.

`DocAlias` is used as a lookup table for documents since some documents can have multiple names and `RelatedDocument` tracks various relationships (updates, replacements, etc.) between documents in a generic manner.

The *person models* keep track of IETF'ers and their email addresses. The main entity is `Person` with `Alias` as a lookup table. The related `Email` model is in some places used as the link to the person to indicate that the person is associated through this particular email.

The *group models* keep track of the various kinds of groups in IETF, WGs, areas, etc. Each `Group` model has a name and an acronym and can have a parent, e.g. a WG will usually have an area as parent. Groups have a `GroupHistory` model with a copy of the attributes and a `GroupEvent` model for tracking what has happened to the group. Persons and groups are connected through `Role` that captures that a given person has a given role within a group, e.g. being the chair.

A general principle in these models is that multiple related concepts sometimes map to the same model. A consequence is that not all fields are used in all instances, for example a WG charter document will hardly find any use for an RFC editor state intended for Internet Drafts. The advantage of this intentional, somewhat loose mapping is fewer models (i.e. a much easier to understand schema) and code reuse.
