![E-R Diagram](http://i.imgur.com/rwTuLD2.jpg?1)

# **Entity Sets**
## Medical Provider 
### Attributes:
* Type - String
* Name - String
* Phone Number - String 
### Individual
### Attributes:
* Date of Birth - DATE
* isSoleProvider - String
* Gender - String
## Organization
### Attribute:
* Established 
Constraints: 
* Type is required (“Individual” or “Organization”)
* Name is required


## Speciality
### Attributes:
* Code - String
* Description - String
## Audit
### Attribute:
* Audit Number - Integer
* Date - DATE
* Comment - String
* CodeLine - Integer
## Address
### Attributes:
* Street - String
* Unit - String
* City - String 
* Region - String
* Post Code - String
* County - String
* Country - String
## Master Providers
### Attributes:
* Type - String
* Name - String
* Phone Number - String
## Master Individual
### Attribute: 
* Date of Birth - DATE
* isSoleProvider - String
* Gender - String
## Master Organization
### Attribute:
* Established 
## Cross-walk 

# Relationship Sets
## Relationship between: 
### Crosswalk
* Master Providers and Source Providers
* No innate attributes
* Many-to-one

### WorksAt
* Source Providers and Address
* No innate attributes
* Many-to-one
### MasteredWorksAt
* Master Providers and Address
* No innate attributes
* Many-to-one
### Mailing
* Source Providers and Address
* No innate attributes
* Many-to-one
### MasteredMailing
* Master Providers and Address
* No innate attributes
* Many-to-one
### Specializes1
* Source Providers and Specialty
* No innate attributes
* Many-to-one
### Specializes2
* Source Providers and Specialty
* No innate attributes
* Many-to-one
### MasteredSpecializes
* Master Providers and Specialty
* No innate attributes
* Many-to-one


# Relationship Set constraints:
Referential integrity for all relationships.

# Class Hierarchies:
Individuals and Organizations are both Medical Providers.

