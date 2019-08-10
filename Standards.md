### ingredient-card
```html
<div class='card ingredient-select' style='width: 150px;' data-ingredient-id='${ingredient.id}'>
    <img src='${ingredient.ingredient_image_url}' class='card-img-top inghredient-card-image' alt='${ingredient.ingredient_name}'>
        <div class='card-body'>
        <h5 class='card-title'>${ingredient.ingredient_name}</h5>
        <p class='card-text'>${ingredient.ingredient_description}</p>
        </div>
</div>
````

* the ingredient-card can be easily placed inside of a div called <div class='card deck><div>