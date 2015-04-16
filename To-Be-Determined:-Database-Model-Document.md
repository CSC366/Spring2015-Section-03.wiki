# Database Model Document #

_To Be Determined:_
Isaac Good, 
Kevin Nelson, 
Binh Robles, 
Brandon Leventhal, 
Ian Kingsbury

## Entity Sets ##

**Source:**
+Source ID+, 
Type, 
Name, 
Gender, 
Date of Birth, 
Is Sole Proprietor, 
Mailing Address, 
Practice Address, 
Phone, 
Specialty


**Provider:**
+Source ID+, 
Type, 
Name, 
Is Sole Proprietor, 
Phone

**Individual:**
+Source ID+, 
Gender, 
Date of Birth

**Organization:**
+Source ID+

**Location:**
+Street+, 
+Unit+, 
+City+, 
+Region+, 
+Post Code+, 
+County+, 
+Country+

**Specialty:**
+Specialty Code+:number, 
Name:string

**Master:**
+MDM ID+:number, 
Type:string, 
Name:string, 
Gender:string, 
Date of Birth:timestamp, 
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
Entity sets **Individual** and **Organization** are types of **Provider**.


## Design E-R Diagram ##
!http://i.imgur.com/hCuF1Zn.png!
