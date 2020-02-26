
# `Users`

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

# `Stocks`
## ### 
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| id                 | integer   | not null, primary key     |
| ticker_symbol      | string    | not null, indexed, unique |
| name               | string    | not null, indexed, unique |
| description        | string    | not null                  |
| sector             | string    | not null                  |
| ceo                | string    | not null                  |
| employees          | integer   | not null                  |
| headquarter        | string    | not null                  |
| market_cap         | float     | not null                  |
| per                | float     | not null                  |
| dividend_yield     | float     | not null                  |
| average_volume     | float     | not null                  |
| one_day_record     | hash      | not null                  |
| one_week_record    | hash      | not null                  |
| one_month_record   | hash      | not null                  |
| three_month_record | hash      | not null                  |
| one_year_record    | hash      | not null                  |
| five_year_record   | hash      | not null                  |
|                    |           |                           |

* `index on id, unique: true`
* `index on ticker_symbol, unique: true`
* `index on name, unique: true`

# Watch list 

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| stock_id     | integer   | not null, foreign key |
| user_id      | integer   | not null, foreign key |


* `index on id, unique: true`

# `Transaction`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| user_id           | integer   | not null, foreign key .   |
| stock_id          | integer   | not null, foreign key     |
| shares_bought     | integer   | not null                  |
| shares_buy_price  | float     | not null                  |
| shares_sell_price | float     | not null                  |
| shares_sell_price | float     | not null                  |
| is_complete?      | boolean   | not null, default: false  |


* `index on id, unique: true`