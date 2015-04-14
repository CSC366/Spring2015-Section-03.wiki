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

 * Type
 * Name
 * **SourceID**

###Individuals

 * Gender
 * Date of Birth

*Weak Entity: Identified by class hierarchy*

###Organizations

 * Established

*Weak Entity: Identified by class hierarchy*

###Specialties

 * **Name/ID**
 * Description

###Locations

 * **Street**
 * **Unit**
 * **City**
 * **Region**
 * **Postal Code**
 * **County**
 * **Country**

###ContactInfo

 * Phone Number

*Weak Entity: Identified by Call*

###AuditRecords

 * **Provider**
 * Explanation
 * **Master Key**

###Master
 * **MasterKey**
 * Type
 * Name
 * Gender
 * DOB
 * Is Sole Proprietor
 * Mailing Address
 * Practice Address
 * Phone
 * Specialty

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

![ER Diagram](http://i.imgur.com/9ItcD5U.jpg)