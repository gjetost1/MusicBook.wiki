![MusicBookratingfix](https://user-images.githubusercontent.com/73906585/119052021-92d4a680-b989-11eb-92fe-e42b29e4f591.png)
add street,lat,lng

### SCHEMA

### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | not null, primary key, auto increment|
| username     | var(40)    |   not null |
| act     | var(40)    |   not null |
| hashedPassword | varbinary   |    not null |
|email | varchar(99) | not null, unique|
| bio    | string(999)    |   not null |
|profileImage| varchar(999)| |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### venues
|column name| data type| constraints|
|-------|-------|------|
| id    | int | not null, primary key, auto increment|
|name| varchar(30)| not null|
|owner_id| int |not null, foreign key|
|venueImg| varChar(999)||
|capacity|int||
| venueType   | var(20)    |   not null |
| pay  | var(20)    |   not null |
| city   | var(50)    |   not null |
| state  | var(20)    |   not null |
|description| text| not null|
|rating| int | not null, foreign key|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* owner_id references `users.id`
* rating references `ratings.id`

### bookings
|column name| data type| constraints|
|-------|-------|------|
| id    | int | not null, primary key, auto increment|
| owner_id| int| not null, foreign key|
| venue_id| int| not null, foreign key|
| confirmedDate | date | not null|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* owner_id references `users.id`
* venue_id references `venues.id`

### ratings
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|user_id| int| not null, foreign key|
|venue_id|int| not null, foreign key|
|review| text||
|rating| int||
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

* user_id references `users.id`
* venue_id references `venues.id`
