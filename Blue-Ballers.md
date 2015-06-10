# Final Report
[Final Deliverables](https://github.com/CSC366/Spring2015-Section-03/wiki/Blue-Ballers-Final-Deliverable)

# Design documentation

[Design Document](https://docs.google.com/document/d/1c0X70wzcZlCE8Ybh0Vc2pkDkWXUv8B-Frt9-sfFxZSs/edit?usp=sharing)

[Entity-Relationship Diagram](https://drive.google.com/a/enoteway.com/file/d/0B_AOT6kRpGFJT0oyZExqeFY1Rmc/view?usp=sharing)

# Q/A Session

* How does database modeling relate to Master Data Management? A few input data entries can spin off into separate tables fairly easily: like the list of organizations/individuals and specialties. Are there any other input data attributes that could be placed into a separate table?
 - This is the first time CPE 366 is being molded to do some MDM, so the amount of table modeling won't be as large as it traditionally was, but some modeling is still involved.

* If the Type and the Name are the same, can we assume they are the same?
 - No.

* What form will the data come in? CSV, etc?
 - A single flat file.

* What does client-configurable match guidelines mean? What are some examples of this?
 - You can change the conditions for a match.
 - Example: Maybe Name, DOB and Address is the same, then same person! or...
            Maybe Last Name, 1st Initial, and DOB is the same, then same person.

* What if the last name has two parts? 
 - Students are responsible for deciding how to deal with them. 

* What is the format of the audit report? Do we need to show the original rows that we decided to merge and then an explanation? Matching function?
 - A SQL table. To show proof of audit, they will be doing a "SELECT * From Audit" that shows which source IDs map to the MDM ids

* What are we writing in SQL vs Python? Is there a suggestion to what should be done in which language?
 - In whatever host language we choose. We can split the code however we want between SQL and host language.

* What do you want for the extraction of data into a flat format?
 - Did not ask this question. Extracting data to present is done by an audit, which can be shown through our Audit table

* Is there a pre-defined set of tables that we should be looking at doing? 
 - No. Students need to decide on the tables and their relationship. 

* What happens if a provider has more than two specialties?
 - Students are responsible to store all of their specialties. 