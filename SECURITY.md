# Security Policy

## Design

FROST is a static, self-contained web application:

- No backend or database
- No user accounts or passwords
- No API keys or secrets in the repository
- No analytics, advertising, or third-party scripts
- No external network requests from the application
- User data remains in browser LocalStorage on the user's device
- A restrictive Content Security Policy is included in `index.html`
- User-entered content is escaped before display
- Imported backups are size-limited and normalized before use
- CSV exports guard against spreadsheet formula injection

## Important limitations

LocalStorage is not encrypted. Anyone with access to the same unlocked browser profile or device may be able to read or modify the locally stored data. Do not store passwords, banking details, or other highly sensitive secrets in task notes.

A public GitHub Pages site can be opened by anyone who has the link. Visitors only see the application code and their own browser's local data; they do not receive another visitor's tasks.

## Repository protection

The repository owner should:

- Enable two-factor authentication or a passkey on GitHub
- Avoid adding collaborators who do not need write access
- Enable secret scanning and push protection when available
- Protect the `main` branch when available
- Never commit tokens, passwords, `.env` files, or personal backups

## Reporting a vulnerability

Please report security problems privately to the repository owner instead of opening a public issue with exploit details.
