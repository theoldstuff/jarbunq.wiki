To activate the email processing features of the bunq Assistant, you'll need to define your own set of rules to act upon received messages.

### Sample rules on settings.private.json

```json
{
    "email": {
        "rules": [
            {
                "action": "amazon-de"
            },
            {
                "action": "lbb",
                "from": "my-custom-email@lbb.de"
            },
            {
                "action": "generic",
                "from": "noreply@n26.com",
                "subject": "Money out: successful",
                "toAlias": "account-alias@gmail.com",
                "amount": 12
            }
        ]
    }
}
```

The sample below has 2 rules: one for order confirmations from Amazon.de, and another for credit card bills from the LBB Amazon Credit Card. Please note that actions can have their own default rules. On the sample above, `amazon-de` will use only its default rules (defined directly on the [amazon-de](https://github.com/igoramadas/bunq-assistant/blob/master/src/email-actions/amazon.ts) file), but `lbb` is overriding the "from" field.

## Rule options

#### action (string)

The name of the javascript file on [/lib/email-actions](https://github.com/igoramadas/bunq-assistant/tree/master/lib/email-actions) that will process the email. Please note that if you're writing the action file in TypeScript, you'll use the [/src/email-actions](https://github.com/igoramadas/bunq-assistant/tree/master/src/email-actions) instead.

#### from (array, string)

A single email or array containing the sender emails that should trigger this rule.

#### subject (string)

Trigger the rule if the subject contains this specified string.

#### body (string)

Trigger the rule if the message body contains this specified string.

## Other settings

For more settings, check [here](https://github.com/igoramadas/bunq-assistant/wiki/Settings)...