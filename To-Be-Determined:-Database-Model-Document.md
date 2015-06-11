# Database Model Document #

_To Be Determined:_
Isaac Good, 
Kevin Nelson, 
Binh Robles, 
Brandon Leventhal, 
Ian Kingsbury

## Entity Sets ##

**Sources**
- +ID+ : number
- Type : string
- Name : string
- Gender : string
- DateOfBirth : string
- Is Sole Proprietor : string
- Mailing Street : string
- Mailing Unit : string
- Mailing City : string
- Mailing Region : string
- Mailing Post Code  : string
- Mailing County : string
- Mailing Country : string
- Practice Street : string
- Practice Unit : string
- Practice City : string
- Practice Region : string
- Practice Post Code  : string
- Practice County : string
- Practice Country : string
- Primary Phone : string
- Primary Specialty : string
- Secondary Specialty  : string

**Provider:**
+Source ID+:number, 
Type:string, 
Name:string, 
Is Sole Proprietor:{true, false}, 
Phone:string

**Individual:**
+Source ID+:number, 
Gender:string, 
Date of Birth:date

**Organization:**
+Source ID+:number

**Location:**
+Source ID+:number,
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

**Audit:**
+Audit ID+:number, 
Source ID:number, 
MDM ID:number, 
Justification:string, 
Timestamp:time

## Relationship Sets ##

**Specializes In (Many-to-Many):**
is Primary

**Located At (Many-to-Many):**
is Mailing Address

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