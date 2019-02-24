# Database Schema

## **`users`**
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | integer | not null, primary key |
| `username`| string | not null, indexed, unique |
| `email`| string | not null, unique |
| `password_digest` | string | not null |
| `session_token` |string | not null, indexed, unique |
| `buying_power_cents` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `username, unique: true`
* index on `session_token, unique: true`

## **`stocks`**
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | integer | not null, primary key |
| `ticker_symbol`| string | not null, indexed, unique |
| `company_name` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index `ticker_symbol`, `unique: true`
* index `company_name`, `unique: true`

## **`watch_lists`** (joins table)
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | integer | not null, primary key |
| `user_id`| integer | not null, unique |
| `stock_id`| integer | not null, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `user_id, unique: true`
* index on `stock_id, unique: true`

## **`portfolios`** (joins table)
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | integer | not null, primary key |
| `user_id`| integer | not null, unique |
| `stock_id`| integer | not null, unique |
| `shares` | float | not null | 
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `user_id, unique: true`
* index on `stock_id, unique: true`

## **`transactions`** (joins table)
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | integer | not null, primary key |
| `user_id`| integer | not null, unique |
| `stock_id`| integer | not null, unique |
| `transaction_type` | string | not null |
| `share_amount` | integer | not null |
| `share_price` | float | not null |
| `buy_date` | datetime | not null |
| `sell_date` | datetime | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `user_id, unique: true`
* index on `stock_id, unique: true`
