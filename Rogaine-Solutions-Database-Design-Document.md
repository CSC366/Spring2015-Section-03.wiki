This is [Rogaine Solutions](https://github.com/CSC366/Spring2015-Section-03/wiki/Rogaine-Solutions)'s document for Lab 2 : Database requirements and design

**Team Members**
 * Mandy Chan
 * Luis Cuellar
 * Ryan Huang
 * Aaron Koeppel
 * Daniel Williams
 
##Contents
 * [Entity Sets](#lab2-es)
 * [Relationship Sets](#lab2-rs)
 * [Class Hierarchies/Aggregates](#lab2-cha)
 * [ER Diagram](#lab2-erd)

<a name="lab2-es"/>
##Entity Sets


###Providers

 * Type `String`
 * Name `String`
 * **SourceID** `int`?

###Individuals

 * Gender `char(1)`
 * Date of Birth `DateTime`

*Weak Entity: Identified by class hierarchy*

###Organizations

 * Established `DateTime`

*Weak Entity: Identified by class hierarchy*

###Specialties

 * **Name/ID** `String`
 * Description `text`

###Locations

 * **Street** `String`
 * **Unit** `String`
 * **City** `String`
 * **Region** `String`
 * **Postal Code** `String`
 * **County** `String`
 * **Country** `String`

###ContactInfo

 * Phone Number `String`

*Weak Entity: Identified by Call*

###AuditRecords

 * Explanation

###Master
 * **MasterKey** `int`
 * Type `String`
 * Name `String`
 * Gender `char(1)`
 * DOB `DateTime`
 * Is Sole Proprietor `boolean`
 * Mailing Address `String`
 * Practice Address `String`
 * Phone `String`
 * Specialty `String`

<a name="lab2-rs"/>
##Relationship Sets

###LocatedAt

 * **Participating Sets** : Provider, Location
 * **Multiplicity** : Many-to-Many
 * **Attributes** : Type

###Call

 * **Participating Sets** : Provider, ContactInfo
 * **Multiplicity** : One-To-One

###HasSpecialty

 * **Participating Sets** : Provider, Specialty
 * **Multiplicity** : Many-To-Many
 * **Attributes** : Type
 * **Addtional Constraints** : At most one primary speciality per Organization

###Involves

 * **Participating Sets** : AuditRecords, Provider
 * **Multiplicity** : Many-To-One

###MapsTo

 * **Participating Sets** : AuditRecords, Master

<a name="lab2-cha"/>
##Class Hierarchies/Aggregates

 * Provider
   * Individuals *is a provider*
   * Organizations *is a provider*

<a name="lab2-erd"/>
##ER Diagram

![ER Diagram](http://i.imgur.com/Oj1rouP.png)