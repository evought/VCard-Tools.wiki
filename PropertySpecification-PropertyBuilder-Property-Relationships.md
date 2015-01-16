As a result of the refactoring of VCard in 0.9.3, Properties are first-class types, defined by the [Property interface](https://github.com/evought/VCard-Tools/blob/master/src/Property.php).

The behavior of individual properties in RFC 6350/VCard 4.0 is quite complex, allowing numbers of property instances and logical values, different parameters in different combinations, different permitted values of those parameters, and, in some cases, different interpretations of what the parameters mean depending on the name of the property. For the most part, these behaviors fall into loose categories. The goal of the PropertySpecification/PropertyBuilder/Property types in vCardTools is to help the programmer deal with the inherent complexity of RFC 6350 types (and the complex human social constructs they represent) in the most
straight-forward way as possible while detecting and protecting against common errors.

## Property Type Mix-ins ##

To that end, a Property is modeled as an interface with the loose categories of property behaviors identifiable in the specification modeled as subtypes. The subtypes grow out of, but do not strictly follow, the private property metadata in the original [Nuovo vCard Parser](https://github.com/nuovo/vCard-parser) class.
A property may by Typeable, for instance, modeled by [TypedProperty](https://github.com/evought/VCard-Tools/blob/master/src/TypedProperty.php), it may have simple fields ([SimpleProperty](https://github.com/evought/VCard-Tools/blob/master/src/SimpleProperty.php)) or structured fields ([StructuredProperty](https://github.com/evought/VCard-Tools/blob/master/src/StructuredProperty.php)).

As the RFC permits these behaviors in various combinations, e.g.: a property with structured fields may or may not be typed, the combinations are represented by PHP interfaces and traits as mix-ins. Thus, [TypedStructuredProperty](https://github.com/evought/VCard-Tools/blob/master/src/TypedStructuredProperty.php). 

## Class Relationships ##

The major class relationships are shown:

![Property-PropertyBuilder Class Relationship Diagram a/o Milestone 0.9.3](https://github.com/evought/VCard-Tools/blob/master/docs/Property_PropertyBuilder_relationshipsAOMilestone0.9.3.png)

### PropertySpecification ###

The PropertySpecification(https://github.com/evought/VCard-Tools/blob/master/src/PropertySpecification.php) class translates many of the requirements of the RFC into PHP code that the programmer can use to determine what is required for each Property and how to build one to order. PropertySpecification implements part of the Factory pattern by returning the correct implementation of a PropertyBuilder on request.

In the initial implementation, PropertySpecifications are part of a static array in VCard with several utility methods. It is expected that this may grow into a registry outside VCard in the future, especially if vCardTools eventually supports non-VCard structures built on Properties, such as calendars and tasks.
PropertySpecification attempts to deal sensibly with the allowed numbers of Property logical and actual instances for each property in the RFC (Multiplicity and Cardinality) and to provide a mechanism for supplying detailed constraints to the PropertyBuilder subtype (e.g. allowed values for the TYPE parameter),
leaving the actual behavior to be sorted out through polymorphism.

## PropertyBuilder ##

PropertySpecification provides a [PropertyBuilder](https://github.com/evought/VCard-Tools/blob/master/src/PropertyBuilder.php). PropertyBuilder/Property implement the Builder pattern.
PropertyBuilder helps the programmer specify what they want in a Property by setting values and parameters and then the build() method constructs and returns a valid instance.
Property therefore follows the principle that all instances are valid instances; incomplete or partial Properties are avoided.
Property retains a reference to its defining Specification, allowing the caller to later interrogate its constraints.
This facilitates safe storage of properties even without the caller having to know which properties it is
dealing with ahead of time.

![Property/PropertyBuilder Class Hierarchy](https://github.com/evought/VCard-Tools/blob/master/docs/PropertyHierarchy.png)

Each of the subtypes generally appears in pairs with the Property/PropertyBuilder lines therefore being mirrored: StructuredPropertyBuilder paired with StructuredProperty, TypedPropertyBuilder paired with TypedProperty, etc. Because the pairs are necessarily tightly coupled and a Builder is needed to create each Property subtype, the testcases are named after the Builder and only one test class need be provided per pair of concrete classes. As PHP does not support multiple inheritance, interfaces represent the mix-in API and traits are used behind the scenes to organize reusable code.
Potentially, this makes it easy to stub out Properties/PropertyBuilders for testing or to create persistent-storage doubles.

The class hierarchy diagram is intentionally incomplete.
In particular, as noted, it leaves out most of the traits used to reuse code within the hierarchy.
It is also possible that this diagram may be outdated by future changes.
It is intended to show how the classes/interfaces/traits are intended to be related, however, and the API documentation always contains complete generated inheritance diagrams for the current version.