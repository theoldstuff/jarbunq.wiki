To activate the email processing features of the bunq Assistant, you'll need to define your own set of rules to act upon received messages.

### Sample rules on settings.private.json

```json
{
    "email": {
        "rules": [
            {
                "action": "amazon-de",
                "from": "bestellbestaetigung@amazon.de",
                "subject": "Amazon.de order"
            },
            {
                "action": "lbb",
                "from": "noreply@lbb.de",
                "subject": "Kreditkarten-Abrechnung online"
            }
        ]
    }
}
```

The sample below has 2 rules: one for order confirmations from Amazon.de, and another for credit card bills from the LBB Amazon Credit Card.

## Rule options

#### action (string)

The name of the javascript file on [/lib/email-actions](https://github.com/igoramadas/bunq-assistant/tree/master/lib/email-actions) that will process the email. Please note that if you're writing the action file in TypeScript, you'll use the [/src/email-actions](https://github.com/igoramadas/bunq-assistant/tree/master/src/email-actions) instead.

#### from (array, string)

A single email or array containing the sender emails that should trigger this rule.

#### subject (string)

Trigger the rule if the subject contains this specified string.

#### body (string)

Trigger the rule if the message body contains this specified string.