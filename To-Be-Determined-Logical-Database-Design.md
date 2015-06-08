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
- _SourceID_ : int (PK)
- _Gender_ : varchar
- _DateOfBirth_ : varchar
- _IS_SOLE_PROPRIETOR_: boolean
- _Primary_Specialty_ : varchar
- _Secondary_Specialty_ : varchar
- _SourceID_ : int (FK -> Sources.ID)

### Organizations
- _SourceID_ : int (PK)
- _IS_SOLE_PROPRIETOR_: boolean
- _Primary_Specialty_ : varchar
- _Secondary_Specialty_ : varchar
- _SourceID_ : int (FK -> Sources.ID)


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
- _SourceID_ : int (PK)
- _Location_ : int
- _isMailing_ : boolean
- _SourceID_ : int (FK -> Sources.ID)
- _Location_ : int (FK -> Locations.ID)

### Names
- _ID_ : int (PK)
- _Name_ : varchar

### hasName
- _SourceID_ : int
- _Name_ : int
- _isFirstName_ : boolean
- _isMiddleName_ : boolean
- _SourceID_ : int (FK -> Sources.ID)
- _Name_ : int (FK -> Names.ID)
- _SourceID, isFirstName, isMiddleName_ : (PK)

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