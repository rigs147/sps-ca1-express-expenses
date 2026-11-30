# Meridian Expenses — Node.js / Express

## CA2 security testing pipeline

Setup instructions are in the original CA1 README below.

### Run the security tests

```bash
npm ci
node --test tests/security/claim-ownership.test.js
```

The tests create their own temporary database and signing secret. You can run
them without creating a `.env` file or seeding the application first.

The four tests check that:

- Staff can read their own claims and receive `404` for another staff member’s claim.
- The same ownership rule applies to receipt downloads.
- A claim for `0.01` is saved. Zero and negative amounts are rejected.
- Anonymous export requests are redirected to login, ordinary staff receive
  `403`, and a finance user can download the CSV.

### CI pipeline

Every pull request runs five jobs in `.github/workflows/semgrep.yml`:
a general Semgrep scan, a dedicated SQL injection check, `npm audit`, Gitleaks
and the application security tests. The SQL injection check and the application
security tests must both pass before a pull request can merge into `main`.

## Original CA1 Readme

Issued for **CCT PGDip Cybersecurity (Sep 2026 intake)**, Secure Programming and Scripting, **CA1 (40%)**.

> ## ⚠️ This application is deliberately insecure
> It is a teaching artefact. It contains multiple serious, exploitable security
> defects **on purpose**. Do not deploy it, do not put it on a public network,
> and do not reuse any of this code in real work.
>
> It binds to **127.0.0.1 only**. Keep it that way.
>
> All data in it is fabricated. No real person, account or payment appears here.

## What it is

A small staff expense-claim portal: staff sign in, submit claims, view their own
claims and download receipts. Finance and admin roles exist. It is about the size
of a real internal tool that nobody security-reviewed.

## Running it

Tested with Node.js v26.13.0 and npm v11.20.0.

Important:
Create .env file in root directory from .env.example before running. 
This is needed to store JWT_SECRET which is read from .env in server.js.

```bash
npm install
npm run seed            # creates expenses.db and sample receipts
npm start               # http://127.0.0.1:3000
```

Sample accounts (the passwords are weak on purpose):

| Username | Password | Role |
|---|---|---|
| `jdoe` | `password1` | staff |
| `rsmith` | `letmein` | staff |
| `achen` | `Summer2026` | finance |
| `admin` | `admin` | admin |

## Your task

The brief is the authority — this file only tells you how to run the thing. In
summary you must identify **at least six distinct security vulnerabilities**,
demonstrate each one, classify it, assess its impact, and fix it.

Two things students routinely lose marks on:

- **Six distinct vulnerabilities, not six instances of one.** Three injectable
  parameters in the same query pattern is one vulnerability found three times.
- **A proof-of-concept is required.** "This looks vulnerable to X" scores far
  below a request, a response and a screenshot showing X actually happening.

## Rules of engagement

Test **only** this application, **only** on your own machine, **only** on
localhost. Nothing here authorises you to test any CCT system, any third-party
site, or anything else. Doing so is a disciplinary matter and, under the Criminal
Justice (Offences Relating to Information Systems) Act 2017, potentially a
criminal one.

## Declaring AI use

The AI Fluency declaration table in the brief is compulsory. Using a tool to help
find or explain a vulnerability is permitted; not declaring it is not.
