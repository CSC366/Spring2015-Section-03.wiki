This is [Rogaine Solutions](https://github.com/CSC366/Spring2015-Section-03/wiki/Rogaine-Solutions)'s document for Lab 2, 3, and 5 : Database requirements and design with revisions

**Team Members**
 * Mandy Chan
 * Luis Cuellar
 * Ryan Huang
 * Aaron Koeppel
 * Daniel Williams
 
##Contents
 * [Changelog](https://github.com/CSC366/Spring2015-Section-03/wiki/Rogaine-Solutions-DDB-Changelog)
 * [Entity Sets](#lab2-es)
 * [Relationship Sets](#lab2-rs)
 * [Class Hierarchies/Aggregates](#lab2-cha)
 * [ER Diagram](#lab2-erd)
 * [Logical Design - Relational Tables](#lab2-rt)
 * [SQL DDL Commands](#lab2-sql)

<a name="lab2-es"/>
##Entity Sets


###Providers

 * Type `String`
 * Name `String`
 * **MasterID** `int`

###Individuals

 * Gender `char(1)`
 * Date of Birth `DateTime`


###Organizations

 * Established `DateTime`


###Specialties

 * **ID** `String`
 * Title `String`
 * ParentId `int`
 * Code `String`
 * Definition `String`

###Locations

 * **ID** `int`
 * Street `String`
 * Unit `String`
 * City `String`
 * Region `String`
 * Postal Code `String`
 * County `String`
 * Country `String`

###PhoneNumbers

 * Phone Number `String`


###AuditRecords

 * **sourceID**: `integer`
 * masterID: `integer`
 * explanation: `string`

###Source
 * **sourceID** `int`
 * Type `String`
 * Name `String`
 * Gender `char(1)`
 * DOB `DateTime`
 * Is Sole Proprietor `boolean`
 * Mailing Street `String`
 * Mailing Unit `String`
 * Mailing City `String`
 * Mailing Region `String`
 * Mailing Postal Code `String`
 * Mailing County `String`
 * Mailing Country `String`
 * Mailing Phone `String`
 * Practice Street `String`
 * Practice Unit `String`
 * Practice City `String`
 * Practice Region `String`
 * Practice Postal Code `String`
 * Practice County `String`
 * Practice Country `String`
 * Practice Phone `String`
 * Primary Specialty `String`
 * Secondary Specialty `String`

<a name="lab2-rs"/>
##Relationship Sets

###LocatedAt

 * **Participating Sets** : Provider, Location
 * **Multiplicity** : Many-to-Many
 * **Attributes** : Type

###Call

 * **Participating Sets** : Provider, ContactInfo
 * **Multiplicity** : Many-to-Many

###HasSpecialty

 * **Participating Sets** : Provider, Specialty
 * **Multiplicity** : Many-To-Many
 * **Attributes** : Type

##SpecialtyParent

 * **Participating Sets** : Specialty, Specialty
 * **Multiplicity** : Many-To-Many

###Involves

 * **Participating Sets** : AuditRecords, Provider
 * **Multiplicity** : Many-To-One

###MapsTo

 * **Participating Sets** : AuditRecords, Source

<a name="lab2-cha"/>
##Class Hierarchies/Aggregates

 * Provider
   * Individuals *is a CleanProvider*
   * Organizations *is a CleanProvider*

 * CleanProvider
   * CleanIndividuals *is a CleanProvider*
   * CleanOrganizations *is a CleanProvider*

<a name="lab2-erd"/>
##ER Diagram

![ER Diagram](http://i.imgur.com/DuvQUZr.png)

<a name="lab2-rt"/>
##Relational Tables

###Providers
 * masterID: `integer`
 * name: `string`
 * type: `string`
 * *masterID is primary key*

###Individuals
 * masterID: `integer`
 * gender: `string`
 * dateOfBirth: `date
 * *masterID is primary key*
 * *masterID is a foreign key referencing table Providers*

###Organizations
 * masterID: `integer`
 * established: `date`
 * *masterID is primary key*
 * *masterID is a foreign key referencing table Providers*

###CleanProviders
 * sourceID: `integer`
 * name: `string`
 * type: `string`
 * *sourceID is primary key*
 * *sourceID is foreign key referencing SourceData*

###CleanIndividuals
 * sourceID: `integer`
 * gender: `string`
 * dateOfBirth: `date
 * *sourceID is primary key*
 * *sourceID is a foreign key referencing table CleanProviders*

###CleanOrganizations
 * sourceID: `integer`
 * established: `date`
 * *sourceID is primary key*
 * *sourceID is a foreign key referencing table CleanProviders*

###CleanProviderSpecialty
 * sourceID: `integer`
 * specialtyID: `integer` 
 * type: `string`
 * *(sourceID, type) is primary key*
 * *specialityID is foreign key referencing Speciality*
 * *sourceID is foreign key referencing CleanProviders*

###Specialities
 * id: `integer`
 * code: `string`
 * description: `string`
 * *nameID is primary key*

###ProviderSpecialty
 * masterID: `integer`
 * specialityID: `integer`
 * type: `string`
 * *(masterID, specialityID, type) is primary key*

###SpecialtyParent
 * Parent: `string`
 * Child: `string`
 * *(Parent, Child) is primary key*
 * *Parent is foreign key referencing Specialty*
 * *Child is foreign key referencing Specialty*

###Locations
 * id: `integer`
 * street: `string`
 * unit: `string`
 * city: `string`
 * region: `string`
 * postal: `string`
 * county: `string`
 * country: `string`
 * type: `integer`
 * *id is primary key*

###LocatedAt
 * masterID: `integer`
 * locationID: `integer`
 * type: `string`
 * *(masterID, locationID) is primary key*
 * *masterID is a foreign key referencing Providers*
 * *locationID is a foreign key referencing Locations*

###CleanLocatedAt
 * sourceID: `integer`
 * locationID: `integer`
 * type: `string`
 * *(sourceID, locationID, type) is primary key*
 * *sourceID is foreign key referencing CleanProviders*
 * *locationID is foreign key referencing Locations*

###PhoneNumbers
 * sourceID: `integer`
 * phoneNumber: `string`
 * *sourceID is primary key*
 * *sourceID is foreign key referencing CleanProviders*

###CleanedProviderPhone
 * masterID: `integer`
 * sourceID: `integer`
 * *sourceID is foreign key referencing PhoneNumbers*
 * *masterID is foreign key referencing Providers*
 * *(masterID, sourceID) is primary key*

###ProviderPhone
 * masterID: `id`
 * phoneNumber: `string` 
 * *(masterID, phoneNumber) is primary key*
 * *masterID is foreign key referencing CleanProvider*

###SourceData
 * sourceID: `integer`
 * type: `string`
 * name: `string`
 * gender: `string`
 * dateOfBirth: `date`
 * isSoleProprietor: `string`
 * mailingStreet: `string`
 * mailingUnit: `string`
 * mailingCity: `string`
 * mailingRegion: `string`
 * mailingPostCode: `string`
 * mailingCounty: `string`
 * mailingCountry: `string`
 * practiceStreet: `string`
 * practiceUnit: `string`
 * practiceCity: `string`
 * practiceRegion: `string`
 * practicePostCode: `string`
 * practiceCounty: `string`
 * practiceCountry: `string`
 * phone: `string`
 * primarySpecialty: `string`
 * secondarySpecialty: `string`
 * *sourceID is primary key*

###AuditRecords
 * sourceID: `integer`
 * masterID: `integer`
 * explanation: `string`
 * *sourceID is primary key*
 * *sourceID is foreign key referencing SourceData*
 * *masterID is foreign key referencing Providers*

###Additional Constraints
**Providers.type** 
 * Allowed values: "individual" or "organization"

**ProviderSpeciality.type** 
  * Allowed values: "primary" or "secondary"

**CleanProviderSpeciality.type**
 * Allowed values: "primary" or "secondary"

**LocatedAt.type** 
 * Allowed values: "mailing" or "practice"


<a name="lab2-sql"/>
##SQL DDL Commands
[Database Setup SQL](https://drive.google.com/file/d/0B2L79COf84tMUi1JelBBUVh3OVk/view?usp=sharing)

[Database Cleanup SQL](https://drive.google.com/file/d/0B2L79COf84tMTEpHQW9VMzNLbWM/view?usp=sharing)