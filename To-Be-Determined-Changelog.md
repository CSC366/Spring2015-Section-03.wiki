### Design ERD Rev1 -> Rev2
- Added 'matched' relationship between master and specialty/location
- Expanded aggregation to include the providers and master
- Changed relationship between source and provider from many-to-many to one-to-one
- Changed 'specialized in' relationship from provider to specialty from many-to-0..2 to many-to-many

---
### Design ERD Rev2 -> Rev3
- Removed Source Entity from text in Database Model Document.
- Updated E-R Diagram in Database Model Document.
- Made Provider to Location relationship weak