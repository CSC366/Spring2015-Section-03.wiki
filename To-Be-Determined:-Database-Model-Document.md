# Database Model Document #

_To Be Determined:_
Isaac Good, 
Kevin Nelson, 
Binh Robles, 
Brandon Leventhal, 
Ian Kingsbury

## Entity Sets ##

**Source:**
+Source ID+:number, 
Type:string, 
Name:string, 
Gender:string, 
Date of Birth:date, 
Is Sole Proprietor:{true, false}, 
Mailing Address:string, 
Practice Address:string, 
Phone:string, 
Specialty:string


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

**Specializes In (Many-to-Many[0..2]):**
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
h1 h2 h3
h1 h2 h3
Entity sets **Individual** and **Organization** are types of **Provider**.


## Design E-R Diagram ##
![](http://i.imgur.com/6Kve6nw.png)

---
![TBD Beer. ](http://i.imgur.com/TYAtRBi.png)