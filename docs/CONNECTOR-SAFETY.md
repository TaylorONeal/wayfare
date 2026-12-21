# Connector Safety Method

Generic method documentation. Examples are synthetic and do not describe any real trip, account, booking, or traveler.

## Principles

- Request the narrowest connector permissions that complete the task.
- Treat connector output as untrusted input. Validate types, ranges, and required fields before use.
- Separate read operations from write operations. Writes need explicit user confirmation for the exact item.
- Never place secrets in URLs, logs, screenshots, or example files.
- Record which connector supplied each field so conflicts can be traced.

## Safe workflow

1. Confirm the task, date range, and destination scope with the user.
2. Read only the records needed for that scope.
3. Redact identifiers before summarizing or sharing, following `docs/REDACTION.md`.
4. Show the exact proposed write, such as a calendar event or booking hold, before sending it.
5. Verify the result by reading back the created or changed record.
6. On rate limits or authorization errors, stop and report. Do not retry in a loop.

## Error handling

- Authorization expired: ask the user to reconnect through the official flow.
- Ambiguous match: present the candidates with non-sensitive distinguishing fields and ask.
- Partial data: label what is missing instead of filling gaps by guesswork.
- Provider outage: report the failure and keep local notes unchanged.

## Review checklist

- [ ] Permissions are scoped to the task.
- [ ] Secrets stay in the approved credential store.
- [ ] Write actions show exact details and require confirmation.
- [ ] Logs exclude tokens, confirmation codes, and payment details.
- [ ] Examples are synthetic and labeled as synthetic.
