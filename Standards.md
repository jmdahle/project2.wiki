### ingredient-card
```html
<div class='card ingredient-select ingredient-card' style='width: 150px;' data-ingredient-id='${ingredient.id}'>
    <img src='${ingredient.ingredient_image_url}' class='card-img-top ingredient-card-image' alt='${ingredient.ingredient_name}'>
        <div class='card-body'>
        <h5 class='card-title'>${ingredient.ingredient_name}</h5>
        <p class='card-text'>${ingredient.ingredient_description}</p>
        </div>
</div>
````

* the ingredient-card can be easily placed inside of a div called <div class='card deck><div>

### smothii-small
```html
<div class='card smothii-small' data-smothii-id='${smothii.id}>
    <img src='${smothii.smothii_image_url}' class='card-img-top smoothie-small-image' alt='$smothii.smothii_name}'>
    <div class='card-body'>
    <h5 class='card title'>${smothii.smothii_name}</h5>
    </div>
</div>
```
'
### smothii-small-ingredientlist
This is a "button" with a "tooltip" attached.  The button push to hide or show the tooltip (e.g., for a button named 'fun-button' use ```$('#fun-button').tooltip('show')```

```html
<button type="button" class="btn btn-secondary" data-toggle="tooltip" data-placement="top" title="Tooltip on top">
  Tooltip on top
</button>
```
