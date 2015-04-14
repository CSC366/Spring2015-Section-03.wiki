## Entity Sets  
Source  (**Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)

Provider  (**Type**, **Name**, Mailing Address, Practice Address, Phone, Specialty)

Person  (Gender, **Date of Birth**, Sole Proprietor)

Organization  ()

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

Reaches At (provider, phone)

   -> Owned by Provider

Mastered Spec (Specialties, Master)

Mastered Provider (Provider, Master)

Mastered Address (Address, Master)

Mastered Phone (Phone, Master)  

Primary (provider, Specialties) 

   -> Many to One

Secondary (provider, Specialties)
