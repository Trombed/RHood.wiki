### Backend Routes 
***
## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - Sign Up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `stocks`

* `GET /api/stocks/:stock_id` - Company and stock details page
 
### `transactions`

* `GET /api/transactions/user_id` - Retrieve user's transaction history
* `POST /api/transactions/user_id` - Create (BUY and SELL) transactions

### `watch List`

* `GET /api/watchlists/user_id` - Retrive user's stocks watch list
* `POST /api/user_id/watchlists/stock_id` - Add stock to watch list
* `DELETE /api/user_id/watchlists/stock_id` - Add stock to watch list