# Backend Ledger

A REST API for user registration, account management, and transfers. It uses Express and MongoDB (through Mongoose). Account balances are calculated from immutable debit and credit ledger entries.

## Requirements

- Node.js and npm
- A MongoDB deployment whose topology supports transactions (the transfer endpoints use MongoDB sessions and transactions)
- Gmail OAuth2 credentials if registration and transaction notification emails are needed

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root:

   ```dotenv
   MONGO_URI=mongodb://127.0.0.1:27017/backend-ledger
   JWT_SECRET=replace-with-a-long-random-secret

   # Optional: Gmail OAuth2 email notifications
   EMAIL_USER=you@example.com
   CLIENT_ID=your-google-oauth-client-id
   CLIENT_SECRET=your-google-oauth-client-secret
   REFRESH_TOKEN=your-google-oauth-refresh-token
   ```

   Use the connection string for your MongoDB deployment. If email credentials are omitted, email delivery will fail to connect or send, but the API's mail service logs the error.

3. Start the API:

   ```bash
   npm run dev     # development, with nodemon
   npm start       # regular start
   ```

   The server listens on port `3000`. `GET /` returns a simple health message.

## Authentication

Register or log in to receive a JWT. The API returns the token in the JSON response and sets it in a `token` cookie. Protected endpoints accept either that cookie or an authorization header:

```http
Authorization: Bearer <token>
```

Logging out blacklists the current token for its remaining three-day lifetime and clears the cookie.

## API

All request and response bodies use JSON. IDs below are MongoDB ObjectIds.

### Auth

| Method | Path | Body | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | `{ "email": "person@example.com", "name": "Person", "password": "secret123" }` | Create a user; returns the user and JWT. Password must be at least 6 characters. |
| `POST` | `/api/auth/login` | `{ "email": "person@example.com", "password": "secret123" }` | Log in; returns the user and JWT. |
| `POST` | `/api/auth/logout` | — | Blacklist the presented token and clear the cookie. |

### Accounts (authentication required)

| Method | Path | Body | Description |
| --- | --- | --- | --- |
| `POST` | `/api/accounts` | — | Create an account for the logged-in user (currency defaults to INR). |
| `GET` | `/api/accounts` | — | List the logged-in user's accounts. |
| `GET` | `/api/accounts/balance/:accountId` | — | Get an account's balance, calculated as credits minus debits. |

### Transactions

| Method | Path | Authentication | Body | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/api/transactions` | User token | `{ "fromAccount": "<id>", "toAccount": "<id>", "amount": 100, "idempotencyKey": "unique-request-id" }` | Transfer funds between accounts. Uses the idempotency key to identify repeat requests. |
| `POST` | `/api/transactions/system/initial-funds` | System-user token | `{ "toAccount": "<id>", "amount": 100, "idempotencyKey": "unique-request-id" }` | Credit initial funds from the configured system user's first account. |

Transaction amounts must be positive in normal use. Transfers require active accounts and sufficient sender balance. A transfer creates a debit and credit ledger entry in a MongoDB transaction. The implementation currently waits 15 seconds between those ledger writes.

## Example

Register and save the returned token:

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"email":"person@example.com","name":"Person","password":"secret123"}'
```

Create an account using the token:

```bash
curl -X POST http://localhost:3000/api/accounts \
  -H 'Authorization: Bearer <token>'
```

Then use the returned account `_id` in a transaction or balance request.

## Data model

- **User:** email, name, hashed password, and a system-user flag.
- **Account:** owner, status (`ACTIVE`, `FROZEN`, or `CLOSED`), and currency.
- **Transaction:** source and destination accounts, amount, status, and unique idempotency key.
- **Ledger entry:** immutable credit or debit associated with an account and transaction.

## Scripts

- `npm run dev` — start with nodemon.
- `npm start` — start with Node.js.
- `npm test` — currently a placeholder; no automated test suite is configured.
