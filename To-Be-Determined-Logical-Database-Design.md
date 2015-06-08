# Database Description
## Tables
### Sources
- _ID_ : int (PK)
- _Type_ : varchar
- _Name_ : varchar
- _Gender_ : varchar
- _DateOfBirth_ : varchar
- _IS_SOLE_PROPRIETOR_ : bool
- _Mailing_Street_ : varchar
- _Mailing_Unit_ : varchar
- _Mailing_City_ : varchar
- _Mailing_Region_ : varchar
- _Mailing_PostCode_ : varchar
- _Mailing_County_ : varchar
- _Mailing_Country_ : varchar
- _Practice_Street_ : varchar
- _Practice_Unit_ : varchar
- _Practice_City_ : varchar
- _Practice_Region_ : varchar
- _Practice_PostCode_ : varchar
- _Practice_County_ : varchar
- _Practice_Country_ : varchar
- _Primary_Phone_ : varchar
- _Primary_Specialty_ : varchar
- _Secondary_Specialty_ : varchar

### Individuals
- _SourceID_ : int (PK) (FK -> Sources.ID)
- _Gender_ : varchar
- _DateOfBirth_ : varchar
- _IS_SOLE_PROPRIETOR_: boolean
- _Primary_Specialty_ : varchar
- _Secondary_Specialty_ : varchar

### Organizations
- _SourceID_ : int (PK) (FK -> Sources.ID)
- _IS_SOLE_PROPRIETOR_: boolean
- _Primary_Specialty_ : varchar
- _Secondary_Specialty_ : varchar


### Specialties
- _Parent_Id_ : int
- _ID_ : int (PK)
- _Title_ : varchar
- _Code_ : varchar
- _Definition_ : varchar

### Locations
- _ID_ : int (PK)
- _Street_ : varchar
- _Unit_ : varchar
- _City_ : varchar
- _Region_ : varchar
- _PostCode_ : varchar
- _County_ : varchar
- _Country_ : varchar

### LocatedAt
- _SourceID_ : int (PK) (FK -> Sources.ID)
- _Location_ : int (FK -> Locations.ID)
- _isMailing_ : boolean

### Names
- _ID_ : int (PK)
- _Name_ : varchar

### hasName
- _SourceID_ : int (FK -> Sources.ID)
- _Name_ : int (FK -> Names.ID)
- _isFirstName_ : boolean
- _isMiddleName_ : boolean
- _(SourceID, isFirstName, isMiddleName)_ : (PK)

### Titles
- _ID_ : int (PK)
- _Title_ : varchar

### hasTitle
- _SourceID_ : int (FK -> Sources.ID)
- _Title_ : int (FK -> Titles.ID)
- _isPrefix_ : boolean
- _(SourceID, isPrefix)_ : (PK)

### Credentials
- _ID_ : int (PK)
- _Credential_ : varchar

### hasCredential
- _SourceID_ : int (FK -> Sources.ID)
- _Credential_ : int (FK -> Credentials.ID)
- _(SourceID, Credential)_ : (PK)

### PhoneNumbers
- _ID_ : int (PK)
- _Number_ : int

### hasNumber
- _SourceID_ : int (PK) (FK -> Sources.ID)
- _PhoneNumber_ : int (FK -> PhoneNumbers.ID)

### Rules
- _ID_ : int (PK)
- _Title_ : varchar
- _Description_ : varchar
- _PythonRule_ : varchar
- _Points_ : int
- _Type_ : varchar

### MatchedRules
- _ID_ : int (PK)
- _LHS_ : int (FK -> Sources.ID)
- _RHS_ : int (FK -> Sources.ID)
- _Rule_ : int (FK -> Rules.ID)
- _Result_ : boolean

### Master
- _MDMID_ : int (PK)
- _TypeSourceID_ : int (FK -> Provider.SourceID)
- _NameSourceID_ : int (FK -> Provider.SourceID)
- _GenderSourceID_ : int (FK -> Provider.SourceID)
- _PhoneSourceID_ : int (FK -> Provider.SourceID)
- _DateOfBirthSourceID_ : int (FK -> Provider.SourceID)
- _IsSoleProprietorSourceID_ : int (FK -> Provider.SourceID)

### Audit
- _AuditID_ : int (PK)
- _SourceID_ : int (FK -> Provider.SourceID)
- _MDMID_ : int (FK -> Master.MDMID)
- _Justification_ : varchar
- _Timestamp_ : datetime

### SpecializesIn
- _SpecialtyCode_ : int (FK -> Specialty.SpecialtyCode)
- _SourceID_ : int (FK -> Provider.SourceID)
- _IsPrimary_ : boolean
- _MDMID_ : int (FK -> Master.MDMID)
[PK (_SpecialtyCode_, _SourceID_, _IsPrimary_)]


---
# Database SQL DDL
[DB-setup.sql](https://drive.google.com/file/d/0B-QMIqJRFLLaSnYySHd5Sm14emc/view?usp=sharing)

[DB-cleanup.sql](https://drive.google.com/file/d/0B8CnSyKehbWGS2Z2TzBOOG9WdzA/view?usp=sharing)

---
![TBD Beer. ](http://i.imgur.com/5PnTREt.png)