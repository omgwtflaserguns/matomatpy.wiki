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

# MongoDB Sketch

#### Beverage

~~~ json
{
  "name": str,
  "created": datetime.datetime.now(),
  "price": float
}
~~~

#### User
~~~ json
{
  "username": str,
  "password": str,
  "roles": list,  # ["adduser", "otherrole"]
  "created": datetime.datetime.now(),
  "active": bool,
  "rfid": str,
  "balance": float,
}
~~~

#### Transaction

~~~ json
{
  "username": str,
  "beverage": str,
  "price": float,
  "created": datetime.datetime.now(),
}
~~~