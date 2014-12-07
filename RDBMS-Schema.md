The RDBMS schema is currently targeted at MySQL. At some later date, and if there is interest, an effort might be made to generalize the SQL to other databases. This would not be difficult and it would make testing much
easier, for instance, to be able to use a PDO in-memory database in unit test cases. However, I don't have a current need for the capability. The SQL definitions are provided in [vcard.sql](https://github.com/evought/VCard-Tools/blob/master/sql/vcard.sql). Here we will describe the conceptual relationships.

The schema is centered around the CONTACT table. There are a number of subsidiary tables for storing properties of a CONTACT, but all of the relationships take basically the same form, as will be illustrated by CONTACT_MAIL_ADDRESS and the vCard ADR property:

![CONTACT_MAIL_ADDRESS and related TABLES](https://github.com/evought/VCard-Tools/blob/master/docs/vcard_entity_relationships.png)

ADR is a structured vCard property. A given vCard may have 0..n ADR properties and each ADR has multiple fields.
Further, a TYPE parameter describes the relationship of the ADR to the CONTACT (e.g. "work", "home").
In order to normalize these relationships, we end up with three subsidiary tables (we use conceptual names in the diagram and in this discussion for readability; refer to the SQL for actual table/column names):

* An Address table to store the actual fields of the ADR property.

* A Contact Rel Address table to link the ADR property's values to the Contact.

* A Address Rel Types table to link an individual Address to zero or more TYPE parameters.

It should be noted that Addresses are not reused in this model. In other words, if two Contacts have textually identical ADR records, they have two separate entries in the Address table with duplicated data. This is necessary to disentangle many-to-many relationships, to avoid copy-on-write issues when one of the Addresses is edited, to establish ownership of subsidiary records for clear deletion behavior, and, perhaps for the most
important reason, external vCard relationships have no way of referencing a specific address *instance* by any
sort of unique identifier, so we have no practical way to maintain links between identical addresses, anyway.
This leads to the design principle that each Contact is *self-contained* in and out of the database.

This basic relationship is replicated across a number of properties.
In theory, we could maintain a single table for the TYPE parameter shared by all subsidiary tables, but in
practice this becomes very messy. The rules for parameters, including type, change from vCard property to
property (for TEL v. ADR, for instance), and we would have to do an additional layer of indirection to figure
out which type entry goes to which subsidiary table (and then police that on insertion/deletion) which does not seem to save us any complexity versus a mess of TYPE link tables.
This is really a polymorphic relationship and not directly representable in a (pure) RDBMS.