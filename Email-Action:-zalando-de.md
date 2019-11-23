
# zalando-de

The `zalando-de` email action will parse incoming order confirmations from Zalando.de (in English), to be paid via invoice, and transfer the order amount from your main account to the "zalando" bunq account. It might also create a draft payment a few days later asking you to pay the invoie automatically, depending on your settings.

### Default configuration

```json
{
    "from": "info@service-mail.zalando.de",
    "subject": "Thanks for your order",
    "body": "pay for your order"
}
```

### Requirements

To use this feature, you'll need to define the target account for the Zalando invoice transfers on the `bunq.accounts.zalando` setting. For example if you create a bunq account "Zalando Invoices" and give it the alias "my-zalando-account@myemail.com", then it would look like this:

```json
{
    "bunq": {
        "accounts": {
            "zalando": "my-zalando-account@myemail.com"
        }
    }
}
```
**This action was not tested and probably won't work with Zalando on other countries, or Zalando.de set to German.**

### Additional options

By default Jarbunq will create a draft payment for Zalando invoices 12 days after the email is received. You can customize the amount of days to wait before automatically creating this draft payment by changing the value of `settings.zalando.autoScheduleDays`. If you wish to disable this feature, simply set `autoScheduleDays` to false or null.
