# Contributing

Contributions to the webhook documentation and examples are welcome.

## Report a documentation issue

Include the page, the passage or step affected, and the correction or clarification
needed. For connection problems, describe the expected and observed behavior.
Remove credentials, phone numbers and message contents from any attached samples.

## Update documentation

- Update the Persian and English editions together when changing shared information.
- Check relative links, image paths and heading structure.
- Preserve exact field labels, placeholders, commands and code.
- Describe only behavior supported by the webhook specification or reproducible tests.
  Distinguish receiver design recommendations from service requirements.
- Include a reference or sanitized example when proposing a technical correction.

## Add an example

Make each example self-contained, with setup instructions, a required runtime and
any dependencies listed. Prefer the standard library when it meets the example's
needs. Include request verification, response handling and documented failure cases
in the example and its checks.

Use synthetic data and test-only credentials. Label synthetic fixtures clearly;
they are not captured service requests. Never include live secrets or customer data.

## Before submitting

Review the diff, check links and run `git diff --check`. Keep text files in UTF-8
with LF line endings. If the change adds executable code, document the checks
performed and the runtime used.
