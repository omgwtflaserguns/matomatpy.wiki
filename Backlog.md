## Current Backlog

#### All Data in Persistent DB
See [Database Model](DatabaseModel)

#### Show Current Time

#### Role Based Rights 
Rights:
* bb - Buy beverages
* of - Open Fridge
* ss - Show Statistics
* dc - Deposit Credits
* sh - Show History
* cp - Change Password / RFID
* ma - Manage Accounts
* mb - Manage Beverages

Default Roles:
* Guest
  * Buy beverages
* User
  * Buy beverages
  * Show History
  * Deposit Credits
  * Change Password / RFID
* Admin
  * All 

#### Language Support
* Language can be set per User
* Possibility to easily add new Languages in the future
 
#### Console Interface
* Maximum of 16 Colors
* Usable in default console size
* ASCII-Logo
* Shown on SSH Connection
* Rendered in fitting size with [pyfiglet](https://github.com/pwaller/pyfiglet)

#### Login
* RFID
* Username / Password
* Show Menu after Login

#### Menu
* Show Functions the user has rights for

#### Function: Open Fridge
* Open Fridge
* Write Interaction

#### Function: Buy beverages
* Select beverage 
* subtract price from user account credits
* Open fridge
* Write Interaction

#### Function: Show Statistics
* Select Chart
  * beverages total per time
  * distribution beverages
* Show Chart

#### Function: Manage Beverages
* Create new beverage
* Update / Delete existing beverage
* Write Interaction

#### Function: Show History
* Show All or Select Account if user has right to manage Accounts
* print a scrollable list of Interactions

#### Function: Deposit Credits 
* Select Account if user has right to manage Accounts
* Change Balance
* Write Interaction

#### Function: Change Password / RFID
* Select Account if user has right to manage Accounts
* Set new Authentication Method
* Read new Password / RFID
* Logout
* Write Interaction

## Done

## Ideas



