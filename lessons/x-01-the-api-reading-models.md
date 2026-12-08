---
id: X-01
title: The API: reading models
summary: Make a read-only token and read EA Explorer through its REST API: who you are, the models, a type's form.
---

## What you will do

Read EA Explorer from a program: make a token that can only read, check who it acts as, list the models and read the form of an entity type.

## Before you start

- EA Explorer running and the model **Protea Insurance (tutorials)**.
- The request file **x-01-requests.http** (below), for VS Code's REST Client or any .http runner; or curl.

## Steps

1. Open **Me > My tokens and keys**, **New**: a token named **tutorial read**, the area for models **read**, 7 days. **Create**, and copy the secret now: it is shown once.
2. Open `https://<your EA Explorer address>/api/docs`: every call, what it takes and what it returns. Read `GET /api/v1/me` and `GET /api/v1/models`.
3. Open **x-01-requests.http**; put your address and your token at the top. Never save the file with a real token where others see it.
4. Send **Who am I?**: the answer is your account.
5. Send **The models I can see**: find **Protea Insurance (tutorials)** and copy its `id`.
6. Put the id in the last request and send it: the form of **ApplicationComponent**, its attributes.

## Check your work

Each call answers 200 with what it read. Try one call without the token: it answers 401.

## If something goes wrong

- **401.** No token, or it is wrong, revoked or expired.
- **403.** The token lacks the area: make one with it.

## What next

X-02 writes. To read more: [[call-the-rest-api]], [[get-a-token-or-api-key]], [[try-the-api-in-the-browser]].
