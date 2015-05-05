### Logical Database Design

[SQL DDL Commands](https://docs.google.com/document/d/1I8vFSn9om8zBl7l8khs-9FoAiq9G8oNqtHNfMbh-A0M/edit?usp=sharing)  
[SQL DDL Clean Up](https://docs.google.com/document/d/1YYYsNMhjutyWT7al4ROFwHOSzyOsOSDvVCGQmb6sT6M/edit?usp=sharing)

* Source Providers
  * Attributes
    * SourceId - INT
    * Name - VARCHAR
    * Type - CHAR
    * Date of Birth - DATE
    * Is Sole Proprietor - BOOLEAN
    * Gender - CHAR
    * Established - VARCHAR
    * Primary Specialty - INT
    * Secondary Specialty - INT
    * Phone Number - VARCHAR
  * Attributes Primary Specialty and Secondary Specialty are foreign keys referencing table Specialties
  * Primary Key is SourceId

* Addresses
  * Attributes
    * SourceId - INT
    * Type - CHAR
    * Street - VARCHAR
    * City - VARCHAR
    * Country - VARCHAR
    * County - VARCHAR
    * Post Code - VARCHAR
    * Unit - VARCHAR
    * Region - VARCHAR
  * Attribute SourceId is a foreign key referencing table Source Providers.
  * Primary key is SourceId and Type.

* Specialties
  * Attributes
    * ID - INT
    * Parent ID - INT
    * Code - VARCHAR
    * Description - VARCHAR
    * URL - VARCHAR
  * Primary key is Code

* PhoneNumber
  * Attributes
    * SourceId - INT
    * Phone Number - VARCHAR
  * Primary key is SourceId
  * Attribute SourceId is Foreign Key referencing table SourceProviders 

* Mastered Providers
  * Attributes
    * MasterId - INT
    * Name - VARCHAR
    * Type - CHAR
    * Date of Birth - DATE
    * Is Sole Proprietor - BOOLEAN
    * Gender - CHAR
    * Established - DATE
  * Primary Key is MasterId

* Audit
  * Attributes
    * Audit Number - INT
    * Date - DATETIME
    * Comment - VARCHAR
    * Code Line - INT
    * Active - BOOLEAN
  * Primary key is Audit Number

* MasteredHasPhoneNumber
  * Attributes
    * MasterId - INT
    * SourceId - INT
  * Attribute Master Id is a foreign key referencing table Mastered Providers
  * Attribute SourceId is a foreign key referencing table PhoneNumbers
  * Primary Key is MasterId and SourceId

* MasteredSpecialty1
  * Attributes
    * MasterId - INT
    * Specialty ID - INT 
  * Attribute MasterId is a foreign key referencing table Mastered Providers
  * Attribute SpecialtyId is a foreign key referencing table Specialties
  * Primary Key is MasterId and Specialty ID

* MasteredSpecialty2
  * Attributes
    * MasterId - INT
    * Specialty ID - INT
  * Attribute MasterId is a foreign key referencing table Mastered Providers
  * Attribute SpecialtyId is a foreign key referencing table Specialties
  * Primary Key is MasterId and Specialty ID

* MasteredWorksAt 
  * Attributes
    * MasterId - INT
    * SourceId - INT
  * Attribute MasterId is a foreign key referencing table Mastered Providers.
  * Attribute SourceId is a foreign key referencing table Source Providers.
  * Primary Key is MasterId and SourceId

* ReceivesMasteredMailAt
  * Attributes
     * MasterId - INT
     * SourceId - INT
  * Attribute MasterId is a foreign Key referencing table Mastered Providers.
  * Attribute SourceId is a foreign Key referencing table Source Providers.
 * Primary key is MasterId and SourceId

* Changes
  * Attributes
    * Audit Number - INT
    * MasterId - INT
    * SourceId - INT
  * Attribute Audit Number is a foreign key referencing table Audits.
  * Attribute MasterId is a foreign key referencing table Mastered Providers.
  * Attribute SourceId is a foreign key referencing table Source Providers.

SQL should be able to handle all our constraints.