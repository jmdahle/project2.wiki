### API Routing
API requests are served on specific endpoints to a client; JSON data will be returned from those endpoints

#### Example API endpoints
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