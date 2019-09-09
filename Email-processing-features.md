Jarbunq can connect to your [email accounts](https://github.com/igoramadas/jarbunq/wiki/Settings:-email-accounts), process incoming messages and trigger actions based on your pre defined [rules](https://github.com/igoramadas/jarbunq/wiki/Settings:-email-rules).

At the moment there are 3 available actions:

### generic

The `generic` action can transfer a fixed amount from one account to the other, depending on the rule options.

```json
{
    "action": "generic",
    "from": "my-friend@gmail.com",
    "subject": "Sharing the bunq pack",
    "toAlias": "my-account-alias@gmail.com",
    "amount": 15
}
```

### amazon-de

The `amazon-de` action will parse incoming order confirmations from Amazon.de, and transfer the order amount from your main account to the amazon bunq account.

To use this feature, you'll need to define the target account for the Amazon transfers on the `bunq.accounts.amazon` setting. For example if you create a bune account "Amazon Card" and give it the alias "my-amazon-account@myemail.com", then it would look like this:

```json
{
    "bunq": {
        "accounts": {
            "amazon": "my-amazon-account@myemail.com"
        }
    }
}
```

### lbb

The `lbb` action will parse incoming emails from the Amazon Credit Card issued by LBB, and check if your amazon bunq account has enough funds to pay the bill. If not enough funds, it will transfer the difference.

It also needs the `bunq.accounts.amazon` setting, just like the "amazon-de" action above.
