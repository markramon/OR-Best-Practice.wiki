
## OneRoster Primer
Implementing OneRoster 1.1 from a technical perspective is quite straightforward.  Although this primer is focused towards technical administrators, it focuses on ideas that are not very technical in nature. This primer’s purpose is to ease adoption of the standard across the industry by helping technical administrators implement all aspects of OneRoster 1.1 as quickly as possible.
 
1. **Purpose of OneRoster**

OneRoster is a format for the exchange of Roster  data between applications that focuses on an enrollment model.  It has been bolstered with simplified grade passback information to present a very low bar for adoption that still yields useful, compatible products.  As developers approach implementation of products that use OneRoster, focusing on the objective of simplicity will help contextualize the data model and assist in making educated assumptions that are in line with the assumptions of other compatible products.

2. **Embracing the Models**

Although product lines may implement other overarching structures or names to various data elements, it is a best practice to view the overall model as a permanent migration.  Although internal data structures may remain intact permanently, the goal is to shift the underlying technology of the industry into a more unified format.  In other words, OneRoster 1.1 is a paradigm shift.

As an open and openly-developed standard, ownership and control of the models and the entire process are a member-driven effort.  Simply maintaining a mindset that is compatible with the independently-developed models that each company has built does not achieve the goals of IMS Global’s membership.  As a standard aiming to achieve a cultural shift across the industry, to standardize more than the interchange, any concerns or requests for future enhancement to OneRoster should be communicated to the members of the committee.

Every attempt is made to accommodate the needs of the industry within OneRoster 1.1. The standard is fundamentally about the exchange of data between educational systems that have always aimed to streamline the process.  From a technology perspective and business perspective, there is nothing better to pursue than this “community perspective.”  Adopt the models and the mindset as deeply as possible to streamline development efforts.

3. **Understanding the Specification**

As far as the specification goes, an effort has been made to delineate a self-descriptive standard.  Where possible, every attempt has been made to “eliminate the need for comments in code.”  The specification should be read as if it was a design goal, and where clarification is necessary, the standard is young enough that changes have been made to accommodate this mindset.  This practice is evidenced in key updates to the OneRoster 1.1 standard.  Columns were renamed to eliminate the need to customize names and to provide true clarity in meaning.

This functions partly as a clarification of the first point, where the purpose of the standard is described as a simplification of process, but also as a place to describe design decisions that should be implied within the specification once developers have worked with the standard for a brief period.

First and foremost is the idea of a sourcedId.  In many ways, this identifier functions as the primary key of an object across disparate systems.  It is the primary addressable identifier of any object.  Combined with an identifier for the source(District) and the collection(datatype), the sourcedId should be considered the primary key of a real-world entity.  This implicitly forbids re-use to represent different entities and defines a soft delete mindset because students may return to a system.

The idea of a “primary key” reflecting a real-world entity is clearly represented in the foreign key columns as well. Any column that references another entity within the same set of networked systems should end with the word “sourcedId” and starts with the name of the collection or sub collection.  In other words, “classSourceId” can be very easily read as a sourcedId from the collection of classes and “studentSourcedId” can be very easily read as a sourcedId from the collection of users, but further constrained to rows of type student.

4. **Implementing Deltas**

The goal of this standard is to make the data that represents teachers, students and the link between them universal and dynamic throughout an environment of disparate systems.

Leveraging the idea of soft deletes, any record that is not represented in a “current state” can be safely marked as removed.  As the model imposes referential integrity and semantic completeness, any record that may need to be created or recreated must be transmitted with enough information to recreate a new current state.

Implementing imports and exports without deltas should be considered the preferred manner of data transfer.  The specification breaks down when it comes to handling delta files that are provided to a data system.  If an application is meant to import delta files, developers must come up with some way of handling a mixed set of files which are supposed to guarantee referential integrity and semantic completeness, but the data system is not provided enough information to validate any of that.  Rather than implement delta functionality, it is therefore a best practice to import “bulk files” and calculate deltas internally to reduce the overwrite burden.



