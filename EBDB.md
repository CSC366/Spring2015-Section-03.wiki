### Members
* Christian Perry
* Alec Cheung
* Pate Cobb 
* Kevin Tom
* Joey Wilson

###Final Deliverable
Setup / Deletion
* [Script To Load Source Providers](https://drive.google.com/file/d/0B-y8GlW3hJO4WVhVWlk2UUhHNkU/view?usp=sharing)
* [Create Table Statements](https://drive.google.com/file/d/0B-y8GlW3hJO4bUJGUHZIQ1RIUnM/view?usp=sharing)
* [Delete Table Statements](https://drive.google.com/file/d/0B-y8GlW3hJO4QWdvdEJwMXNEcUE/view?usp=sharing)

Audit Info
* [Audit File Format](https://drive.google.com/file/d/0B-y8GlW3hJO4LVQ2eGlxMlV4YW8/view?usp=sharing)

Organizations
* [Organizations Config File](https://drive.google.com/file/d/0B-y8GlW3hJO4OFF2RzVsSE4tbWc/view?usp=sharing)
* [Mastering Organizations Script](https://drive.google.com/file/d/0B-y8GlW3hJO4Wk5Ya2VOU24zWWM/view?usp=sharing)
* [Organizations Audit](https://drive.google.com/file/d/0B-y8GlW3hJO4TmlmNVh3RFlOQlE/view?usp=sharing)
* [Organizations Crosswalk](https://drive.google.com/file/d/0B-y8GlW3hJO4U0ZvNTVIb0xvcXM/view?usp=sharing)
* [Organizations Mastered Flat File](https://drive.google.com/file/d/0B-y8GlW3hJO4VlREMFdjcXhSa1E/view?usp=sharing)

Individuals
* [Individuals Config File](https://drive.google.com/file/d/0B-y8GlW3hJO4NUE4MDBySXlBb1E/view?usp=sharing)
* [Mastering Individuals Script](https://drive.google.com/file/d/0B-y8GlW3hJO4eFg5djBMSDN5OXc/view?usp=sharing)
* [Individuals Audit](https://drive.google.com/file/d/0B-y8GlW3hJO4d1VkTE5mWGY4ckU/view?usp=sharing)
* [Individuals Crosswalk](https://drive.google.com/file/d/0B-y8GlW3hJO4Rkc1NGhfem1tMEE/view?usp=sharing)
* [Individuals Mastered Flat File](https://drive.google.com/file/d/0B-y8GlW3hJO4bEZLRjJyQXdMQkk/view?usp=sharing)



###Lab 6
[Business rules] (https://docs.google.com/document/d/1ePMB4GpIjIBsVDHL6NW96cTU_fj0D-Fl1V89OaaRQLI/edit?usp=sharing)
###Lab 5 Deliverables
* [lab5-EBDB pdf](https://drive.google.com/file/d/0BxSsXWxuN0UkcFNjbXM5RlBmNjA/view?usp=sharing)
* [DB-setup] (https://drive.google.com/file/d/0BxSsXWxuN0UkbENWby14ZmVwcWs/view?usp=sharing)
* [DB-cleanup] (https://drive.google.com/file/d/0BxSsXWxuN0UkNnlYVE9zN1dJaGc/view?usp=sharing)

### Final Database Design
[Final Design](https://docs.google.com/document/d/1zFV564ytwhMBDPVFKAjvedzGtY6xqyk21sUOqqKQZ7Q/edit?usp=sharing)

### E-R Diagram
[Diagram and Info](https://github.com/CSC366/Spring2015-Section-03/wiki/EBDB-Entity-Relation-Diagram)

### Database Redesign
[Redesign Document](https://docs.google.com/document/d/1kOG18O4JNYXimcCW1zR1lYyzoZ4oyAXS-nktLj4L2L4/edit?usp=sharing)

### Change Log
[Change Log] (https://github.com/CSC366/Spring2015-Section-03/wiki/EBDB-Change-Log)

### Database Constraints
[Database Constraints] (https://github.com/CSC366/Spring2015-Section-03/wiki/EBDB-Database-Constraints)

### Logical Database Design
[Logical Database Design] (https://github.com/CSC366/Spring2015-Section-03/wiki/EBDB-Logical-Database-Design)

### Q/A Session

1. Since the judgements on what make up the "best" data are left to our discretion, do we just arbitrarily choose the best data? (Ex. Dr. Ozwald is the "best" version between Oz, Ozzy, and Ozwald).          
**Answer:** Its up to our discretion, but give a description of how we came to our decisions.

2. What are client-configurable guidelines? Can we have a concrete example?       
**Answer:** Ex. Two people are the same if everything about them is the same. Basically, our program should be configurable to whatever matching guidelines the client might come up with. We shouldn't have to rewrite our entire project if the client changes a decision 6 months down the line.

3. Are we allowed to use external libraries/other code?       
**Answer:** Yes as long as we can tell what it is doing and give guarantees. Utility code YES. Decision making code NO.

4. Where and how did you get the data?           
**Answer:** From a list of national providers and then we mucked up the data.  

5. Do we have to cleanse the addresses?      
**Answer:** Cleaning up addresses can help but they don't have to be mailing addresses.

6. Do we hard-code formats for phone numbers, etc or should that be configurable?      
**Answer:** [X-][(XXX) ]XXX-XXXX[xXXX]

7. How are the results scored?       
**Answer:** To be determined.

8. Will empty fields be denominated as Null in the data release?       
**Answer:** We will find out when we get the data. 

9. What deliverable's will we need to submit?         
**Answer:** A flat file with our master data, a crosswalk file, and address file, and the audit report.

10. What is in the audit report?      
**Answer:** Audit report is a table listing the who, what, where, and why of the decision making process. The actual format will be determined on a team-to-team basis.

11. We need auditing on consolidations, do we need to audit cleansing as well?      
**Answer:** Waiting for response.