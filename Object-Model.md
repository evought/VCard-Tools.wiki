##Overview

This page will describe the conceptual relationships in the vCardTools classes, design concepts, and eventual design goals.

The following diagram describes the relationships between the vCardTools classes as of the [0.9 milestone](https://github.com/evought/VCard-Tools/milestones/0.9%20Initial%20Usable%20Release).
As this is the first 'real' release of the package, the diagram represents the design starting point.
It will be used to give the reader a good idea of how the classes interrelate as well as to identify issues
which will likely be targeted in future development.

![Class Relationship Diagram a/o Milestone 0.9](https://github.com/evought/VCard-Tools/blob/master/docs/vCardToolsClassDiagramAOMilestone0.9.png)

The package is encapsulated in the vCardTools namespace. The primary classes of interest are:

* vCard: the basic representation of the Contact record. Includes import/export to/from raw .vcf text format.

* vCardDB: the mechanism for vCards database persistence (see [[RDBMS Schema]]). It stores a PDO connection but does not take ownership of it. Some facilities are provided for listing/searching records.

* Template: a tool for highly configurable output of vCard records as HTML (or potentially any markup) via named fragments of text and recursive substitutions.
Templates can be defined on-the-fly or stored in .ini files and registered.
The *fallback* mechanism allows one Template to inherit definitions from a base template (to any depth), making it easy to redefine only the aspects of interest to a particular page, listing, or application.

Dependencies are carefully one-way. In other words, vCard may be used by itself, or vCardDB and Template may be used without the other.

##Typical Usage

A typical web application using these tools would provide HTML forms for creating/editing contacts (as well as
perhaps scripts for mass-import/export/migration), use the vCardDB for database persistence, and define
custom Template definitions in .ini files for display of cards. An application might use one Template for
summary information in search results, for instance, one for detailed Individual listings, one for Groups, one for Organizations, etc., which each share common fragments through the fallback mechanism. Contact handling
would then be integrated into the rest of the site's application logic and application-specific tables could
link to vCards by Contact IDs, such as to associate Contacts and events or loaned books.

##Issues and Directions

###vCard Internals

As hinted at in the diagram, vCard uses an array internally to store its properties.
Because the vCard spec allows a bewildering combination of properties, property structure, number of values
per property, and allowable parameters (often in an n-to-n relationship), this internal structure becomes
very complex, difficult at times to understand/access, and potentially error prone. In the long-run, this
complexity is best addressed by making Properties a first-class type, adding polymorphism and reflection so that the caller can readily determine the rules that apply to a specific property, and using Builder or Factory patterns where appropriate to assist in creating the correct type.
This refactoring will have to happen in several stages.

There are a couple of larger design issues that may make this refactoring more difficult and will need to be
addressed first, namely Multiple vCards and Raw vCard Support/Parsing.

###Multiple vCards

There is a odd multiple relationship where a vCard's *data* array may contain more vCards. This can make
access to properties and output of vCards (via Template or vCardCB for instance) extremely complicated. 
This feature was intended primarily to handle pre-4.0 vCard formats where properties such as AGENT which could actually embed other vCards. In vCard 4.0, all of these properties were eliminated and the RELATIONSHIP property makes links between vCards via UIDs. Therefore, with newer vCards, this problem goes away.
The Countable interface in vCard has therefore been deprecated and will be removed. By fixing the Raw vCard/Parsing issue (below), legacy ability to handle embedded vCards without cluttering the vCard class itself (that is, turn the embeds into RELATIONSHIPs during parsing).

###Raw vCard/Parsing

At the moment, the vCard class may be constructed with raw vCard (.vcf) text or a filename reference to such
text. On the other end, the __toString() magic produces the same format. In my initial project using the vCard class, this existing feature was extremely helpful for prototyping and testing the site as test data could be rapidly imported/exported via this format, bypassing the HTML forms. Wiping and reloading sets of test data was extremely easy. For end-users, such a capability allows them to import data from phones or COTS applications such as Outlook, web services, etc., as well as to rapidly export listings that interest them.
The possibility of auto-formatting QR codes also presents itself.

The parsing/output text, however, is most of the complexity of the vCard class, especially the oddities of
dealing with legacy versions, deprecated properties, and encodings (e.g. the AGENT issue outlined above).
Yet, even with this complexity, many vCard variations are not handled (and could not reasonably be).
Further, the vCard class then dual-functions as a parser and depends on file-handling. Small feature changes
(should we import from a URL as well?) have a potential to multiply complexity and require the user to fiddle
with vCard internals they have no real interest in.

The better design would be to remove the parsing/export capability completely from the class, leaving vCard
proper as no more than a structured container with reflection capability.
The parser/formatter function would then move into one or more utility classes, potentially sub-classable to
provide input parsing and output formatting. A clear place for legacy formats and migration is then created as well.

###Template Registry

Currently, Templates may be loaded from .ini files and may refer to other Templates (via _fallback) which are
potentially auto-loaded. A particular site/application, then, can have a set of customized Templates for
different views, reusing common fragments and potentially working from community Templates. The mechanism for
registering Templates is simply a static function and the loading mechanism is fragile. There is no way to
provide a search path for templates, for instance, to even configure the base directory, or for an application to load them from a different backing-store (the RDBMS, for instance).

It is a design goal, therefore, to break this out into a separate class, have a default implementation as a 
Singleton that the caller can configure (e.g. set a search path), and allow sub-classing for application-specific behavior.
