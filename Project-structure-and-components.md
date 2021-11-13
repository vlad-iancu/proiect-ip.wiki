data - Database type definitions
repository - data layer interacting with a database
services - classes containing the business logic
controllers - files defining endpoints interacting with the sensors

  controllers
      |
      |
   services 
      |         
      |        
   repository - - - > actual_db
      .
      |
     via
      |
      .
     data

