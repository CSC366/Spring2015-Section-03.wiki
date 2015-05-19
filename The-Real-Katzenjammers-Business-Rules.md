Point Based System: Compare phones, names, addresses, gender, and DOB

A name with MD or Dr appended or perpended will be considered the same name as the same name without a title.
Points:  

If two records differ in address only, then they will be considered the same person.
Points:

If two records differ in phone only, then they will be considered the same person.
Points: 

If two records have the same name, and differ in a address and/or other fields, then more checks will need to be run to determine if they are different people.
Points:

If two records match in everything but name, they will be put in a “suspicious” pool to be checked by Gaine employees.
Points:

Names will be compared using Edit distance and Double Metaphone.  A percentage of points will be awarded based on the two strings' match percentage. For example, if a name string has a 70% match to the target string, then it gets 70% of points it would have receive had they had been an exact match.
Points: 

If names are similar but not the same, and all other information indicates a match, we can put the potential match in a “suspicious” pool to be checked by Gaine employees(We can try this one out. If it ends up creating too many records in the pool we can scrap this rule.)
Points:

Records that are near the threshold of being matches, but are not solidly so will be placed in a pool that can be viewed, showing records that did not match and the fields that differed between them. This threshold for similarities should be adjustable by the customer.
Points:

If the difference between two phone numbers is a whole factor of 10 (meaning the difference between two digits in their respective phone numbers is one) then we will consider those the same phone numbers, given sufficient evidence in other regards.
Points:

If the first and or last names of a person are of a sufficient similarity, we can consult a list of name popularities in the US, and if the name is very popular, to reduce the weight of this metric, and if they are highly uncommon, to increase the weight of the metric.  Essentially, if two peoples names are similar and they are very uncommon names, they are likely the same person. 
Points: