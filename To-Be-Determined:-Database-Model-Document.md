# Database Model Document #

_To Be Determined:_
Isaac Good, 
Kevin Nelson, 
Binh Robles, 
Brandon Leventhal, 
Ian Kingsbury

## Entity Sets ##

**Source:**
+ID+:number, 
Type:string, 
Name:string, 
Gender:string, 
DateOfBirth:string, 
Is Sole Proprietor:boolean, 
Mailing Street:string, 
Mailing Unit:string, 
Mailing City:string, 
Mailing Region:string, 
Mailing Post Code:string, 
Mailing County:string, 
Mailing Country:string, 
Practice Street:string, 
Practice Unit:string, 
Practice City:string, 
Practice Region:string, 
Practice Post Code:string, 
Practice County:string, 
Practice Country:string, 
Primary Phone:string, 
Primary Specialty:string, 
Secondary Specialty:string

**Individual:**
+Source ID+:number, 
Gender:string, 
Date of Birth:date, 
Is Sole Proprietor:boolean, 
Primary Specialty:string, 
Secondary Specialty:string

**Organization:**
+Source ID+:number, 
Is Sole Proprietor:boolean, 
Primary Specialty:string, 
Secondary Specialty:string

**Location:**
+ID+:number,
Street:string, 
Unit:string, 
City:string, 
Region:string, 
Post Code:string, 
County:string, 
Country:string

**Specialty:**
+Specialty Code+:number, 
Name:string

**Master:**
+MDM ID+:number, 
Type:string, 
Name:string, 
Gender:string, 
Date of Birth:date, 
Is Sole Proprietor:boolean, 
Mailing Address:string, 
Practice Address:string, 
Phone:string, 
Specialty:string

**Name:**
+ID+:number, 
Name:string

**Title:**
+ID+:number, 
Title:string

**Credential:**
+ID+:number, 
Credential:string

**Phone Number:**
+ID+:number
Number:number

**Mastered Record:**
+ID+:number, 
Type:number, 
Prefix:string, 
First:string, 
Middle:string, 
Last:string, 
Suffix:string, 
Credential:string, 
Gender:string, 
Date Of Birth:date, 
Is Sole Proprietor:boolean, 
Primary Phone:string, 
Primary Specialty:string, 
Secondary Specialty:string

**Audit:**
+Audit ID+:number, 
Source ID:number, 
MDM ID:number, 
Justification:string, 
Timestamp:time

## Relationship Sets ##
**Located At (Many Sources-to-Many Locations):**
is Mailing Address:boolean

**Has Name (Many Sources-to-Many Names):**
is First Name:boolean, 
is Middle Name:boolean

**Has Title (Many Sources-to-Many Titles):**
is Prefix:boolean

**Has Credential (Many Sources-to-Many Credentials):**
no clarifying attributes

**Has Number (Many Sources-to-Many Numbers):**
no clarifying attributes

**Matched Rules (Many Sources-to-Many Rules):**
ID:number, 
Result:boolean

**Matched Results (Many Sources-to-Many Sources):**
ID:number,
Total:boolean

**Transformed Into (One-to-One):**
no clarifying attributes

**Matched (Many-to-One):**
no clarifying attributes

**Consolidation (One-to-One):**
no clarifying attributes

## Class Hierarchies ##
Entity sets **Individual** and **Organization** are types of **Provider**.


## Design E-R Diagram ##
---
![TBD Beer. ](http://i.imgur.com/Ogfsjpx.png)