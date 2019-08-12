## Overview
The smothii database has five tables:
* Smothiis - for storing basic smothii information (name, creator, etc)
* Ingredients - for storing basic ingredient information (name, inventory, etc.)
* Recipes - tie ingredients to smothiis
* Purchases - individual smothii purchases
* Restocks - individual ingredient restocking

## Initial State
The initial state of the database should have "seeds" for basic smothiis, all ingredients, and recipes for the basic smothiis.  This also helps with testing, of course!

## How to Seed the DB from scratch
Since the models in our project and use of Sequelize will populate an empty database, we create the initial state by adding the seeds to an empty database.  To get to that state, follow there instructions:
1. In SQL workbench, drop and create the database. In our current testing environment, this is exampledb;  we will probably change it later
    1. ```DROP DATABASE exampledb```
    1. ```CREATE DATABASE exampledb```
1. Now start the server to create the tables in our empty database.  From a terminal at the root working directory for the project, ```node server.js```
1. Navigate in a browser to ```/test/seed``` and click the buttons (in this order!!) to create the seeds.
   1. Ingredients
   1. Smothiis
   1. Recipes
Results are shown in the console.
If you want to pull data to see, you can use the api get routes.  Easiest way to access a list of them is to navigate to ```/test/admin```.

2. in SQL workbench ```CREATE DATA