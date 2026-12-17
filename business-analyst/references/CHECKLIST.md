# Review Checklist

## 1. Ease of usage
- Task completed in minimal steps; sensible defaults and prefilled data
- Clear success/error/loading/empty states and actionable error messages
- Undo, confirm-before-destructive, draft/autosave where data loss is possible
- Search, filter, sort, pagination on lists; bulk actions where volume is high
- Onboarding/help text; forms validate inline

## 2. Intuitive design
- Consistent navigation, naming, icons, and terminology
- Clear primary actions; visual hierarchy
- Responsive on mobile/tablet; accessibility (labels, contrast, keyboard, alt text)
- Predictable behavior across similar screens

## 3. End-to-end workflow management
For each entity and each role:
- Create → view → edit/update → delete/archive → restore
- Status/state transitions defined, with who can trigger them
- Approvals, notifications, and confirmations at key steps
- Exception paths: cancel, refund/reverse, retry, failure recovery
- Data import/export, reporting, and history/audit trail
- Admin/management screens for configuration, users, content, and settings
- Lifecycle outside happy path: account creation, password reset, profile update, deactivation/deletion

## 4. Security
- Authentication: strong flows, session/token expiry, logout, reset, MFA where warranted
- Authorization: role checks server-side, least privilege, no IDOR
- Input validation/sanitization (XSS, injection); file upload limits
- Secrets not in source; env config; HTTPS; security headers; CORS
- Sensitive data protection and privacy (PII, consent, retention)
- Rate limiting / abuse prevention (forms, login, APIs)
- Audit logging of critical actions; dependency vulnerabilities
