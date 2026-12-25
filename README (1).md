# Juice Shop Security Lab

A hands-on security testing lab against [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), a deliberately vulnerable web application built for practicing and learning about common web security flaws. All testing was performed against a local Docker instance only.

## Setup

```
docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop
```

The app was then accessed at `http://localhost:3000`.

## Findings

| # | Vulnerability | OWASP Category | How I Exploited It | Impact | Fix |
|---|---|---|---|---|---|
| 1 | SQL Injection (login) | A03 Injection | Entered `' or 1=1--` as the email, any password | Logged in without valid credentials; could target the admin account specifically | Use parameterized queries; never build SQL with string concatenation |
| 2 | DOM-based XSS (search) | A03 Injection | Searched `<iframe src="javascript:alert('xss')">` | Arbitrary JavaScript execution in the victim's browser; could be used to steal session data | Sanitize/encode user input before rendering; enforce a Content Security Policy |
| 3 | Exposed Sensitive Files | A05 Security Misconfiguration | Visited `/ftp` directly, no login required | Internal documents (`legal.md`) readable by anyone | Restrict directory access; require authentication for internal file paths |
| 4 | Broken Access Control (admin panel) | A01 Broken Access Control | After bypassing login as admin, visited `/#/administration` | Full list of registered users' emails exposed; ability to delete customer reviews | Enforce server-side role checks on every admin route, not just hide the link in the UI |
| 5 | Weak / Guessable Credentials | A07 Identification & Authentication Failures | Logged in as admin without the account's password ever having been changed | Account takeover via credential guessing | Enforce a strong password policy and mandatory password change on first login |

## Evidence

Screenshots for each finding are in [`/screenshots`](./screenshots).

- `sql-injection-login.png` — bypassing login with `' or 1=1--`
- `xss-search.png` — JavaScript alert triggered via the search bar
- `ftp-legal-file.png` — `legal.md` readable with no authentication
- `admin-panel-redacted.png` — admin panel reached after the login bypass (user emails blurred)

## Disclaimer

This testing was performed only against a local, self-hosted instance of Juice Shop for educational purposes. No production systems or real user data were involved.
