## Shopping Cart
### Use Case diagram
***

### Actors : 
**Customer** : Person purchasing products online. The customer, also known as client, is the person that logs onto the shopping cart online system to purchase products of his/her choice.

**Administrator** : Person responsible for the system

### Use cases :
* Browse catalog
* Manage account
* Place order
* Category management
* Manage catalog
* Content management
* Order management
* Product management

### Flow diagram 

***

A data flow diagram is a graphical view of how data is processed in a system in terms of input and output. The Data flow diagram (DFD) contains symbols for drawing the data flow diagram.

The Admin side DFD describe the functionality of Admin, Admin is a  owner of the website. Admin can first add category of item and then add items by category wise. and admin can manage order and payment detail.

The user is all people who operate or visit our website. User is a customer of a website. User can first select product for buy, user must have to register in our system for purchase any item from our website. after register he can login to site and buy item by making online payment through any bank debit card or credit card.

### Sequence diagram


***
• A model describing how groups of objects collaborate in some behavior over time.

• The diagram captures the behavior of a single use case.

• It shows objects and the messages that are passed between these objects for the particular use case.


A good design can have lots of small methods in different classes. Because it is difficult to figure out the overall behavior of the design we draw a sequence diagram to verify the behavior. 

In order to develop our sequence diagram we will need the use case text and the specification class diagram:

Use Case Text: Buy a Product Online

1. Customer browses through catalog and selects items to buy.
2. Customer goes to checkout.
3. Customer fills out shipping information.
4. System presents full pricing information, including shipping information.
5. Customer fills in credit card information.
6. System authorizes purchase.
7. System confirms sale immediately.
8. System sends confirming email to customer.

Admin will be able to login to their account using their credentials. After Login user can manage all the operations on Shopping, Shopping cart, Delivery, Payment, Product. All the pages such as delivery, payment, product are secure and the user can access these pages after login.

### ER Diagram

***

Elements:

### a) Entity Sets:

a. Website/ Mobile Application

b. Customer

c. Product

d. Admin

e. Shopping cart

f. registration or login


### b) Website/ Mobile Application:

Attributes: Domain Name/ App name


### c) Customer:

Attributes:

a. User name 

b. Password
 
c. Email address 

d. Mobile number
 
e. Country name 

f. District 

g. Address 

h. C_id 


### d) Products:

Attributes:

a. Product id 

b. P_name

c. P_catagory 

d. P_price 

e. P_availibility 


### e) Admin:

Attributes:

a. User name 

b. Password 

c. A_id 

### f) Shopping cart:

Attributes:

a. product id 

b. product name 

c. total price

d. billing products 

### g) Registration/ login

Attributes:

a. user id 

b. user name
 
c. password 

d. forgot password 

e. signup 

When a customer wants to make a lot of shopping online, they will be able to keep a list of what they want to buy in the shopping cart. Customers will be required to log in or register before buying if they want to buy the products after the shopping cart is submitted. In this way, product, customer, shopping cart and login entities are related to each other.

The entity Admin has the power to do everything that can control every entity. Product can be updated, deleted, inserted by this entity admin. This entity helps in maintaining relationships with customers.

