This page is a quick-reference for VCard-related standards and definitions.

# The VCard Standards #

VCard has gone through three major revisions from the original Versit proposal (VCard 2.1) as well as some minor errata and one minor update.

* [RFC 6350/VCard 4.0](https://tools.ietf.org/html/rfc6350)

* [RFC 6868, "Parameter Value Encoding in iCalendar and vCard"](https://tools.ietf.org/html/rfc6868) An update to VCard 4.0 correcting problems with escaping parameter and property values.

* [RFC 2426/VCard 3.0](https://www.ietf.org/rfc/rfc2426.txt)

* [VCard 2.1, Versit proposal (RTF)](http://www.imc.org/pdi/vcard-21.rtf)

* [Wikipedia VCard entry](http://en.wikipedia.org/wiki/VCard) Links together some odd tidbits, including information on vendor extensions to VCard (X-properties).

# VCard Extensions #

* [IANA VCard Elements Registry](http://www.iana.org/assignments/vcard-elements/vcard-elements.xhtml) Is the official registry for VCard Elements (parameters, properties, VALUE data types, parameter and property values (e.g. permitted TYPEs)). This includes the standard elements of RFC 6350 and any new types since registered and is thus the normative reference for such elements at any particular point in time.

* [RFC6473, "vCard KIND:application"](http://tools.ietf.org/html/rfc6473) The definition for KIND:application.

* [RFC 6869, "vCard KIND:device"](http://tools.ietf.org/html/rfc6869) The definition for KIND:device.

* [RFC 6715, "vCard Format Extensions: Representing vCard Extensions Defined by the
     Open Mobile Alliance (OMA) Converged Address Book (CAB) Group"](http://tools.ietf.org/html/rfc6715) Defines EXPERTISE, HOBBY, INTEREST, ORG-DIRECTORY.

# MIME Standards #

The Multipurpose Internet Mail Extensions (MIME) standards provide foundational definitions for many parts of VCard, including syntax and encoding rules, MIME Media Types, and so forth.

* [RFC 2045, "MIME Part 1"](https://tools.ietf.org/html/rfc2045)

* [RFC 2046, "MIME Part 2"](https://tools.ietf.org/html/rfc2046)

* [RFC 4288, "Media Type Specifications and Registration Procedures"](https://tools.ietf.org/html/rfc4288) Dealing specifically with MIME Media Types.

* [RFC 822, "STANDARD FOR THE FORMAT OF ARPA INTERNET TEXT MESSAGES"](https://tools.ietf.org/html/rfc822) Provides definitions for base-level ABNF constructs, such as quoting and escaping rules, the quoted-printable format used by VCard 2.1 and so forth.

* [IANA Media Types reference](http://www.iana.org/assignments/media-types/media-types.xhtml)

# Formats #

References for alternative formats for VCards.

* [RFC 7095, "jCard: The JSON Format for vCard"](http://tools.ietf.org/html/rfc7095)

* [hcard 1.0 microformat](http://microformats.org/wiki/hcard)

* [RFC 6351, "xCard: vCard XML Representation"](https://tools.ietf.org/html/rfc6351)
