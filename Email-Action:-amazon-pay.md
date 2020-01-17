
# amazon-pay

The `amazon-pay` email action will parse incoming payment confirmations made via Amazon Pay, and transfer the payment amount from your main account to the "amazon" bunq account. It assumes that all your Amazon Pay payments are done using your Amazon LBB Credit Card.

### Default configuration

```json
{
    "from": "no-reply@amazon.com",
    "subject": "Your payment to",
    "body": "We have processed"
}
```

### Requirements

To use this feature, you'll need to define the target account for the Amazon transfers on the `bunq.accounts.amazon` setting. For example if you create a bunq account "Amazon Card" and give it the alias "my-amazon-account@myemail.com", then it would look like this on your settings.private.json file:

```json
{
    "bunq": {
        "accounts": {
            "amazon": "my-amazon-account@myemail.com"
        }
    }
}
```

**This action was only tested and will only work when you have set your Amazon Pay language preference to English.**
