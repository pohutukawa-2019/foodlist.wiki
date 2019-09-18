## Following routes prefixed with `/api/v1/foods`

### GET `/`
Returns the list of foods for populating the main page, e.g:
```js
[
  {
    "id": 1,
    "name": "Lamb",
    "category_id": 5
  },
  {
    "id": 3,
    "name": "Peanut",
    "category_id": 2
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
  "carbon_output": 403,
  "water_usage": 52
}
```

### PUT `/:id`
Edits a detailed object for the given `id`.  
`req.body` (include `id`, and whatever fields you want to update)
```js
{
  "id": 3,
  "name": "Turkey",
  "category_id": 1,
  "carbon_output": 1000
  "water_usage": 57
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
  "carbon_output": 101,
  "water_usage": 88
}
```

Response:
```js
{ "id": 28 } 
```

## Following routes prefixed with `/api/v1/category`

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

### GET `/:categoryName`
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

## Following routes prefixed with `/api/v1/levels`

### GET `/carbon`
Returns the list of carbon output levels for colouring lists, e.g:
```js
[
  { id: 1, name: 'Low', color: 'green' },
  { id: 2, name: 'Medium', color: 'yellow' },
  { id: 3, name: 'High', color: 'orange' },
  { id: 4, name: 'Extreme', color: 'red' }
]
```

### GET `/water`
Returns the list of water usage levels for colouring lists, e.g:
```js
[
  { id: 1, name: 'Low', color: 'lightblue' },
  { id: 2, name: 'Medium', color: 'blue' },
  { id: 3, name: 'High', color: 'mediumblue' },
  { id: 4, name: 'Extreme', color: 'midnightblue' }
]
```
