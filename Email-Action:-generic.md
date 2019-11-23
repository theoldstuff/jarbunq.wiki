# generic

The `generic` email action can transfer an amount from one account to the other, depending on the rules. If no fixed amount is set, it will parse the email body for known strings (Order Total, Order Amount, Total Amount etc...) and try to figure out the total amount to be transferred.

The `generic` email action has no default options.

### Sample configuration

```json
{
    "action": "generic",
    "from": "my-friend@gmail.com",
    "subject": "Sharing the bunq pack",
    "toAlias": "my-account-alias@gmail.com",
    "amount": 15
}
```

On the sample above, whenever an email from "my-friend@gmail.com" with subject "Sharing the bunq pack" arrives, a fixed amount of 15 EUR will be sent from your mail account to your "my-account-alias@gmail.com" account.
