# 20 Apr 2015
* Merged MPhone and CPhone into Phone entity
* Got rid of primary key attributes on CIndvidual, COrganization, MIndividual, MOrganization
* Changed primary many-to-one relationship between MProviders and Specialties to many-to-many
* Changed MProviders to have many phones instead of one
* One phone can belong to many CProviders

# 29 Apr 2015
* Changed Address entity to be split up into single attributes instead of one combined attribute. Also made Address a weak entity set and identified it by CProvider and the address type it is referenced by.
* Adding missing attributes to Specialty table
* Added unique constraints to attributes in Phone, Specialty, Audit, and Address
* Added missing primary keys to database model
