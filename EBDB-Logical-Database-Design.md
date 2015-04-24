### Logical Database Design

[SQL DDL Commands](https://docs.google.com/document/d/1I8vFSn9om8zBl7l8khs-9FoAiq9G8oNqtHNfMbh-A0M/edit?usp=sharing)  
[SQL DDL Clean Up](https://docs.google.com/document/d/1YYYsNMhjutyWT7al4ROFwHOSzyOsOSDvVCGQmb6sT6M/edit?usp=sharing)

* Source Providers
  * Attributes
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
  * Attributes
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

* Specialties
  * Attributes
    * Code
    * Description
  * Primary key is Code

* Mastered Providers
  * Attributes
    * MasterId
    * Name
    * Type
    * Date of Birth
    * Is Sole Proprietor
    * Gender
    * Established
  * Primary Key is MasterId

* Audit
  * Attributes
    * Audit Number
    * Date
    * Comment
    * Code Line
    * Active
  * Primary key is Audit Number

* Phone Numbers
  * Attributes
    * MasterId
    * Phone Number
  * Attribute Master Id is a foreign key referencing table Mastered Providers
  * Primary Key is MasterId and Phone Number

* MasteredSpecialty1
  * Attributes
    * MasterId
    * Specialty Code
  * Attribute MasterId is a foreign key referencing table Mastered Providers
  * Primary Key is MasterId and Specialty Code

* MasteredSpecialty2
  * Attributes
    * MasterId
    * Specialty Code
  * Attribute MasterId is a foreign key referencing table Mastered Providers
  * Primary Key is MasterId and Specialty Code

* MasteredWorksAt 
  * Attributes
    * MasterId
    * SourceId
    * Type
  * Attribute MasterId is a foreign key referencing table Mastered Providers.
  * Attribute SourceId is a foreign key referencing table Source Providers.
  * Primary Key is MasterId, SourceId, and Type

* ReceivesMasteredMailAt
  * Attributes
     * MasterId
     * SourceId
     * Type
  * Attribute MasterId is a foreign Key referencing table Mastered Providers.
  * Attribute SourceId is a foreign Key referencing table Source Providers.
 * Primary key is MasterId, SourceId, and Type.

* Changes
  * Attributes
    * Audit Number
    * MasterId
    * SourceId
  * Attribute Audit Number is a foreign key referencing table Audits.
  * Attribute MasterId is a foreign key referencing table Mastered Providers.
  * Attribute SourceId is a foreign key referencing table Source Providers.

SQL should be able to handle all our constraints.