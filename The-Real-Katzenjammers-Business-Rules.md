# General
1. Point Based System: Compare phones, names, addresses, gender, and DOB for a certain threshold and once they are past the threshold then stop comparisons.   

2. The percentage of similarity determined by any field can be weighted to account for the threshold scale.

3. Records that are near the threshold of being matches, but are not solidly so will be placed in a pool that can be viewed, showing records that did not match and the fields that differed between them. This threshold for similarities should be adjustable by the customer. 

# Names
1. A name with prefixes (MD, Dr, RN, Chiropractor, ... etc.) appended or perpended will be considered the same name as the name without a title.

2. If phone, DOB, and gender are sufficiently similar then even two providers with completely different prefixes will be considered the same person.
  
3. If two records match in everything but name, they will be put in a “suspicious” pool to be checked by Gaine employees.

4. Names will be compared using Edit distance and Double Metaphone.  A percentage of points will be awarded based on the two strings' match percentage. For example, if a name string has a 70% match to the target string, then it gets 70% of points it would have receive had they had been an exact match.
 
5. If the first and or last names of a person are of a sufficient similarity, we can consult a list of name popularities in the US, and if the name is very popular, to reduce the weight of this metric, and if they are highly uncommon, to increase the weight of the metric.  Essentially, if two peoples names are similar and they are very uncommon names, they are likely the same person.

# Addresses
1. If two records differ in address only (even if the information is missing), then they will be considered the same person.

2. If two records have the same name, and differ in a address and/or other fields, then more checks will need to be run to determine if they are different people.

3. If two records have sufficiently similar phone numbers and names then only consider the street and zip code of the address for similarity where the extended zip codes are not considered.

4. Do not consider extended zip codes as indicated by a hyphen. 

5. When comparing addresses, similarity can be greatly determined when the information contained in one address is a subset of the information in the second address.

# Phone
1. If two records differ in phone only, then they will be considered the same person. 

2. If the difference between two phone numbers is a whole factor of 10 (meaning the difference between two digits in their respective phone numbers is one) then we will consider those the same phone numbers, given sufficient evidence in other regards.

3. Obviously do not consider dashes, parenthesis, decimals, or spaces when comparing the phone numbers. 