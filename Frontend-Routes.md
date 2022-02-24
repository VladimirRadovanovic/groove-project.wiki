## /
This is where the splash page is displayed. From this page, both authorized and unauthorized users can navigate to the page that displays all the listings available for sale.
```
  GET: /
```
## /login
This page displays a login form. Logged in users will get redirected to '/'.
```
  GET: /login
  POST: /login
```
## /signup
This page displays a signup form. Logged in users will get redirected to '/'.
```
  GET: /signup
  POST: /signup
```
## /records/all
This page will display all the listings for users that are not logged in, for a logged-in user it will display all the listings that the other users made. From this page, users will be able to add items to the cart or navigate to the page showing the details for the specific listing chosen.
```
  GET: /records/all
```
## /users/:userId/records/sell-record
This page will display the create listing form.
```
  GET: /users/:userId/records/sell-record
  POST: /users/:userId/records/sell-record
```
## /records/:recordId/edit-record
This page will display the edit listing form.
```
  GET: /records/:recordId/edit-record
  PATCH: /records/:recordId/edit-record
```
## /cart
This page will display the users shopping cart.
```
  GET: /cart
  POST: /cart
```
## /user/profile
This page will display users profile information together with all the listings created by this user. From this page, user can update their profile information(including the profile picture), remove the listings they made, navigate to the edit listing page, and navigate to the page showing the details for the specific listing.
```
  GET: /user/profile
```
## /records/:recordId/details
This page will display the details for a specific listing. From this page, if the user owns the listing, they will be able to remove it or navigate to the page where they would be able to edit it. If the user doesn't own the listing, they will be able to add it to the cart.
```
  GET: /records/:recordId/details
```
## /user/profile/orders
This page will display users profile information together with all the orders made by this user. From this page, user can update their profile information(including the profile picture), cancel their orders, update the delivery instructions for their orders, and navigate to the page showing the details for the individual item they have ordered.
```
  GET: /user/profile/orders
```
## /users/:userId/profile
This page will show the profile information for other users together with all the listings made by that user. From this page user can view details for a specific listing, or add it to the cart.
```
  GET: /users/:userId/profile
```
