# Database Model

#### Interaction
* id
* user -> User
* order -> Order
* description
* timestamp

#### User
* id
* role -> Role
* created -> Interaction
* deleted -> Interaction
* username
* password
* rfid
* balance

#### Role
* id
* name
* rights - []

#### Order
* id
* user -> User
* beverage -> Beverage
* price

#### Beverage
* id
* created -> Interaction
* deleted -> Interaction
* name
* price

