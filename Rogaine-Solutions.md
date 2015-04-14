*All your data are massage by us*

## Contents

 * [Team](#team)
 * [Q&A](#qa)
 * [Lab 2 : Database Design](#lab2)
   * [Entity Sets](#lab2-es)
   * [Relationship Sets](#lab2-rs)
   * [Class Hierarchies/Aggregates](#lab2-cha)
   * [ER Diagram](#lab2-erd)

<a name="team"/>
## Team
* Mandy Chan
* Luis Cuellar
* Ryan Huang
* Aaron Koeppel
* Daniel Williams

<a name="qa"/>
## Q&A Session

* Are there any specific technologies that we are required to use?
 - Database?
 - Language?
 - Target platform?

> No, there are no specific technologies that we are required to use, due to the only deliverables being the results of our ETL software. That being said, we should only use third-party libraries for utility purposes and understand explicitly what those libraries are doing. The core functionality and algorithms should be developed solely by our team.

* Will there be a date associated with each file provided? This would allow us to trust more recent data.

> There will be only one file provided (format TBD) so the date would not be useful in determining trustworthiness. Additionally, a more recent dataset is not inherently more trustworthy.

* How much should the client be able to configure the match guidelines? Would this include thresholds for fuzzy string matching, and sets of attributes that must match between multiple records to determine a match?

> The way match guidelines are configurable will be left to the team to decide how to implement. These can include string matching and sets of columns that must match between two records.

* How do we deal with conflicting data? For instance, where an record says that it is an organization but includes a date of birth.

> The organization may use fields for purposes other than the original intent of the database, thus fields like date of birth could have a different meaning. It is up to us to discern the meaning, and supplement our best guesses about this with questions to the client.

* Are there any known inaccuracies in the data provided?

> There are no known inaccuracies in the data. Though, there will certainly be errors introduced into the data (typos, etc.). 

* What level of detail is required to report/audit the consolidations of records that are found to be matching?

> Any time a decision is made regarding consolidation and survivorship of records or attributes, this action must be recorded such that there is no ambiguity regarding why an action was taken. Items needing to be recorded are what data was involved, what business rule(s) applied, etc. This audit data will be stored in the database.

* Will the data be provided in multiple different formats?

> While only one flat file will be provided, there will likely be inconsistencies in the records of the dataset. This could include additional information entered into a field for personal use, or attributes shifted by a number of columns, etc.

<a name="lab2"/>
##Database Design (Lab 2)

###Contents
 * [Entity Sets](#lab2-es)
 * [Relationship Sets](#lab2-rs)
 * [Class Hierarchies/Aggregates](#lab2-cha)
 * [ER Diagram](#lab2-erd)

<a name="lab2-es"/>
###Entity Sets


####Providers

 * Type
 * Name
 * **SourceID**

####Individuals

 * Gender
 * Date of Birth

*Weak Entity: Identified by class hierarchy*

####Organizations

 * Established

*Weak Entity: Identified by class hierarchy*

####Specialties

 * **Name/ID**
 * Description

####Locations

 * **Street**
 * **Unit**
 * **City**
 * **Region**
 * **Postal Code**
 * **County**
 * **Country**

####ContactInfo

 * Phone Number

*Weak Entity: Identified by Call*

####AuditRecords

 * **Provider**
 * Explanation
 * **Master Key**

####Master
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
###Relationship Sets

####LocatedAt

 * **Participating Sets** : Provider, Location
 * **Multiplicity** : Many-to-Many
 * **Attributes** : Type

####Call

 * **Participating Sets** : Provider, ContactInfo
 * **Multiplicity** : One-To-One

####HasSpecialty

 * **Participating Sets** : Provider, Specialty
 * **Multiplicity** : Many-To-Many
 * **Attributes** : Type
 * **Addtional Constraints** : At most one primary speciality per Organization

####Involves

 * **Participating Sets** : AuditRecords, Provider
 * **Multiplicity** : Many-To-One

####MapsTo

 * **Participating Sets** : AuditRecords, Master

<a name="lab2-cha"/>
###Class Hierarchies/Aggregates

 * Provider
   * Individuals
   * Organizations

<a name="lab2-erd"/>
###ER Diagram

![ER Diagram](http://i.imgur.com/9ItcD5U.jpg)