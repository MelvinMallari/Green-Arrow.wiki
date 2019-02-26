## HTML
* `GET` / `StaticPagesController#Root`

## API Endpoints
**`users`**

* `GET /api/users` - returns user_id, username, email of all users
* `POST /api/users` - signs up a user

**`session`**
* `POST /api/session` - user login
* `DELETE /api/session` - user logout

**`stocks`**
* `GET /api/stocks` - returns all stocks
* `GET /api/stocks/:symbol` - returns a stock given ticker symbol
* `GET /api/stocks/:name` - returns a stock given ticker symbol

**`portfolios`**
* `GET /api/portfolios/:user_id` - returns a user's portfolio
* `POST /api/portfolios/:user_id` - adds to a user's portfolio

**`watchList`**
* `GET /api/watchLists/` - returns a user's watchlist
* `POST /api/watchLists/:stock_id` - adds a stock to a user's watchlist
* `DELETE /api/watchLists/:stock_id` - deletes a stock to a user's watchlist