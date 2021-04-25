![image of schema](https://github.com/JackRadinger/ReLoBNB/blob/main/resources/ReLobnb.png)

## Users
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
firstName | varchar | not null
lastName | varchar | not null
email | varchar | not null, unique
imgUrl | varchar | not null
hashed-password | varchar | not null

* hasMany Reviews
* hasMany Bookings
* hasMany Spots



## Spots
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
title | varchar | not null
cost | numeric | not null
description | text | not null
address | string | not null
city | string | not null
state | string | not null
zip | numeric | not null
country | string | not null
ownerId | int | not null
createdAt | timestamp | not null

* belongsTo Users



## Bookings
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
bookerId | integer | not null
spotId | int | not null
startDate | datetime | not null
endDate | datetime | not null

* belongsTo Users
* hasOne Spots



## Reviews
column name | data type | constraints
-----------|-------------|-----------
id | integer | not null, Primary Key
ownerId | integer | not null
spotId | integer | not null
rating | integer | not null
comment | text | not null

* belongsToMany Users
* belongsToOne Spot

