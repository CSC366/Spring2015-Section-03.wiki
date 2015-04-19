* Changed MasteredSpecializes1 to many-to-many.
* Changed MasteredSpecializes2 to many-to-many.
* Changed MasteredWorksAt to many-to-many.
* Changed RecievedMasteredMailAt to many-to-many.
* Moved MasteredProviders’s Phone number to a separate entity Phone Numbers.
* Created a many-to-many relationship (MasteredHasPhone) between MasteredProviders and Phone Numbers.
* Changed Addresses to a weak entity set, set Source providers as owner though Works at & ReceivesMailAt
* Removed Primary Keys of Address
