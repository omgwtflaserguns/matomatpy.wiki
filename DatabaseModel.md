# Database Model

#### Interaction
* user -> User
* order -> Order
* description
* timestamp

#### User
* name
* role -> Role
* created
* deleted
* password
* rfid
* balance

#### Role
* id
* name
* rights - []

#### Order
* user -> User
* beverage -> Beverage
* price

#### Beverage
* created
* deleted
* name
* price

