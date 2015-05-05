Lab 3:
* Changed MasteredSpecializes1 to many-to-many.
* Changed MasteredSpecializes2 to many-to-many.
* Changed MasteredWorksAt to many-to-many.
* Changed RecievedMasteredMailAt to many-to-many.
* Moved MasteredProviders’s Phone number to a separate entity Phone Numbers.
* Created a many-to-many relationship (MasteredHasPhone) between MasteredProviders and Phone Numbers.
* Changed Addresses to a weak entity set, set Source providers as owner though Works at & ReceivesMailAt
* Removed Primary Keys of Address  

No Lab 4  

Lab 5: 
* Removed attribute “Phone number” from Source Provider
* Added HasPhone relationship between Source provider and Phone numbers
* Added attributed “type” to Addresses entity.
* Changed WorksAt and ReceivesMailAt to one-to-one relationships
* Deleted ReceivesMailAt and changed WorksAt to HasAddress
* Changed HasAddress to many to one with the constraint on Source Providers

* Fixed E-R Description to match diagram
