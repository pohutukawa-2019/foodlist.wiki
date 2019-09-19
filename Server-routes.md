## Following routes prefixed with `/api/v1/foods`

### GET `/`
Returns the list of foods for populating the main page, e.g:
```js
[
  {
    "id": 1,
    "name": "Lamb",
    "categoryId": 5
  },
  {
    "id": 3,
    "name": "Peanut",
    "categoryId": 2
  },
  ...
]
```

### GET `/:id`
Returns a detailed object for the given `id`, e.g:
```js
{
  "id": 3,
  "name": "Turkey",
  "category": "Meat",
  "carbonOutput": 403,
  "waterUsage": 52
}
```

### PUT `/:id`
Edits a detailed object for the given `id`.  
`req.body` (include `id`, and whatever fields you want to update)
```js
{
  "id": 3,
  "name": "Turkey",
  "categoryId": 1,
  "carbonOutput": 1000
  "waterUsage": 57
}
```

Response:
```js
// TODO
```

### DEL `/:id`
Deletes a food.  
Response:
```js
// TODO
```

### POST `/`
Creates a new food.  
`req.body`:
```js
{
  "name": "Dragonfruit",
  "category_id": 1,
  "carbonOutput": 101,
  "waterUsage": 88
}
```

Response:
```js
{ "id": 28 } 
```

### GET `/category/:categoryName`
Returns all the foods from a particular category, e.g:
```js
[
  {
    "id": 1,
    "name": "Lamb",
  },
  {
    "id": 2,
    "name": "Beef",
  },
  ...
]
```

## Following routes prefixed with `/api/v1/categories`

### GET `/`
Returns the list of foods groups, e.g:
```js
[
  { id: 1, name: 'Fruits' },
  { id: 2, name: 'Vegetables' },
  { id: 3, name: 'Grains, beans, and legumes' },
  { id: 4, name: 'Fish' },
  { id: 5, name: 'Meat' },
  { id: 6, name: 'Animal byproducts' }
]
```