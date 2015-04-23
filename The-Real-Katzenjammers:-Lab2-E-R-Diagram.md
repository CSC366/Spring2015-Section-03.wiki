## E-R Diagram
[Diagram](https://drive.google.com/file/d/0B2XNQSEx7-wGNzRVWnEzdV93OUE/view?usp=sharing)

## Entity Sets  
1. Source  (**Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  
2. Provider  (**Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  
3. Individual  (Sex, **Date of Birth**, Sole Proprietor)  
4. Organization  (**Name**)  
5. Address  (**Street**, **Unit**, City, Region, **Post Code**, **Country**, County)  
6. Specialties  (**ID**)  
7. Phone  (**Number**) 
8. Audit  (**Number**, Date, Audit, Line)  
9. Master  (**Number**, **Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  

## Relationship Sets

NOTE: relationship is MANY TO MANY unless otherwise specified.  
1. Crosswalk (**Source**, **Master**)  
-> Many to one     
2. Justifies (aggregation of source->master, **audit**)  
-> one to one  
3. Practices At (**provider**, **address**) 
4. Mail to (**provider**, **address**) 
5. Answers (**provider**, **phone**)  
6. Mastered S. (**Specialties**, **Master**)    
7. Mastered P. (**Provider, Master**)  
8. Mastered Add. (**Address**, **Master**)  
9. Mastered Tel. (**Phone**, **Master**)  
10. Primary (**provider**, **Specialties**)   
     -> Many to One  
11. Secondary (**provider**, **Specialties**)  
12. Equivalence (**provider**,**source**) 