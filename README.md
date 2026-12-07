# Console user login with temporary passwords via Mailjet

A Java console application that logs users in with a temporary password sent by email. The password is generated on request, emailed through the Mailjet API, and expires after a short time or when the user logs out; it is never stored in a database. Built as a course assignment (Java course, Campus Mölndal, 2024); the assignment brief is in [requirements.md](requirements.md).

## Features

- Console menu: log in, register, list users, exit
- Random temporary password generation
- Email delivery through the Mailjet Send API v3.1
- Timer that invalidates the code after it expires

## Tech stack

Java 21, Maven, Mailjet Java client, java-dotenv, JUnit 5, Mockito.

## Running locally

Create a `.env` file in the project root with these variables (see [free_email_account.md](free_email_account.md) for getting Mailjet keys):

- `MJ_APIKEY_PUBLIC`
- `MJ_APIKEY_PRIVATE`
- `FROM_EMAIL`
- `FROM_NAME`
- `USER_EMAIL`

Then build and run `se.dsve.Main` from your IDE or with Maven.

## Status

Course exercise, not maintained.

## Licence

See [LICENSE](LICENSE).
