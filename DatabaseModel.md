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

~~~ python
{
  "name": str,
  "created": datetime.datetime.now(),
  "price": float
}
~~~

#### User
~~~ python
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

~~~ python
{
  "username": str,
  "beverage": str,
  "price": float,
  "created": datetime.datetime.now(),
}
~~~