# Database Model Document #

_To Be Determined:_
Isaac Good, 
Kevin Nelson, 
Binh Robles, 
Brandon Leventhal, 
Ian Kingsbury

## Entity Sets ##

**Sources:**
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

**Providers:**
+Source ID+:number,
Is Sole Proprietor:boolean, 
Primary Specialty:string, 
Secondary Specialty:string

**Individuals:** 
Gender:string, 
Date of Birth:date

**Organizations:**

**Locations:**
+ID+:number,
Street:string, 
Unit:string, 
City:string, 
Region:string, 
Post Code:string, 
Country:string,
County:string

**Names:**
+ID+:number, 
Name:string

**Titles:**
+ID+:number, 
Title:string

**Credentials:**
+ID+:number, 
Credential:string

**Phone Numbers:**
+ID+:number
Number:number

**Rules:**
+ID+:number
Title:string,
Description:string,
PythonRule:string,
Points:number,
Type:string

**Matched Results:**
+LHS+:number
+RHS+:number
Total:number

**Mastered Records:**
+MID+:number, 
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


## Relationship Sets ##
**Located At (Many Providers-to-Many Locations):**
is Mailing Address:boolean

**Has Name (Many Providers-to-Many Names):**
is First Name:boolean, 
is Middle Name:boolean

**Has Title (Many Providers-to-Many Titles):**
is Prefix:boolean

**Has Credential (Many Providers-to-Many Credentials):**
no clarifying attributes

**Has Number (Many Providers-to-Many Numbers):**
no clarifying attributes

**Matched Rules (Many Providers-to-Many Rules):**
no clarifying attributes

**Standardized To (One Source-to-One Provider):**
no clarifying attributes

**Mastered To (Many Providers-to-One MasteredRecord):**
no clarifying attributes

## Class Hierarchies ##
Entity sets **Individuals** and **Organizations** are types of **Providers**.


## Design E-R Diagram ##
---
![TBD Beer. ](http://i.imgur.com/AHnTFTJ.png)