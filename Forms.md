# Forms

## Options

* **Name** string

  Name is a case-sensitive string used to look up forms while parsing a submission. It will be matched to your `_form_name` field.

* **Emails** []Email

  Emails is a list of emails. Generally you want to use the `AddEmail` method instead of adding emails directly.

* **Redirect** string

  Redirect is used when with the default handlers to return `303 See Other` and points the browser to the set value.
* **ReCAPTHCA** bool

  When ReCAPTCHA is set to `true` the default handlers with verify the `g-recaptcha-response` field.
* **Ignore** []string

  Ignore is a list of fields to remove from `Email.Order`. Making it easy to keep verification fields out of emails.