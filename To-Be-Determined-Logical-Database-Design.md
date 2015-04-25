# Database Description
## Tables
### Provider
- _SourceID_ : int (PK)
- _Type_ : varchar
- _Name_ : varchar
- _Gender_ : varchar
- _DateOfBirth_ : date
- _IsSoleProprietor_ : boolean
- _MailingAddressID_ : int (FK -> Location.SourceID)
- _PracticeAddressID_ : int (FK -> Location.SourceID)
- _Phone_ : varchar

### Location
- _SourceID_ : int (PK)
- _Street_ : varchar
- _Unit_ : varchar
- _City_ : varchar
- _Region_ : varchar
- _PostCode_ : varchar
- _County_ : varchar
- _Country_ : varchar

### Specialty
- _SpecialtyCode_ : int (PK)
- _Name_ : varchar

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

### LocatedAt
- _ProviderID_ : int (FK -> Provider.SourceID)
- _LocationID_ : int (FK -> Location.SourceID)
- _IsMailingAddress_ : boolean
- _MDMID_ : int (FK -> Master.MDMID)
[PK (_ProviderId_, _LocationID_, _IsMailingAddress_)]

---
# Database SQL DDL
[DB-setup.sql](https://drive.google.com/file/d/0B8CnSyKehbWGVGZCenhrSDVDNlk/view?usp=sharing)

[DB-cleanup.sql](https://drive.google.com/file/d/0B8CnSyKehbWGS2Z2TzBOOG9WdzA/view?usp=sharing)

---
![TBD Beer. ](http://i.imgur.com/5PnTREt.png)