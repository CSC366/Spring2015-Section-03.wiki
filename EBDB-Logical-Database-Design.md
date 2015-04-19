### Logical Database Design

* Source Providers
  * SourceId
  * Name
  * Type
  * Phone Number
  * Date of Birth
  * Is Sole Proprietor
  * Gender
  * Established
  * Primary Key is SourceId

* Addresses
  * SourceId
  * Type
  * Street
  * City
  * Country
  * County
  * Post Code
  * Unit
  * Region 
  * Attribute SourceId is a foreign key referencing table Source Providers.
  * Primary key is SourceId and Type.

* Phone Numbers
  * Number
  * Primary key is Number

* Specialties
