# Incoming-SMS webhook settings

[فارسی](panel-settings.md) · [Connection guide](connection.en.md)

Use the **وبهوک جدید** form at
`https://www.payam-resan.com/portal/api/webhook/new` to configure the destination,
request method, body template and custom headers for incoming-SMS notifications.

## Form fields

| Setting | Description |
|---|---|
| Title — عنوان | Required title, with a form length limit of 3–100 characters. |
| Destination — آدرس مقصد | Required receiver URL, with a form length limit of 2000 characters. Replace the example `https://example.com/webhook` with your receiver's URL. |
| Request method — متد درخواست | Select `GET` or `POST`. |
| Also call the default webhook — ارسال چندتایی فعال باشد | Applies when **وبهوک جداگانه برای هر خط** is enabled. When on, the account's default webhook is also called even when the line has its own dedicated webhook. |
| Body template — قالب بدنه | Configure the request body. This field is active for POST. |
| Custom headers — هدرهای سفارشی | Use **افزودن هدر جدید** to add headers. Header names must be unique; values can contain placeholders. |
| Actions | Use **ثبت وبهوک** to submit the form or **بازگشت به فهرست** to return to the list. |

The length limits above describe the form fields, not request payload limits.
The **ارسال چندتایی فعال باشد** option controls calling the default account
webhook alongside the line's dedicated webhook, not batching SMS messages in a request.

## Available placeholders

| Placeholder | Meaning |
|---|---|
| `{inboxId}` | Unique identifier of the received message in the system |
| `{senderNumber}` | Number that sent the message |
| `{receiverNumber}` | Your line on which the message was received |
| `{body}` | Full text of the received SMS |
| `{receivedAt}` | Time the message was received on the line |

These placeholders describe incoming SMS; they are not mandatory output keys or
event names.

## Body-template example

The form shows this example:

```json
{ "mobile": "{senderNumber}", "text": "{body}" }
```

The keys `mobile` and `text` belong to this configurable template, not a mandatory
request schema. Choose the keys, placeholders and their order in the template
to match the information your application needs.

For a template using all five placeholders and its output, read the
[simulator and request example guide](simulator.en.md).
