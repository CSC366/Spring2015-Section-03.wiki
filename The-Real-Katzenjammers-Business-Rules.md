A name with MD appended or perpended will be considered the same name as the same name without a title.

If two records differ in address only, then they will be considered the same person.

If two records differ in phone only, then they will be considered the same person.

If two records have the same name, and differ in a address and/or other fields, then more checks will need to be run to determine if they are different people.

If two records match in everything but name, they will be put in a “suspicious” pool to be checked by Gaine employees.

Names will be compared using Edit distance and Double Metaphone. 

If names are similar but not the same, and all other information indicates a match, we can put the potential match in a “suspicious” pool to be checked by Gaine employees(We can try this one out. If it ends up creating too many records in the pool we can scrap this rule.)

Records that are near the threshold of being matches, but are not solidly so will be placed in a pool that can be viewed, showing records that did not match and the fields that differed between them. This threshold for similarities should be adjustable by the customer.