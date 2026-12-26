# Expenses Backend

JSON API for a small personal-expenses tracker: bank accounts and the
deposits/withdrawals against them. Adding or deleting a transaction updates
the account balance, and a withdrawal larger than the balance is rejected.

This is the backend half of a two-repo app. The React/Redux frontend lives at
[expenses-frontend](https://github.com/Jonahmallard/expenses-frontend) and
expects this API at `http://localhost:3000`.

## Tech stack

- Ruby 2.6.1 (pinned in `.ruby-version` and the `Gemfile`)
- Rails 6.0.3.4, API-only mode (`config.api_only = true`)
- SQLite3 database (development, test, and production are all SQLite files
  under `db/`)
- Puma web server
- `rack-cors` (all origins allowed, so the frontend can call the API from
  another port)
- `active_model_serializers` for JSON responses

## Prerequisites

- Ruby 2.6.1 — the version is pinned, so use a version manager such as rbenv
  or RVM if your system Ruby is different. Note that Ruby 2.6 and Rails 6.0
  are both past end-of-life; this is a 2021 project kept as-is.
- Bundler
- SQLite3

No environment variables or external services are needed for development.

## Setup

```bash
git clone https://github.com/Jonahmallard/expenses-backend.git
cd expenses-backend
bundle install
rails db:setup   # creates the SQLite database, loads the schema, and seeds it
rails server     # serves on http://localhost:3000
```

The seed data creates one account, "Checking", with a balance of 1000, plus a
sample $10 deposit and $10 withdrawal.

Keep the server on port 3000 — the frontend's API calls are hardcoded to
`http://localhost:3000`.

## API

Accounts have `name` and `balance`; transactions belong to an account and
have `amount`, `kind` (`deposit` or `withdraw`), `date`, and `description`.
Account responses include the account's transactions.

| Method | Path | Description |
| --- | --- | --- |
| GET | `/accounts` | List all accounts (with their transactions) |
| POST | `/accounts` | Create an account (`account[name]`, `account[balance]`) |
| GET | `/accounts/:id` | Show one account |
| PATCH/PUT | `/accounts/:id` | Rename an account (`account[name]`; only the name is updatable) |
| DELETE | `/accounts/:id` | Delete an account |
| GET | `/accounts/:account_id/transactions` | List an account's transactions |
| POST | `/accounts/:account_id/transactions` | Add a transaction (`transaction[amount]`, `transaction[kind]`, `transaction[date]`, `transaction[description]`); updates the account balance and returns the account |
| GET | `/accounts/:account_id/transactions/:id` | Show one transaction |
| DELETE | `/accounts/:account_id/transactions/:id` | Delete a transaction; reverses its effect on the balance and returns the account |

Example:

```bash
curl http://localhost:3000/accounts
curl -X POST http://localhost:3000/accounts/1/transactions \
  -H "Content-Type: application/json" \
  -d '{"transaction": {"amount": 25, "kind": "withdraw", "description": "Groceries"}}'
```

A withdrawal that exceeds the account balance returns
`{"error": "Balance too low"}` and is not saved.

## Tests

The `test/` directory contains only the generated Rails scaffold tests
(all commented out) — there is no real test suite yet.

## License

MIT — see [LICENSE](LICENSE).
