---
id: X-02
title: The API: writing and importing
summary: Add an entity through the API with a read-write token, and commit it on screen.
---

## What you will do

Write to EA Explorer from a program: add an application through the API, see it as your uncommitted change, and commit it.

## Before you start

- X-01 done; the model **Protea Insurance (tutorials)**.
- The request file **x-02-requests.http** (below).

## Steps

1. Make a second token, **tutorial write**, with the models area **read-write**, 1 day. Copy the secret.
2. Open **x-02-requests.http**: put in your address, the token, and the model's id from X-01.
3. Send it: the answer is 201 with the new entity, **Claims Chatbot**.
4. In EA Explorer, open the model's **Content > Changes**: the entity is your uncommitted change. **Commit**.
5. Revoke the write token: **Me > My tokens and keys**, revoke.

## Check your work

**Claims Chatbot** is in the model, committed; the token is revoked.

## If something goes wrong

- **422.** What you sent is missing something; the message names the field.
- **The entity is not visible to others.** It is not committed yet.

## What next

X-03 syncs from another system. To read more: [[call-the-rest-api]], [[revoke-a-token]].
