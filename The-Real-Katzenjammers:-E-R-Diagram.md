## Entity Sets  
1. Source  (**Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  
2. Provider  (**Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  
3. Individual  (Sex, **Date of Birth**, Sole Proprietor)  
4. Organization  (**Name**)  
5. Address  (**Street**, **Unit**, City, Region, **Post Code**, **Country**, County)  
     -> weak  
6. Specialties  (**Specialty**)  
7. Phone  (**Number**)  
     -> weak    
8. Audit  (**Number**, Date, Audit, Line)  
9. Master  (**Number**, **Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  

## Relationship Sets

NOTE: relationship is MANY TO MANY unless otherwise specified.

Crosswalk (Source, Master)

   -> Many to one     

Justifies (aggregation of source->master, audit)

   -> one to one  

Practices At (provider, address)

   -> owned by provider  

Mail to (provider, address)

   -> owned by provider

Answers (provider, phone)

   -> Owned by Provider

Mastered S. (Specialties, Master)

Mastered P. (Provider, Master)

Mastered Add. (Address, Master)

Mastered Tel. (Phone, Master)  

Primary (provider, Specialties) 

   -> Many to One

Secondary (provider, Specialties)
