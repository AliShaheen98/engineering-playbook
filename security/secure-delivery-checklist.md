# Secure Delivery Checklist

A baseline for typical web and mobile products. It supports a security review and does not replace one. Regulated or high-risk systems need specialist assessment.

## Design

- [ ] Sensitive data is listed, with a reason for collecting each item
- [ ] Every role is defined with what it can see and change
- [ ] Abuse cases are considered: what would a dishonest user try?

## Authentication and Sessions

- [ ] Passwords are hashed with a modern algorithm such as Argon2id or bcrypt
- [ ] Login and reset endpoints are rate limited
- [ ] Tokens expire and can be revoked
- [ ] No default or shared credentials exist in any environment
- [ ] The application refuses to start when a required secret is missing

## Authorization

- [ ] Checked on the server for every request
- [ ] Ownership and tenant are verified, not only role
- [ ] Denied by default
- [ ] Automated tests attempt access with the wrong user and the wrong tenant

## Input and Output

- [ ] Validated on the server against an explicit schema
- [ ] Database queries are parameterized
- [ ] Output is encoded for its context
- [ ] Uploads are limited by type and size and stored outside the web root
- [ ] Errors shown to users reveal no internal detail

## Secrets

- [ ] Stored in environment configuration or a secret manager, never in the repository
- [ ] Different for each environment
- [ ] Automated secret scanning is enabled
- [ ] If one leaks, **rotate it first**. Removing it from the latest commit does not remove it from history.

## Mobile

- [ ] Tokens are kept in Keychain or Keystore-backed storage
- [ ] Nothing in the application package is treated as secret
- [ ] Security rules are enforced by the server, not by the application

## Dependencies and Deployment

- [ ] Dependencies are scanned and high-severity findings are triaged
- [ ] HTTPS everywhere, with security headers set
- [ ] Allowed origins are listed explicitly
- [ ] Least-privilege accounts for database and cloud access
- [ ] Backups exist and a restore has been tested

## Logging

- [ ] Sign-ins, permission changes, and sensitive actions are recorded
- [ ] Logs contain no passwords, tokens, or unnecessary personal data

## Triage

| Severity | Example | Action |
|---|---|---|
| Critical | Data accessible without authentication | Stop the release, fix now |
| High | A user can reach another user's data | Fix before release |
| Medium | Missing rate limit on a low-risk endpoint | Schedule with an owner and date |
| Low | A header missing with little practical effect | Add to backlog |
