## April 15

ER Diagram modified. Source entity no longer sub-classed to provider Entity. Source entity now related to Provider entity by Equivalence relationship.


ER Diagram modified. Arrow between Audit and aggregation moved. Now properly displays One-to-One relationship.


ER Diagram modified. Address Entity changed from weak entity set to strong Entity set. Answers, Practices At, and Mail To relationships updated accordingly.

## April 20

ER Diagram Wiki page modified. Now correctly reflects changes made to ER Diagram on April 20.

## April 27

DB-setup Modified. Individual Table removed. Organization Table Removed. Collapsed into Source(provider) table to hold the same information

DB-setup Modified. Specialty Table Modified. Added PARENT_ID changed description attribute to DEFINITION. Now has Foreign Key to itself pointing PARENT_ID to ID.

##April 29

ER Diagram Modified. Primary and secondary relationship sets corrected. Now correctly shows many-to-one relationship between providers and specialties.

ER Diagram Modified. flag attribute added to Mastered Specialties Relationship. It distinguishes between a primary and secondary relationship.

ER Diagram Modified. Mastered Provider relationship removed. It was redundant with Crosswalk relationship.

ER Diagram Modified. Answers relationship set corrected. Now correctly shows a one to one relationship between "Provider" and "Phone."

ER Diagram Modified. Address relationship set now weak. Its Identifying Owner is "Provider". Its identifying Relationship is "Addressed At."

ER Diagram Modified. Removed Source entity set and Equivalent relationship set. Audit now relates to aggregation over "Provider" and "Master". 

Logical Database Design Document Changed. Now reflects changes to the ER Diagram.

DB-setup Changed. Now reflects the re-written Logical Database Design Document.

DB-cleanup Changed. Now reflects the re-written Logical Database Design Document.

##May 4

ER Diagram Modified. Relationship between Provider and Phone removed.

ER Diagram Modified. Phone Is now a weak entity set owned by Master.

##May 31

Class Skeletons created