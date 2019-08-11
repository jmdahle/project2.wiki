### API Routing
API requests are served on specific endpoints to a client; JSON data will be returned from those endpoints

#### API endpoints
* ```post '/api/add/smoothie'``` - add a smothii
* ```get '/api/smothiis'``` - return all smothiis
* ```get '/api/smothii/detail/:smothii_id'``` - get the smothii detail for smothii with id = smothii_id
* ```get '/api/smothii/:category'``` - get the smothiis with category = category (user, vege, fruit)
* ```put '/api/update/smothii'``` - update smothii with id = smothii_id
* ```get '/api/ingredients'``` - return all ingredients
* ```get '/api/ingredient/:ingredient_id'``` - return the indgredient with id = ingredient_id
* ```post '/api/add/ingredient'``` - add an ingredient
* ```put '/api/update/ingredient'``` - update an ingredient
* ```post '/api/add/recipe'``` - add a recipe to the database
* ```get '/api/recipe/:smothii_id'``` - view the recipie for a smothii with id = smothii_id
* ```post '/api/purchase/:smothii_id'``` - purchase the smothii with id = smothii_id
* ```put '/api/restock/:ingredient_id'``` - restock the ingredient with id = ingredient_id