### API Routing
API requests are served on specific endpoints to a client; JSON data will be returned from those endpoints

#### Example API endpoints
##### Get all smothiis
```/api/smothiis/```
Example output:
```
[
{
"id": 1,
"smothii_name": "Simple Smothii",
"smothii_description": "The classic.",
"smothii_creator": "John",
"smothii_image_url": "",
"smothii_price": "0.34",
"smothii_available": true,
"smothii_total_sold": 0
},
{
"id": 2,
"smothii_name": "King Kong Smothii",
"smothii_description": "For banana-lovers.",
"smothii_creator": "Tarzan",
"smothii_image_url": "",
"smothii_price": "0.30",
"smothii_available": true,
"smothii_total_sold": 0
},
{
"id": 3,
"smothii_name": "Protein Shocker",
"smothii_description": "I got yer bacon right here.",
"smothii_creator": "Piggy",
"smothii_image_url": "",
"smothii_price": "1.22",
"smothii_available": true,
"smothii_total_sold": 0
},
{
"id": 4,
"smothii_name": "Appleberry",
"smothii_description": "Apples and mixed berries",
"smothii_creator": "Jane",
"smothii_image_url": "",
"smothii_price": "0.37",
"smothii_available": true,
"smothii_total_sold": 0
},
{
"id": 5,
"smothii_name": "Gucci",
"smothii_description": "Why pay less?",
"smothii_creator": "Solomon",
"smothii_image_url": "",
"smothii_price": "7.09",
"smothii_available": true,
"smothii_total_sold": 0
},
{
"id": 6,
"smothii_name": "Test",
"smothii_description": "test",
"smothii_creator": "test",
"smothii_image_url": "test",
"smothii_price": "6.21",
"smothii_available": true,
"smothii_total_sold": 0
}
]
```

```javascript
// ADD SMOOTHIE
app.post('/api/add/smoothie', (request, response) => {
// SELECT ALL SMOOTHIES
app.get('/api/smoothies', (request, response) => {
// SELECT SMOOTHIE BY ID
app.get('/api/smoothie/:smoothie_id', (request, response) => {
// UPDATE SMOOTHIE BY ID
app.put('/api/update/smoothie', (request, response) => {
// SELECT ALL INGREDIENTS
app.get('/api/ingredients', (request, response) => {
// SELECT INGREDIENT BY ID
app.get('/api/ingredient/:ingredient_id', (request, response) => {
// ADD INGREDIENT
app.post('/api/add/ingredient', (request, response) => {
// UPDATE INGREDIENT BY ID
app.put('/api/update/ingredient', (request, response) => {
// SELECT INGREDIENTS FOR SMOOTHIE BY SMOOTHIE ID
app.get('/api/recipe/:smoothie_id', (request, response) => {
// "PURCHASE" a Smoothie
app.post('/api/purchase/:smoothie_id', (request, response) => {
// "RESTOCK" an Ingredient
app.put('/api/restock/:ingredient_id', (request, response) => {
```