## Source Information
1. Will there be a single flat file provided, or will we be given multiple files for the one time data load? If multiple files are provided, will the source file information need to be present in the audit report?

    Single flat file single system. Specialty codes will be another file.

2. Can we assume that the provider specialty codes are valid? And may we cross-reference via [Centers for Medicaid and Medicaid Services](http://www.cms.gov/Medicare/Provider-Enrollment-and-Certification/MedicareProviderSupEnroll/Taxonomy.html) documentation?

    There will be a lookup table provided for the provider specialty codes.  We cannot assume specialties are accurate.

3. How will null fields be shown in the files?

"Not telling"

## Matching
1. Are there domain-specific match rules for medical providers aside from not matching "Individual" and "Organization" to each other?

    no

2. May we use external databases such as the National Plan and Provider Enumeration System (NPPES) or White Pages in addition to the provided files?

    Yes, but you must include the reference data in your entity relationship model. The data must be properly declared and modeled. Free reference data is not the cleanest.  Reference data is not easy.

2. How many close matches on attributes is needed to be considered for consolidation? Which attributes are weighed more (ie. name)?

    "You tell me."  It should be easy to be able to adjust how we are matching things.

## Cleansing
1. Is there any indication of time which might signal as a more trustworthy entry?

    It is up to us whether or not to determine if time is valuable (makes more sense or less?) Nothing inherently in time will provide information. (client can)

2. What do we do if there is conflicting information with individual/organization status? Do we trust the given status more? Are there any attributes that we should trust to be more accurate than others?

    No conflicts between individuals and orgs.  We may see sole proprietors, who have a company with the same name.  There can be an individual and orgs with the same name.  Don't merge people and orgs.

3. Is using nine digit postal codes always preferable to five digit? Or is it better for all data to be uniform?

    Clients typically consider more information. Take more over less. Output should be as precise as it can be.

## Auditing
## Deliverables
## Misc

1. If there is data found in only one record (i.e. not disputed by other records), should it always end up in the master record? What if that record seems otherwise unreliable?

    Sometimes, there's unreliable sources of data.  If you believe the data is wrong, then it doesn't have to be in the master record.  A log of the removed records should be created for the audit trail.


***
### Q&A
* [Blue Ballers](https://github.com/CSC366/Spring2015-Section-03/wiki/The-Rolling-Pebbles)
* [EBDB](https://github.com/CSC366/Spring2015-Section-03/wiki/EBDB)
* [I Double E Eagle](https://github.com/CSC366/Spring2015-Section-03/wiki/I-Double-L-Eagle-Q&A)
* [Rogaine Solutions](https://github.com/CSC366/Spring2015-Section-03/wiki/Rogaine-Solutions)
* [The Automatons](https://github.com/CSC366/Spring2015-Section-03/wiki/The-Automatons)
* [The Real Katzenjammers](https://github.com/CSC366/Spring2015-Section-03/wiki/The-Real-Katzenjammers-Initial-Q&A)
* [The Rolling Pebbles](https://github.com/CSC366/Spring2015-Section-03/wiki/The-Rolling-Pebbles)
* [To Be Determined](https://github.com/CSC366/Spring2015-Section-03/wiki/To-Be-Determined-Q&A)