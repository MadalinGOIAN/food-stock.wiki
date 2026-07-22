# /auth
## /signup
### POST /auth/signup
Proxies signup request to Supabase server

**Request**
- `email`: string
- `name`: string
- `password`: string

**Response**
- `error`: string
<br>_or_
- `message`: string

## /login
### POST /auth/login
Proxies login request to Supabase server

**Request**
- `email`: string
- `password`: string

**Response**
- `error`: string
<br>_or_
- `message`: string

## /refresh
### POST /auth/refresh
Proxies session refresh request to Supabase server

**Response**
- `error`: string
<br>_or_
- `message`: string

## /logout
### POST /auth/logout
Clears session cookies

**Response**
- `error`: string
<br>_or_
- `message`: string

## /account
### DELETE /auth/account
Re-authenticates user and soft-deletes their account

**Request**
- `password`: string

**Response**
- `error`: string
<br>_or_
- `message`: string