### Database Constraints

* Each Provider Must have a name and type.
* Gender is Male, Female, or Null.
* Type is Individual or Organization.
* Sole Proprietor is Yes, No, X or Null.
* Country name is a full name, not an ISO code.
* Post Code must have five or nine digits.
* Address Type must either be W or M (WorksAt or Mailing).

### Relationship Constraints
* All relationships must have referential integrity. 
* Participation constraint between master providers and source providers.