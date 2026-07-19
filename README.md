#  Form for job application or contact
Design for a form for job application or contact purposes.
# Job Application Form

A simple, client-side job application form with custom validation — no libraries, no dependencies.

## Features

- Fields: Name, Email, Phone, Message
- Custom validation on submit (no native browser validation — `novalidate` is set)
- Inline error messages per field
- Invalid fields get a red border via a `.invalid` class
- Success message shown and form reset on valid submission

## Validation Rules

| Field   | Rule                                      |
|---------|--------------------------------------------|
| Name    | Required, non-empty after trimming         |
| Email   | Required, must match `user@domain.tld` pattern |
| Phone   | Required, must be exactly 10 digits        |
| Message | Required, non-empty after trimming         |

## File Structure

```
.
├── index.html   # Markup + validation logic (inline <script>)
└── style.css    # Styling
```

## Usage

Open `index.html` in a browser. No build step or server required.

## Known Limitations

- Validation is client-side only — there's no backend, so submissions aren't actually sent anywhere.
- Email/phone patterns are basic (e.g. phone assumes a 10-digit format with no country code support).
- Validation logic is inline in `index.html` rather than a separate `.js` file.

## Author 💻

Yash Yatin Ganatra
