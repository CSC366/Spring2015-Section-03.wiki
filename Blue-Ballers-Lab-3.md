# E-R Model Redesign Document
Google Drive Viewable Link: [E-R Model Redesign](https://drive.google.com/open?id=0B_AOT6kRpGFJZ2w5WS1ObWNFSnM&authuser=0)

# Change Log
1) Addresses
 - Addresses were previously a weak entity set, owned by providers through MailsAt and PracticesAt.
 - We've changed addresses to be its own strong entity set, where an unmastered address can be unique identified by 2 attributes:
   the Type (either Mailing or Practicing), and sourceID (the given source record number)

2) Mastered Addresses
 - Mastered address were also previously a weak entity set. In order to closely match our addresses, it is now a strong entity set by assigning it an AddressID that we will generate. In addition, just for clearness, an MDMID is part of a mastered address which references a mastered provider. Also, mastered address now have an additional attribute: Type to mirror the format of an unmastered address. By including type, the relationship sets MailsAt and ProvidesAt is reduced to Has.

3) Specialty
 - For each source record, it can only have at most 1 primary and 1 secondary specialty, so we corrected our E-R diagram for that as many-to-one. For each mastered provider, it can have many primary and secondary specialties, so the arrows are also corrected to show many-to-many.

# List of Constraints
# Logical Database Design Document
Google Drive Viewable Link: [Logical Database Design Document](https://drive.google.com/open?id=19SplTlrVqrzsrfTWyA9bxlICevU5Pv9nmRi71FpwnTI&authuser=0)
# DDL Commands to Build Tables
# DDL Commands to Delete Tables