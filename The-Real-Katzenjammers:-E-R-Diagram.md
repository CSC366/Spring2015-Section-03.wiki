## Entity Sets  
Source  (**Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  
Provider  (**Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  
Individual  (Sex, **Date of Birth**, Sole Proprietor)  
Organization  (**Name**)  
Address  (**Street**, **Unit**, City, Region, **Post Code**, **Country**, County)  
   -> weak  
Specialties  (**Specialty**)  
Phone  (**Number**)  
   -> weak    
Audit  (**Number**, Date, Audit, Line)  
Master  (**Number**, **Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)  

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
