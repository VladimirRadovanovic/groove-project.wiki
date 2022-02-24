API routes that return JSON. Frontend routes will utilize the API routes to access the database from the backend.
They will take requests from the frontend and create, edit, and modify records in the database.

## Users
As a user without an account, I can create my account.
```
  POST: /api/auth/signup
```
As a user with an account, I can log in and log out, update my information, and update my profile picture.
```
  POST: /api/auth/login
  /api/auth/logout
  PUT: /api/users//upload-profile-photo
  PATCH: /api/users//<int:id>/edit
```
## Listings
An unauthorized user can view the listings.
```
  GET: /api/listings/all
```
An authorized user can additionally create, update, delete listings.
```
  PATCH: /api/users/<int:id>/edit
  POST: /api/users/create
  DELETE: /api/users/<int:id>/remove
```

## Orders
An authorized user can create, read, update, and delete orders.
```
  POST: /api/orders/checkout
  GET: /api/orders/all
  DELETE: /api/orders/<int:id>/remove'
  PATCH: /api/orders/<int:id>/edit
```