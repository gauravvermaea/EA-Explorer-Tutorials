---
id: S-03
title: Users, roles and access
summary: Add people, give them installation roles, and roles on a model.
---

## What you will do

Set up four people: add them, give each an installation role, and give them roles on a model, so each sees and does what their work needs and no more.

## Before you start

- The full EA Explorer (S-01), as a System Admin; the model **Protea Insurance (tutorials)**.
- The list **users.xlsx** (below): invented people.

## Steps

1. Open **System Admin > Users and roles**, **Open Keycloak**.
2. For each person in **users.xlsx**: **Users > Add user** (user name, email, name), **Create**, then **Credentials**: a temporary password.
3. Give each their installation role: **Role mapping**, **Assign role**.
4. In EA Explorer, open the model, its **People** tab, and give each their role on it, as the list says.
5. Check: **System Admin**, see who has a role.

## Check your work

Each person has their installation role and their role on the model; the Auditor has none on the model.

## If something goes wrong

- **A person cannot see the model.** They need a role on it as well as an installation role.

## What next

S-04 backs up and restores. To read more: [[add-a-person-in-keycloak]], [[give-someone-an-installation-role]], [[give-people-roles-on-a-model]].
