---
id: S-06
title: Diagnose and self-test
summary: Read the health of every part, the logs, and run the smoke test.
---

## What you will do

Find out whether the installation is well: the health of every part, the logs, and the self-test that signs in as every role and opens every page.

## Before you start

- The full EA Explorer (S-01), as a Super Admin. A non-production installation for the self-test.
- No starting file.

## Steps

1. Look at the dot in the top bar: green, amber or red. Open **System Admin > Running > Health**.
2. Open **System Admin > Logs**: pick a service, filter by level **error**.
3. Open **System Admin > Tools > Self-test**, **Smoke test**, and start it. It makes its own test data and removes it.
4. Read its report.

## Check your work

The smoke test passes, and you know where health, logs and the report are.

## If something goes wrong

- **The smoke test fails.** Its report names the step: read the logs for that service.

## What next

S-07 looks after Lite. To read more: [[see-the-health-of-every-part]], [[read-the-logs]], [[run-the-self-test]].
