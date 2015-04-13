## Source Information
1. Will there be a single flat file provided, or will we be given multiple files for the one time data load? If multiple files are provided, will the source file information need to be present in the audit report?

    Single flat file single system. Specialty codes will be another file.

2. Can we assume that the provider specialty codes are valid? And may we cross-reference via [Centers for Medicaid and Medicaid Services](http://www.cms.gov/Medicare/Provider-Enrollment-and-Certification/MedicareProviderSupEnroll/Taxonomy.html) documentation?

    There will be a lookup table provided for the provider specialty codes.  We cannot assume specialties are accurate.

3. How will null fields be shown in the files?

    "Not telling"

4. Is there any way that an individual can conflict with an organization?  
    If there is a record for a person typed as an 'Individual' and a record for the same person typed as an 'Organization' the two records SHOULD NOT be consolidated. 

## Matching
1. Are there domain-specific match rules for medical providers aside from not matching "Individual" and "Organization" to each other?

    no

2. May we use external databases such as the National Plan and Provider Enumeration System (NPPES) or White Pages in addition to the provided files?

    Yes, but you must include the reference data in your entity relationship model. The data must be properly declared and modeled. Free reference data is not the cleanest.  Reference data is not easy.

3. How many close matches on attributes is needed to be considered for consolidation? Which attributes are weighed more (ie. name)?

    "You tell me."  It should be easy to be able to adjust how we are matching things.

4. Who decides survivorship. Is it on us to decide what is considered the “best truth” or do you (the customers) have a particular idea of what source of data is more reliable?

    "That's the question..."

5. (continuation of question 4) Let’s say there are 3 slightly differently spelled names that we are trying to resolve to 1 name, how do we choose which name is the correct name?

    It’s mostly up to the teams, just explain why certain decisions were made. A good rule of thumb would be if the last name, birthday, first name (like 80% match for the first name).   

6. There are online government databases that allow search functionality on location and specialty. Considering that the data provided to us is real data, would you recommend using information from databases like these to determine survivorship?

    Reference data from other sources is often used by Gaine Solutions in order to find possible duplicates. Teams are allowed to do the same. However, the other data must be included in our own databases and beware that other data many not be clean or even accurate.

7. Is this entire consolidation process meant to be completely automated? Or can there be manual changes made in case some areas weren't consolidated in the automated process?  
    It’s not completely automated. Data stewards can be useful. It will be wise to use software to do most of the automation but there will be cases where a human would have to determine what to keep/discard.

8. Are there custom matching rules required? If so, how will we be provided the custom matching rules? Is there a specific way we must implement the custom matching rules?
    
    Yes. Rules will be provided by the client in plain English. You must be able to accommodate changes to the rules. e.g. No match may happen without a match on the last name. 

## Cleansing
1. Is there any indication of time which might signal as a more trustworthy entry?

    It is up to us whether or not to determine if time is valuable (makes more sense or less?) Nothing inherently in time will provide information. (client can)

2. What do we do if there is conflicting information with individual/organization status? Do we trust the given status more? Are there any attributes that we should trust to be more accurate than others?

    No conflicts between individuals and orgs.  We may see sole proprietors, who have a company with the same name.  There can be an individual and orgs with the same name.  Don't merge people and orgs.

3. Is using nine digit postal codes always preferable to five digit? Or is it better for all data to be uniform?

    Clients typically consider more information. Take more over less. Output should be as precise as it can be.

## Auditing

1. Is there a specific format that our auditing must take?  

    Must be stored in a table so audits can be reviewed using queries.

2. Are there design patterns that you can point us toward for strict auditing requirements like the ones in this project?

    There are no specific patterns that you must follow. Feel free to use your creativity.

## Deliverables
1. Does our final solution have to be exactly perfect or is there a margin error that is allowed?
 
    There is an exact answer key but our outcome doesn’t have to match up exactly. The goal is to be able to justify our final product with audits for each decision. The amount of mistakes are relative to the other teams as well. 

## Misc

1. If there is data found in only one record (i.e. not disputed by other records), should it always end up in the master record? What if that record seems otherwise unreliable?

    Sometimes, there's unreliable sources of data.  If you believe the data is wrong, then it doesn't have to be in the master record.  A log of the removed records should be created for the audit trail.

2. Are there any output requirements for naming columns? Any recommendations of schemes you find versatile?

    The format for the output data will be provided along with the data. It will not be too complicated. 


***
### Q&A
* [Blue Ballers](https://github.com/CSC366/Spring2015-Section-03/wiki/The-Rolling-Pebbles)
* [EBDB](https://github.com/CSC366/Spring2015-Section-03/wiki/EBDB)
* [I Double E Eagle](https://github.com/CSC366/Spring2015-Section-03/wiki/I-Double-L-Eagle-Knowledge-Base)
* [Rogaine Solutions](https://github.com/CSC366/Spring2015-Section-03/wiki/Rogaine-Solutions)
* [The Automatons](https://github.com/CSC366/Spring2015-Section-03/wiki/The-Automatons)
* [The Real Katzenjammers](https://github.com/CSC366/Spring2015-Section-03/wiki/The-Real-Katzenjammers-Initial-Q&A)
* [The Rolling Pebbles](https://github.com/CSC366/Spring2015-Section-03/wiki/The-Rolling-Pebbles)
* [To Be Determined](https://github.com/CSC366/Spring2015-Section-03/wiki/To-Be-Determined-Q&A)