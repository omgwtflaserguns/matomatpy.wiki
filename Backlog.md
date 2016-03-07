## Current Backlog

#### All Data in Persistent DB
See [Database Model](DatabaseModel)

#### Role Based Rights 
Rights:
* Buy beverages
* Open Fridge
* Show Statistics
* Deposit Credits on own account
* Deposit Credits on other accounts
* Show order history for own account
* Show order history for other accounts
* Change Password / RFID on own account
* Change Password / RFID on other accounts
* Manage Beverages

Default Roles:
* Guest
  * Buy beverages
* User
  * Buy beverages
  * Show order history for own account
  * Deposit Credits on own account
  * Change Password / RFID on own account
* Admin
  * All 

#### Console Interface
* Maximum of 16 Colors
* Usable in default console size
* ASCII-Logo
* Shown on SSH Connection

#### Login
* RFID
* Username / Password
* Show Menu after Login

#### Menu
* Show Functions the user have rights for

#### Function: Open Fridge
* Open Fridge

#### Function: Buy beverages
* Select beverage 
* subtract price from user account credits
* Open fridge

#### Function: Show Statistics
* Select Chart
  * beverages total per time
  * distribution beverages

#### Function: Manage Beverages
* Create new beverage
* Update / Delete existing beverage

#### Function: Show Order History
* Select Account if user has right for other accounts
* print a scrollable list of transactions

#### Function: Deposit Credits 
* Select Account if user has right for other accounts
* Change Balance

#### Function: Change Password / RFID
* Select Account if user has right for other accounts
* Set new Authentication Method
* Read new Password / RFID
* Logout

## Done

## Ideas



