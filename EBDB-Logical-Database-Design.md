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
  * Primary Specialty
  * Secondary Specialty
  * Attributes Primary Specialty and Secondary Specialty are foreign keys referencing table Specialties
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
  * Code
  * Description
  * Primary key is Code
