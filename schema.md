
###  `Users`
***
### 
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| funds           | float     | not null                  |

* `index on username, unique: true`
* `index on email, unique: true`
* `index on session_token, unique: true`

### `Stocks`
## ### 
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| id                 | integer   | not null, primary key     |
| ticker_symbol      | string    | not null, indexed, unique |
| name               | string    | not null, indexed, unique |

* `index on id, unique: true`
* `index on ticker_symbol, unique: true`
* `index on name, unique: true`

###  `Watch list` 

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| stock_id     | integer   | not null, foreign key |
| user_id      | integer   | not null, foreign key |

* `stock_id references Stocks`
* `user_id references Users`
* `index on id, unique: true`

### `Transaction`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| user_id           | integer   | not null, foreign key .   |
| stock_id          | integer   | not null, foreign key     |
| shares_bought     | integer   | not null                  |
| shares_buy_price  | float     | not null                  |
| shares_sell_price | float     |                           |
| is_complete       | boolean   | not null, default: false  |

* `stock_id references Stocks`
* `user_id references Users`
* `index on id, unique: true`