This is a coffee maker that can prepare one coffee at a time

data - Database type definitions
repository - data layer interacting with a database
services - classes containing the business logic
controllers - files defining endpoints interacting with the sensors

  controllers ->  services -> repository - - via data definitions - > actual_db


Entities:
- CoffeeRecipe
- Ingredient (unit, name, available)
- CoffeeDrink
- CoffeeMakerState {...} //memory
- Log (CoffeeMakerState, at: timestamp)
- PeriodicJob

Repositories:
- Ingredient
- Log
- CoffeeRecipe
- CoffeePreparation