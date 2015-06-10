##Team Members##
* Michael Haskell
* Cody Hunt
* Nicole Martin
* Sam Wu

##Table of Contents##
[Deliverables](#deliverables)<br/>
[QA Session](#qa-session)<br/>

##Deliverables ##
##Labs##
[Lab 2](#lab-2)<br/>
[Lab 3](#lab-3)<br/>
[Lab 5](#lab-5)<br/>
[Lab 6](#lab-6)<br/>
[Final Deliverables](#final-deliverables)<br/>

###Lab 2###
[E-R Schema](https://docs.google.com/document/d/1ajHTmN3TMP8QFxj-D3qVeky8_DZZQo8y1aaq-wSMXSo/pub)<br/>
[E-R Diagram](https://drive.google.com/file/d/0B8XLtgZF2_qObVROU3E5dkN5NDQ/view?usp=sharing)<br/>

###Lab 3###
[E-R Schema](https://docs.google.com/document/d/1VPR32oFl7aYygdoxw6bgFAx5KjIlMcBWj3SJQWjnOMg/pub)<br/>
[E-R Diagram](https://drive.google.com/file/d/0B8XLtgZF2_qOeWdmM2hCNlA2VVk/view?usp=sharing)<br/>
[Logical DB Design w/ Constraints](https://docs.google.com/document/d/1P9rsP7VIfNxTEgvFEPIfHpsyjXrk5QcSfCBTSD0yPn4/pub)<br/>
[Create-Tables SQL Script](https://drive.google.com/file/d/0B-zaX1epwpwJWmxYVjZGYlVWWEk/view?usp=sharing)<br/>
[Drop-Tables SQL Script](https://drive.google.com/file/d/0B-zaX1epwpwJeWVqZ3hVUlR5b00/view?usp=sharing)<br/>
Changelog:
* MedicalProviders's Type and Name are no longer discriminating attributes
* Made MasterMedicalProviders have same individual and organization hierarchy as our mapped MedicalProviders
* Secondary specialty is now M to 1 for source data; Primary specialty is now M to M for master data
* Address and Phone relationships with MedicalProviders are now 1 to 1, with MasterMedicalProviders are now M to 1
* Address now has "type" as a discriminating attribute
* Consistent labeling of date of birth
* Add participation constraint on MedicalProviders for its relationship with RawData; also add for MasterMedicalProviders for its relationship with MedicalProviders while removing for MedicalProviders

###Lab 5###
[Document](https://drive.google.com/file/d/0B8XLtgZF2_qOX1ZHRzYwNW81ajg/view?usp=sharing)<br/>
[DB Setup Script](https://drive.google.com/file/d/0B-zaX1epwpwJM2pWay14S2FSLXc/view?usp=sharing)<br/>
Raw data successfully loaded.<br/>

###Lab 6###
[Business Rules](https://drive.google.com/file/d/0B-zaX1epwpwJUV85NVlqaE1JVWs/view?usp=sharing)<br/>

###Final Deliverables###
[Mastered Data](https://drive.google.com/file/d/0B-zaX1epwpwJZjMwMkU3ZWFkcEE/view?usp=sharing)<br/>
[Crosswalk](https://drive.google.com/file/d/0B1IwVHgOM9-eekVMaENvT2Itclk/view?usp=sharing)<br/>
[Addresses](https://drive.google.com/file/d/0B1IwVHgOM9-edEtCY3oyMmd4STA/view?usp=sharing)<br/>
[Audit Readme](https://drive.google.com/file/d/0B1IwVHgOM9-eSlNhbjFZYmItd1E/view?usp=sharing)<br/>
[Audit](https://drive.google.com/file/d/0B1IwVHgOM9-eMUNkMmtIUExPNTQ/view?usp=sharing)<br/>

[Source code](https://github.com/mikehas/MDM) (SQL scripts live under www/scripts directory)<br/>
[Design Document](https://drive.google.com/file/d/0B1IwVHgOM9-eQjJxRmkyX1FiQXc/view?usp=sharing)<br/>

##QA Session##
##Categories##
[Data & Data Loading Questions](#data--data-loading-questions)<br/>
[Cleansing Questions](#cleansing-questions)<br/>
[Matching Questions](#matching-questions)<br/>
[Survivorship Questions](#survivorship-questions)<br/>
[Other](#other)<br/>

###Data & Data Loading Questions###
1. Will there be a single flat file provided, or will we be given multiple files for the one time data load? If multiple files are provided, will the source file information need to be present in the audit report?

    ANSWER: Single flat file, single system. Specialty codes will be another file.

2. Can we assume that the provider specialty codes are valid? And may we cross-reference via [Centers for Medicaid and Medicaid Services](http://www.cms.gov/Medicare/Provider-Enrollment-and-Certification/MedicareProviderSupEnroll/Taxonomy.html) documentation?

    ANSWER: There will be a lookup table provided for the provider specialty codes.  We cannot assume specialties are accurate.

3. How will null fields be shown in the files?

    ANSWER: Not telling.

4. Is there any indication of time which might signal as a more trustworthy entry?

    ANSWER: Up to us whether or not to determine if time is valuable (makes more sense or less?) Nothing inherently in time will provide information. (client can)

###Cleansing Questions###
1. What do we do if there is conflicting information with individual/organization status? Do we trust the given status more? Are there any attributes that we should trust to be more accurate than others?

    ANSWER: No conflicts between individuals and orgs.  We may see sole proprietors, who have a company with the same name.  There can be an individual and orgs with the same name.  Don't merge people and orgs.

2. Is using nine digit postal codes always preferable to five digit? Or is it better for all data to be uniform?

    ANSWER: Clients typically consider more information. Take more over less. Output should be as precise as it can be.

###Matching Questions###
1. Are there domain-specific match rules for medical providers aside from not matching "Individual" and "Organization" to each other?

    ANSWER: no

2. May we use external databases such as the National Plan and Provider Enumeration System (NPPES) or White Pages in addition to the provided files?

    ANSWER: Yes, but you must include the reference data in your entity relationship model. The data must be properly declared and modeled. Free reference data is not the cleanest.  Reference data is not easy.

3. How many close matches on attributes is needed to be considered for consolidation? Which attributes are weighed more (ie. name)?

    ANSWER: "You tell me."  It should be easy to be able to adjust how we are matching things.

###Survivorship Questions###
1. If there is data found in only one record (i.e. not disputed by other records), should it always end up in the master record? What if that record seems otherwise unreliable?

    ANSWER: Sometimes, there's unreliable sources of data.  If you believe the data is wrong, then it doesn't have to be in the master record.  A log of the removed records should be created for the audit trail.

###Other###
A data steward dashboard is extra-credit.  Interactive UI to allow a data steward to make an informed decision about an unknown record. A vs. B? Allow human to select.