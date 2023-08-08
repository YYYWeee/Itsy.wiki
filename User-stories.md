## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page(home page):
    * I would like to be able to enter my information on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/` page(home page):
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I want a clearly visible button that I can click after pressing either 'Log In' or 'Sign Up'. This button should allow me to browse the site as a guest without the need to sign up or log in.
  * After I pressed either 'Log In' or 'Sign Up' button:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.




## Shop
- As a logged in user I can create a store at page (`/your/shop`) 
- As a shop owner I can modify store name and description.
- As a shop owner I can remove my store .
- As a user I can see shop detail information at page (`/shop/:shopId`) 

## Product
- As a shop owner I can add items to my shop at (`/your/shop`) ,after click on add button , it pop up a modal
- As a shop owner I can delete items from my shop at (`/your/shop`)
- As a shop owner I can modify item detail
- As a user I can see product detail information at page (`/listings/:productId`) 




## All Products
### Viewing all products
- As a logged in or logged out user, on page (`\listings`) I want to view all the products on the site as I scroll down.


### Viewing a specific product && add to shopping cart
- As a logged in or logged out user, on page (`/listings/:productId`)  I want to view a specific product and its associated info and reviews.
- As a logged in user I can add items to my shopping cart.
- I can modify quantity and remove items from shopping cart.



## Order
- As a logged in user, click on the shopping cart at top-right corner of the page will redirect user to page (`/cart`) 
- As a logged in user, on the page (`/cart`), I can modify the item quantity or remove item.
- As a logged in user, on the page (`/cart`), I can place a order through clicking on (`proceed to checkout`) button.
- After clicking the button, user will be redirected to (`review/shipping`) page to fill in shipping address.
- After clicking the (`Ship here`) button, user will be redirected to (`review/payment`) page  to fill in credit card information.
- After clicking the (`Review Your Order`) button, user will be redirected to (`review/purchase`) page to review the order.
- If everything is right, just click on the (`Place your Order`)
- If user want to modify order detail, click on the (`Modify shipping address & payment information`) will redirect to the (`review/shipping`) page.




