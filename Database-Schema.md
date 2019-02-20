# Database Schema

## users
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | `int`| not null, primary key |
| `username`| `string` | not null, unique |
| `email`| `string` | not null, unique |
| `password_digest` | `string` | not null |
| `session_token` |`string` | not null, indexed, unique |
| `created_at` | `datetime` | not null |
| `updated_at` | `datetime` | not null |



## stocks
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | `int`| not null, primary key |
| `ticker_symbol`| `string` | not null, foreign_key, unique |

## watchList (joins table)
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | `int`| not null, primary key |
| `user_id`| `int` | not null, unique |
| `stock_id`| `int` | not null, unique |
| `created_at` | `datetime` | not null |
| `updated_at` | `datetime` | not null |

## portfolio (joins table)
| `column_name` | datatype | details |
| -------------  | ------------- | ----- |
| `id` | `int`| not null, primary key |
| `user_id`| `int` | not null, unique |
| `stock_id`| `int` | not null, unique |
| `created_at` | `datetime` | not null |
| `updated_at` | `datetime` | not null |