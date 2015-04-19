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

* Mastered Providers
  * MasterId
  * Name
  * Type
  * Date of Birth
  * Is Sole Proprietor
  * Gender
  * Established
  * Primary Key is MasterId

* Audit
  * Audit Number
  * Date
  * Comment
  * Code Line
  * Active

* Phone Numbers
  * MasterId
  * Phone Number
  * Attribute Master Id is a foreign key referencing table Mastered Providers
  * Primary Key is MasterId and Phone Number

* MasteredSpecialty1
  * MasterId
  * Specialty Code
  * Attribute MasterId is a foreign key referencing table Mastered Providers
  * Primary Key is MasterId and Specialty Code

* MasteredSpecialty2
  * MasterId
  * Specialty Code
  * Attribute MasterId is a foreign key referencing table Mastered Providers
  * Primary Key is MasterId and Specialty Code

