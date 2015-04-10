##The Real Katzenjammers Initial Q&A
1. Who decides survivorship. Is it on us to decide what is considered the “best truth” or do you (the customers) have a particular idea of what source of data is more reliable?  
**Answer:** "That's the question..."  

2. (continuation of question 1) Let’s say there are 3 slightly differently spelled names that we are trying to resolve to 1 name, how do we choose which name is the correct name?  
**Answer:** It’s mostly up to the teams, just explain why certain decisions were made. A good rule of thumb would be if the last name, birthday, first name (like 80% match for the first name).  

3. There are online government databases that allow search functionality on location and specialty. Considering that the data provided to us is real data, would you recommend using information from databases like these to determine survivorship?  
**Answer:** Reference data from other sources is often used by Gaine Solutions in order to find possible duplicates. Teams are allowed to do the same. However, the other data must be included in our own databases and beware that other data many not be clean or even accurate.

4. Are there any good online resources on making MDM engines that Gaine Solutions think might be helpful?  
**Answer:** Not really any good MDM algorithms or code on the internet and Professor Dekhtyar would prefer if all solutions were sole creations of the teams unless it is a utility algorithm. 

5. Is there a specific format that our auditing must take?  
**Answer:** Must be stored in a table so audits can be reviewed using queries.

6. Is this entire clean up process meant to be completely automated? Or can there be manual changes made in case some areas weren’t cleaned up in the automated process?  
**Answer:** It’s not completely automated. Data stewards can be useful. It will be wise to use software to do most of the automation but there will be cases where a human would have to determine what to keep/discard.

7. Does our cleaned-up solution have to be exactly perfect or is there a margin error that is allowed?
Just to be clear, the tools and languages we choose to use in our implementations of each step are completely up to us?  
**Answer:** There is an exact answer key but our outcome doesn’t have to match up exactly. The goal is to be able to justify our final product with audits for each decision. The amount of mistakes are relative to the other teams as well. 

8. Just to be clear, the tools and languages we choose to use in our implementations of each step are completely up to us? For example, if we use scripting langauges for cleansing prior to creation of our load scripts. Or if for whatever reason we decided to use another database for the final master data, would this be allowed?   
**Answer:** The tools and languages used for scripting and cleansing are up to the teams. However, all data will be preferably kept in database management software.

9. What happens when / how often does it occur that an MDM solution actually erroneously de-duplicates tuples that were in fact different?  How can you ensure that this doesn’t happen, without sacrificing the functionality itself?  
**Answer:** 

10. What does the format of the audit log look like?  
**Answer:**

11. Is there any way that an individual can conflict with an organization?  
**Answer:** If there is a record for a person typed as an 'Individual' and a record for the same person typed as an 'Organization' the two records SHOULD NOT be consolidated. 