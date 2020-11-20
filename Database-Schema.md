## Users
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`firstName`|string(50)|not null|
|`lastName`|string(50)|not null|
|`username`|string(50)|not null, unique, indexed|
|`hashedPassword`|string.binary|not null|
|`email`|string(100)|not null, unique, indexed|
|`phoneNumber`|string(12)|not null, unique, indexed|
|`cardId`|integer|not null, fkey, indexed|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

- unique index on `username`
- unique index on `email`
- unique index on `phoneNumber`
- Sequelize `hasMany` `Cards`

## Transactions
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`cost`|numeric(6,2)|not null|
|`reason`|string(50)|not null|
|`userId`|integer|not null, fkey, indexed|
|`friendsId`|integer|not null, fkey, indexed|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

- Sequelize `hasMany` `Transactions` association with `User`

## Owes
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`userId`|integer|not null, fkey, indexed| (doing the oweing)
|`userOwedId`|integer|not null, fkey, indexed| (user Owed)
|`transactionId`|integer|not null, fkey, indexed|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

## FriendsJoinTable
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`userId`|integer|not null, fkey, indexed|
|`transactionId`|integer|not null, fkey, indexed|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

- Sequelize `hasMany` `Transactions` association
- Sequelize `hasMany` `Users` association

## Friends
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`userId`|integer|not null, fkey, indexed|
|`friendedId`|integer|not null, fkey, indexed|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

- Sequelize `hasMany` `User` association

## CardInformation
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`nameOnCard`|string(50)|not null|
|`cardNumber`|numeric(16, 0)|not null|
|`csc`|numeric(4, 0)|not null|
|`expDateMonth`|numeric(2, 0)|not null|
|`expDateYear`|numeric(2, 0)|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

- Sequelize `belongsTo` `User` association 