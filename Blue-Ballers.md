# Q/A Session

* How does database modeling relate to Master Data Management? A few input data entries can spin off into separate tables fairly easily: like the list of organizations/individuals and specialties. Are there any other input data attributes that could be placed into a separate table?

* If the Type and the Name are the same, can we assume they are the same?

* What form will the data come in? CSV, etc?

* What does client-configurable match guidelines mean? What are some examples of this?

* What if the last name has two parts? 

* What is the format of the audit report? Do we need to show the original rows that we decided to merge and then an explanation? Matching function?

* What are we writing in SQL vs Python? Is there a suggestion to what should be done in which language?

* What do you want for the extraction of data into a flat format?

* Is there a pre-defined set of tables that we should be looking at doing? 

* What happens if a provider has more than two specialties? 