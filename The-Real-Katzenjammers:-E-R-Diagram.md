## Entity Sets  
Source  
Person  
Organization  
Address  
Specialties  
Phone  
Audit  
Master  

## Relationship Sets
Crosswalk (Connects source and master)     
Justifies (aggregation of source->master and audit: one to one)  
Connects  
Practices At (connects person and address)  
Mail to (connects person and address)
Practices At (connects organization and address)  
Mail to (connects organization and address)  
Has (connects person to specialties)
Has (connects organization to specialties)  
