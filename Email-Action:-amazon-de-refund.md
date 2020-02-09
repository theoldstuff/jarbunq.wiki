
# amazon-de-refund

The `amazon-de-refund` email action will parse incoming order refunds from Amazon.de (in English), and ask to transfer the refund amount from the "amazon" account to your main account, as a draft payment. By default refunds will be processed 8 days after the email is received, you can change this value on `settings.amazon.refundDays` or set to 0 to process refunds straight away.

### Default configuration

```json
{
    "from": "rueckgabe@amazon.de",
    "subject": "Your refund",
    "body": "complete"
}
```

### Requirements

Just like the [amazon-de](https://github.com/igoramadas/jarbunq/wiki/Email-Action:-amazon-de) action, this also needs you to define the `bunq.accounts.amazon` setting.

**This action was not tested and probably won't work with Amazon on other countries, or Amazon.de set to German.**
