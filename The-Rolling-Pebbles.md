##Team Members##
* Michael Haskell
* Cody Hunt
* Nicole Martin
* Sam Wu

##QA Session##
###Data & Data Loading Questions###
1. Will there be a single flat file provided, or will we be given multiple files for the one time data load? If multiple files are provided, will the source file information need to be present in the audit report?

2. Can we assume that the provider specialty codes are valid? And may we cross-reference via [Centers for Medicaid and Medicaid Services](http://www.cms.gov/Medicare/Provider-Enrollment-and-Certification/MedicareProviderSupEnroll/Taxonomy.html) documentation?

3. How will null fields be shown in the files?

4. Is there any indication of time which might signal as a more trustworthy entry?

###Cleansing Questions###
1. What do we do if there is conflicting information with individual/organization status? Do we trust the given status more? Are there any attributes that we should trust to be more accurate than others?

###Matching Questions###
1. Are there domain-specific match rules for medical providers aside from not matching "Individual" and "Organization" to each other?

2. May we use external databases such as the National Plan and Provider Enumeration System (NPPES) in addition to the provided files?

3. How many close matches on attributes is needed to be considered for consolidation? Which attributes are weighed more (ie. name)?

###Survivorship Questions###
TBD