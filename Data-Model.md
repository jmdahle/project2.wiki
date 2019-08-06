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


#### Smothii - in models/Smothii.js
Smothii is the final product offered in the vending machine.  It has the following attributes (database columns):
* id - unique id and primary key
* smothii_name - the name of the smothii
* smothii_description - a description for the smothii
* smothii_creator - the user who added this smothii through 'make your own'
* smothii_image_url - where the client HTML file will find the image (e.g., ```<img src='{{smothii_image_url}}'>```)
* smothii_price - the current price of the smothii
* smothii_available - True/False for whether all of the smothii ingredients are available
* smothii_total_sold - keep track of total sales of the smothii


##### Smothii sequelize model
```javascript
module.exports = function(sequelize, DataTypes) {
    const Smothii = sequelize.define("Smothii", {
        smothii_name: {
            type: DataTypes.STRING,
            allowNull: false
        },
        smothii_description: {
            type: DataTypes.TEXT
        },
        smothii_creator: {
            type: DataTypes.STRING
        },
        smothii_image_url: {
            type: DataTypes.STRING
        },
        smothii_price: {
            type:  DataTypes.DECIMAL (12,2),
            defaultValue: 0
        },
        smothii_available: {
            type: DataTypes.BOOLEAN,
            allowNull: false,
            defaultValue: false
        },
        smothii_total_sold: {
            type: DataTypes.INTEGER,
            defaultValue: 0
        }
    }, {
        timestamps: false
    });

    Smothii.associate  = (models) => {
        Smothii.hasMany(models.Recipe, {
            onDelete: 'cascade'
        });
    }
    return Smothii;
  };
```

#### Ingredient - in models/Ingredient.js
Ingredients are separated from the smothii to permit using a recipe for each smothii.  This complicates the data model significantly but also provides additional opportunities to extend the model.  With ingredients separated:
* Individual ingredients can be inventoried and used for multiple smothii.  
* Two smothii could use an identical combination of ingredients to allow for A/B tests for smothii name or position.  
* Fresh ingredients can be used more easily and spoil less often when usable in multiple recipes.
* Assumes water is the only liquid ingredient and provided at the location in potable form


Ingredients are used by the selection of a smothii to purchase.  Ingredients are replenished through restocking.  Restocking cannot exceed the capacity of the vending machine.  Ingredients have the following attributes (database columns):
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
A recipe defines the Ingredients needed to make an individual smothii.  An individual Recipe will have the following attributes (database columns):
* id - unique id and primary key
* ingredient_id - the id of the individual ingredient
* smothii_id - the id of the individual smothii
* recipe_amount - the quantity of the standard ingredient unit used in this recipe


Note that the combination of ingredient_id and smothii_id should be unique (i.e., an ingredient cannot be used more than once in an individual smothii).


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
        Recipe.belongsTo(models.Smothii, {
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

