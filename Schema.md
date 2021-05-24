# **Database Schema**

## **`users`**

| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| username       | varchar   | not null              |
| email          | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

## **`businesses`**
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | int       | not null, primary key |
| name        | varchar   | not null              |
| type        | varchar   | not null              |
| address     | varchar   | not null              |
| hours       | varchar   | not null              |


## **`reviews`**

| column name | data type | details               |
| ----------- | --------- |---------------------- |
| id          | int       | not null, primary key |
| userId      | int       | not null              | 
| businessId  | int       | not null              |
| reviewText  | text      | not null              |

- `userId` references `users` table
- `businessId` references `business` table
<!-- reviews.userId > users.id -->

## **`ratings`**

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | int       | not null, primary key |
| userId      | int       | not null              |
| businessId  | int       | not null              |
| score       | int       | not null              |

- `userId` references `users` table
- `businessId` references `business` table
<!-- ratings.userId > users.id -->