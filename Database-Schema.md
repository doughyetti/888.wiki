# **Database Schema**

## `users`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| first_name         | string    | not null,                 |
| last_name          | string    | not null,                 |
| email             | string    | not null, indexed, unique |
| phoneNumber             | integer    | not null, unique |
| hashed_password    | string    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `Menu`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| type         | string    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `Item`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| menuID         | integer    | not null,                 |
| name         | string    | not null,                 |
| description         | string    | not null,                 |
| price         | integer    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `Order`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| customerId         | integer    | not null,                 |
| orderDate         | datetime    | not null,                 |
| totalPrice         | integer    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `OrderItem`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| orderId         | integer    | not null,                 |
| itemId         | integer    | not null,                 |
| quantity         | integer    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `Review`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| customerId         | integer    | not null,                 |
| description         | string    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `Review`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| customerId         | integer    | not null,                 |
| tableId         | integer    | not null,                 |
| bookingDate         | datetime    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `Table`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| capacity         | integer    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |
