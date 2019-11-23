
# lbb

The `lbb` email action will parse incoming emails from the Amazon Credit Card issued by LBB, and check if your "amazon" bunq account has enough funds to pay the bill. It will top-up the account if needed.

### Default configuration

```json
{
    "from": "noreply@lbb.de",
    "subject": "Kreditkarten-Abrechnung online"
}
```

### Requirements

Just like the [amazon-de](https://github.com/igoramadas/jarbunq/wiki/Email-Action:-amazon-de) action, this also needs you to define the `bunq.accounts.amazon` setting.
