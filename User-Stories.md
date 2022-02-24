## Account authorization and registration
* **Register**: As an unregistered/unauthorized user, I want to be able to register.
    * I would like to enter my email, username, password, address, city, state(optionally), country, and zip code to register.
    * I would like to automatically get logged in after registration and be redirected to the splash page.
  * If I enter invalid registration info:
    * I would like the form input fields to have a bottom border of orange color if my input data is not passing some of the validations.
    * I would like the website to inform me of the validations I failed to pass on unsuccessful form submission.

* **Log In**: As a registered/unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
      * I would like to be able to enter my email and password to log in.
      * I would like to be logged in automatically upon successful completion of the login form and be redirected to the splash page.
    * When I enter invalid data on the login form:
      * I would like the form input fields to have a bottom border of orange color if my input data is not passing some of the validations.
      * I would like the website to inform me of the validations I failed to pass on unsuccessful form submission.

* **Log Out**: As a logged-in/authorized user, I want to log out via an easy to find log out button located in the dropdown menu of the navigation bar while on any page of the website.
   * Upon login out, I would like to be able to be redirected to the login page, in order to be able to easily log back in if I need to.
## Users
* **Unauthorized user access**: As an unauthorized user I want to be able to browse the website so I can determine if I am interested in any of the vinyl records advertised. My access without logging in or registering will be limited to READing the data available and adding records to the shopping cart without the ability to advertise a listing, place an order, or navigate to other users' profiles.

* **Authorized user access**: As an authorized user I want to have the same access I had prior to login in, with the added functionality of being able to make a listing for vinyl record/s that I would like to sell, send a purchase order for the item/s in my shopping cart, have access to my profile page, and have access to other users profile pages where I would be able to see all the listings made by that specific user.

## Profile
* **Unauthorized user access**: As an unauthorized user I will not have access to my profile page.

* **Authorized user access**: As an authorized user I want to be able to navigate to my profile page where I can update my user info, including my profile picture.

## Record listings
* **As an unauthorized user**:
   *  I would like to browse(READ) through the listings by clicking on one of the three easy to see calls to action that would take me to the page where I would be able to see all the listings advertised. This allows me to have the ability to decide on a purchase before logging in or registering.
   * I would like to be able to click on the 'View Details', located on the back of the card, that flips when hovered over, and exposes the 'View Details', 'Add to Cart', and the record description. When clicking 'View Details' I would like to be taken to the page showing all the data associated with that listing.
* **As an authorized user**:
   * I would like to be able to browse(READ) through the listings that other users made without seeing my own listings on the same page. 
   * I would like to be able to click on the 'View Details', located on the back of the card, that flips when hovered over, and exposes the 'View Details', 'Add to Cart', and the record description. When clicking 'View Details' I would like to be taken to the page showing all the data associated with that listing.
   * I would like the ability to go to other users profiles, by clicking on their username located in the header of the page I am taken to when viewing details for a specific listing. When on that page I would like to see all the listings that a specific user is selling so I can easily purchase things from my preferred sellers. 
   * I would like to be able to make(CREATE) a listing, via form input, with all the relevant data for the record/s that I would like to advertise to other users.
   * I would like the ability to optionally upload a photo for the listing that I am making by clicking on a button below my form and confirming my input so I can better present my listing to others.
     * I would like the website to inform me of the validations I failed to pass on unsuccessful form submission.
   * I would like to be able to navigate to my profile page via a dropdown menu in the navigation where I would be able to see(READ) the listings that I made.
   * When on the profile page:
     * I would like to be able to DELETE a listing that I made so that I can clear my profile page from soled-out items, or items no longer for sale.
     * I would like to be able to fill out a form and UPDATE a listing that I made so I can change the price or any other relevant data connected to the record/s that I am selling. 
       - I would like the website to inform me of the validations I failed to pass on unsuccessful form submission.
## Orders
* **As an authorized/unauthorized user**:
   * I would like to be able to see the items in my shopping cart so I can see the total cost and make a decision on the purchase.
   * I would like to be able to add the items to my shopping cart by clicking on the 'Add to Cart' button located on the back of the card displaying the info for the listing. The card should flip over showing the said button when hovered over.
      * When clicking on the 'Add to Cart' button I would like to be redirected to my shopping cart so I can easily check out my order.
      * When I click to add the same record to the cart twice I would like to not duplicate that item in my cart so I don't accidentally buy two of the same things.
   * I would like to be able to change the number of instances of the same item in my shopping cart so I can purchase multiple same items.
     * I will not be allowed to place an order for more items than are available.
   * I would like to be able to remove items from my shopping cart and by that have the flexibility to clear my cart without purchase.
   * I would like to be able to set delivery instructions by clicking on the 'Set Delivery Instruction' located under the items in my shopping cart. I would like this to be optional and default to 'Deliver to the front door' if not filed out. 
   * I would like to be prompted to log in if I try to place an order when not logged in/registered.
* **As an authorized user**: 
   * I would like to have the ability to place(CREATE) an order.
   * I would like to be informed if I am trying to place an order for more records than available.
   * If I accidentally, prior to logging in, add a record/s to my shopping cart that I am advertising I would like to be informed of it when trying to send a purchase order, so I don't buy my own records.
     * Upon placing a successful order I would like to be redirected to my profile/order page so I can view(READ) all the others that I have made.
   * When on my profile/order page I would like to be able to cancel(DELETE) the orders that I have made, if they haven't been made more than two days ago.
   * When on my profile/order page I would like to be able to edit(UPDATE) the delivery instructions for the orders that I have made, if they haven't been made more than two days ago.
   * If the order has been made more than two days ago, knowing that the website guarantees a two-day delivery, I would like the expected delivery date to change to 'Delivered', and for the options to cancel or update the order to no longer be available.




