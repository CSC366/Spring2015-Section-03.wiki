# 20 Apr 2015
* Merged MPhone and CPhone into Phone entity
* Got rid of primary key attributes on CIndvidual, COrganization, MIndividual, MOrganization
* Changed primary many-to-one relationship between MProviders and Specialties to many-to-many
* Changed MProviders to have many phones instead of one
* One phone can belong to many CProviders
