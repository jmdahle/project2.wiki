## Data Model


### Overview 
Project smothii envisions a Minimum Viable Product as a smoothie vending machine using our application as the interface to an individual vending machine.  This page discusses the data model for the project.


### Usage
Models can be used to define a template for an individual record from a specific database table.  These models, in turn, can be used by the server to interact with the database (using Sequelize for Node.js) and the client (through server responses to client POST requests - GET, POST, PUT, DELETE).


Sequelize and Express use model information for several purposes:
* to create the database, 
* interact with the database (in SQL through Sequelize)
* deliver data to an "HTML Route" into an HTML template engine (handlebars)
* receive or deliver JSON data through an "API Route" (server side ExpressJS and client side JavaScript).


### Location
Models are defined in the models subdirectory and export an object definition of data in the database.  [See details for file structure](https://github.com/jmdahle/project2/wiki/File-Structure).


### Models
Below are model definitions


#### Smoothie - in models/Smoothie.js
Smoothie is the final product offered in the vending machine.  It has the following attributes (database columns):
* id - unique id and primary key
* smoothie_name - the name of the smoothie
* smoothie_description - a description for the smoothie
* smoothie_image_url - where the client HTML file will find the image (e.g., ```<img src='{{smoothie_image_url}}'>```)
* smoothie_price - the current price of the smoothie


##### Smoothie sequelize model
```javascript
module.exports = function(sequelize, DataTypes) {
    const Smoothie = sequelize.define("Smoothie", {
        smoothie_name: {
            type: DataTypes.STRING,
            allowNull: false
        },
        smoothie_description: {
            type: DataTypes.TEXT
        },
        smoothie_image_url: {
            type: DataTypes.STRING
        },
        smoothie_price: {
            type:  DataTypes.DECIMAL (12,2),
            defaultValue: 0
        }
    }, {
        timestamps: false
    });


    Smoothie.associate  = (models) => {
        Smoothie.hasMany(models.Recipe, {
            onDelete: 'cascade'
        });
    }
    return Smoothie;
  };
```

#### Ingredient - in models/Ingredient.js
Ingredients are separated from the smoothie to permit using a recipe for each smoothie.  This complicates the data model significantly but also provides additional opportunities to extend the model.  With ingredients separated:
* Individual ingredients can be inventoried and used for multiple smoothies.  
* Two smoothies could use an identical combination of ingredients to allow for A/B tests for smoothie name or position.  
* Fresh ingredients can be used more easily and spoil less often when usable in multiple recipes.
* Assumes water is the only liquid ingredient and provided at the location in potable form


Ingredients are used by the selection of a smoothie to purchase.  Ingredients are replenished through restocking.  Restocking cannot exceed the capacity of the vending machine.  Ingredients have the following attributes (database columns):
* id - unique id and primary key
* ingredient_name - the name of the ingredient
* ingredient_unit - base unit to include in recipe (e.g., cup, tbsp, lbs)
* ingredient_capacity - maximum total number of units
* ingredient_restock_amount - number of units in a restock
* ingredient_restock_price - the cost of restock


##### Ingredient sequelize model
```javascript
module.exports = function(sequelize, DataTypes) {
    const Ingredient = sequelize.define("Ingredient", {
        ingredient_name: {
            type: DataTypes.STRING,
            allowNull: false
        },
        ingredient_unit: {
            type: DataTypes.STRING
        },
        ingredient_inventory: {
            type: DataTypes.INTEGER,
            allowNull: false,
            defaultValue: 0
        },
        ingredient_capacity: {
            type: DataTypes.INTEGER
        },
        ingredient_restock_amount: {
            type: DataTypes.INTEGER
        },
        ingredient_restock_price: {
            type: DataTypes.DECIMAL(12,2)
        }
    }, {
        timestamps: false
    });


    Ingredient.associate  = (models) => {
        Ingredient.hasMany(models.Recipe, {
            onDelete: 'cascade'
        });
    }
    return Ingredient;
  };
```


#### Recipe - in models/Recipe.js
A recipe defines the Ingredients needed to make an individual Smoothie.  An individual Recipe will have the following attributes (database columns):
* id - unique id and primary key
* ingredient_id - the id of the individual ingredient
* smoothie_id - the id of the individual smoothie
* recipe_amount - the quantity of the standard ingredient unit used in this recipe


Note that the combination of ingredient_id and smoothie_id should be unique (i.e., an ingredient cannot be used more than once in an individual smoothie).


##### Recipie sequelize model
```javascript
module.exports = function(sequelize, DataTypes) {
    const Recipe = sequelize.define("Recipe", {
        recipe_amount: {
            type: DataTypes.INTEGER
        }
    }, {
        timestamps: false
    });


    Recipe.associate  = (models) => {
        Recipe.belongsTo(models.Smoothie, {
            foreignKey: {
                allowNull: false
            }
        });
        Recipe.belongsTo(models.Ingredient, {
            foreignKey: {
                allowNull: false
            }
        });
    }
    return Recipe;
  };
```

