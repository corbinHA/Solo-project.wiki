## Users
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`firstName`|string(50)|not null|
|`lastName`|string(50)|not null|
|`username`|string(50)|not null, unique, indexed|
|`hashedPassword`|string.binary|not null|
|`email`|string(100)|not null, unique, indexed|
|`balance`|numeric(10, 2)|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

- unique index on `username`
- unique index on `email`
- unique index on `phoneNumber`

## Transactions
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`cost`|numeric(6,2)|not null|
|`reason`|string(50)|not null|
|`userId`|integer|not null, fkey, indexed|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

- Sequelize `hasMany` `Users` association with `UserTransactions`

## UsersTransactions
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`userId`|integer|not null, fkey, indexed|
|`transactionId`|integer|not null, fkey, indexed|
|`amountOwed`|numeric(6,2)|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

- Sequelize `hasMany` `Transactions` association
- Sequelize `hasMany` `Users` association
