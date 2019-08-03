## Visual Components
* Home Page (customer view)
    * Description
    * Link to MENU
* Menu (customer view)
    * Smoothie scroll
        * click on to see details (modal)
        * buy option on details
        * confirm purchase
        * modal - preparing your smoothie
    * Category selector (filter)

* Manager (dashboard)
    * Alert to low or expiring ingredients
    * Restock ingredient
    * Add smoothies (and select ingredients)
    * Category management (add categories, assign categories)
    * Sales by smoothie (future development - by machine)

* New smoothie recipe, edit smoothie recipe, create/modify categories

## Routes
### Menu
* GET / - home page
* GET /menu - menu page
* GET /api/smoothies - returns all smoothies and details
* GET /api/smoothie/:smoothie_id - returns smoothie details
* PUT /api/smoothie/:smoothie_id - purchase smoothie
### Manager
* GET /manager - manager page
* GET /api/ingredients - stock of ingredients
* GET /api/freshness - stock of ingredients by expiration
* GET /api/sales
* PUT /api/restock/:ingredient_id
* PUT /api/recipe/:smoothie_id
* POST /api/recipe

## Models
* Smoothies
* Ingredients
* Recipes (smoothie ingredients)
* Purchases



