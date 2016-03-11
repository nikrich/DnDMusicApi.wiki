# Api architecture

In order to consume the API, connect to it using the following GET commands:

```json
api/categories                   - Get all Categories

api/categories/:id               - Get category by id

api/categories/:id/music         - Get all Music for a specific category

api/categories/:id/music/:id     - Get Music by category and music id

