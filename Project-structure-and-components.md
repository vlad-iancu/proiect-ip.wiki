data - Database type definitions
repository - data layer interacting with a database
services - classes containing the business logic
controllers - files defining endpoints interacting with the sensors

  controllers ->  services -> repository - - via data definitions - > actual_db


Entities:
- CoffeeRecipe
- CoffeeDrink
- CoffeeMakerState {...}
- Log (CoffeeMakerState, at: timestamp)
- PeriodicJob
