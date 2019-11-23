
# amazon-de

The `amazon-de` email action will parse incoming order confirmations from Amazon.de (in English), and transfer the order amount from your main account to the "amazon" bunq account.

### Default configuration

```json
{
    "from": "bestellbestaetigung@amazon.de",
    "subject": "Amazon.de order"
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

**This action was not tested and probably won't work with Amazon on other countries, or Amazon.de set to German.**

### Additional options

You can also set a payment multiplier to transfer more than the actual order amount, by setting the `settings.amazon.paymentMultiplier` value. For example, to add 1% on top of order amounts, set it to 1.01. This is useful if you don't usually pay the full amount of the credit card invoice and want to spare the added interest beforehand.
