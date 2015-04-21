# Q&A Questions
* When we receive the data, will the Extract and Transformation processes already been done from the ETL (first step)? 
* When the data is transformed during ETL, is it transformed into a data format or a new data model (ie. with schema)?
* How does matching differ from the transform step in ETL?
* Do we need to consider slowly changing data? (ie. Provider changes address)
* How often should we be adding to our audit? Just when making consolidations, or should we include other decisions like why we decided on a rule to use?
* Will the medical providers list come in a single table or multiple tables? 
* What will the gender field be in the case of an organization?
* Can the practice address of an organization be at multiple locations?
* Will some phone numbers include country codes?
* Will some phone numbers leave the area code out, just 7 digits given?

---
Q: When we receive the data, will the Extract and Transformation processes already been done from the ETL (first step)? 

A: It’s been done on the client side, but we have to do our own to get it into our database.

---
Q: When the data is transformed during ETL, is it transformed into a data format or a new data model (ie. with schema)?

A: It will need to be migrated into your source schema.

---
Q: How does matching differ from the transform step in ETL?

A: Transform involves creating the tables and columns that the data will be loaded into. Matching involves consolidating "like" rows in the Master Data into a single record. 

---
Q: Do we need to consider slowly changing data? (ie. Provider changes address)

A: No

---
Q: How often should we be adding to our audit? Just when making consolidations, or should we include other decisions like why we decided on a rule to use?

A: Both. Any time a decision that affects the outcome of the data is made it should be audited.

---
Q: Will the medical providers list come in a single table or multiple tables? 

A: Single table. 

---
Q: What will the gender field be in the case of an organization?

A: Likely left blank, since it is not a guaranteed field. 

---
Q: Can the practice address of an organization be at multiple locations?

A: Yep.

---
Q: Will some phone numbers include country codes?

A: Yes.

---
Q: Will some phone numbers leave the area code out, just 7 digits given?

A: There’s no requirement to restore area codes.

---
Q: What should the audit log consist of?

A: Who/what/when/where/why.

---
![TBD Beer. ](http://i.imgur.com/5PnTREt.png)