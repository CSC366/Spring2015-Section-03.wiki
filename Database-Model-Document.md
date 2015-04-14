# Database Model Document
To Be Determined

Isaac Good  
Kevin Nelson  
Binh Robles  
Brandon Leventhal  
Ian Kingsbury

### Entity Sets
**Source**  
_Source ID_  
Type  
Name  
Gender  
Date of Birth  
Is Sole Proprietor  
Mailing Address  
Practice Address  
Phone  
Specialty  

**Provider**  
_Source ID_  
Type  
Name  
Is Sole Proprietor  
Phone  

**Individual**  
_Source ID_  
Gender  
Date of Birth  
Organization  
Source ID  

**Location**  
_Street_  
_Unit_  
_City_  
_Region_  
_Post Code_  
_County_  
_Country_  

Specialty
Specialty Code
Name







Master
MDM ID
Type
Name
Gender


Date of Birth
Is Sole Proprietor
Mailing Address
Practice Address


Phone
Specialty

Audit
Audit ID
Source ID
MDM ID
Justification


Timestamp





Relationship Sets

Specializes In (Many-to-Many[0..2])
is Primary

Located At (Many-to-Many)
is Mailing Address





Transformed Into (One-to-One)
no clarifying attributes





Matched (Many-to-One)
no clarifying attributes





Consolidation (One-to-One)
no clarifying attributes






Class Hierarchies
Entity sets Individual and Organization are types of Provider.


Design E-R Diagram


