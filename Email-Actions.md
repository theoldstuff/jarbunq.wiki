Jarbunq can connect to your [email accounts](https://github.com/igoramadas/jarbunq/wiki/Settings:-email-accounts), process incoming messages and trigger actions based on your predefined [rules](https://github.com/igoramadas/jarbunq/wiki/Settings:-email-rules).

It comes with a few default email actions (Generic, Amazon.de, LBB and Zalando), and you can also create your own. Some actions might have no default rules (generic for example). Others will have some defaults (amazon-de and lbb). But you can always override the default rules by adding your own.

### generic

The `generic` action can transfer an amount from one account to the other, depending on the rules. If no fixed amount is set, it will parse the email body for known strings (Order Total, Order Amount, Total Amount etc...) and try to figure out the total amount to be transferred.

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

### amazon-de

The `amazon-de` action will parse incoming order confirmations from Amazon.de (in English), and transfer the order amount from your main account to the "amazon" bunq account.

```json
{
    "action": "amazon-de"
    // default from: "bestellbestaetigung@amazon.de"
    // default subject: "Amazon.de order"
}
```

To use this feature, you'll need to define the target account for the Amazon transfers on the `bunq.accounts.amazon` setting. For example if you create a bunq account "Amazon Card" and give it the alias "my-amazon-account@myemail.com", then it would look like this:

```json
{
    "bunq": {
        "accounts": {
            "amazon": "my-amazon-account@myemail.com"
        }
    }
}
```

You can also set a payment multiplier to transfer more than the actual order amount, by setting the `settings.amazon.paymentMultiplier` value. For example, to add 0.5% on top of order amounts, set it to 1.001.

### amazon-de-refund

The `amazon-de-refund` action will parse incoming order refunds from Amazon.de (in English), and ask to transfer the refund amount from the "amazon" account to your main account, as a draft payment.

```json
{
    "action": "amazon-de-refund"
    // default from: "rueckgabe@amazon.de"
    // default subject: "Your refund"
    // default body: "complete"
}
```

Just like the `amazon-de` action, this also needs you to define the `bunq.accounts.amazon` setting.

### lbb

The `lbb` action will parse incoming emails from the Amazon Credit Card issued by LBB, and check if your Amazon bunq account has enough funds to pay the bill and transfer the difference (if needed).

```json
{
    "action": "lbb"
    // default from: "noreply@lbb.de"
    // default subject: "Kreditkarten-Abrechnung online"
}
```

It also needs the `bunq.accounts.amazon` setting, just like the "amazon-de" and "amazon-de-refund" actions above.

### zalando-de

The `zalando-de` action will parse incoming order confirmations from Zalando.de (in English), to be paid via invoice, and transfer the order amount from your main account to the "zalando" bunq account.

```json
{
    "action": "zalando-de"
    // default from: "info@service-mail.zalando.de"
    // default subject: "Thanks for your order"
    // default body: "pay for your order"
}
```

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

## Marking email as read

By default Jarbunq will mark processed emails as read on your inbox. If you with to keep processed emails as unread / unseen, please set `settings.email.markAsRead` to false on your settings.private.json file:

```json
{
    "email": {
        "markAsRead": false
    }
}
```

## Creating custom email actions

You can write your own custom email actions as well, by creating a module as a TypeScript file on [/src/email-actions](https://github.com/igoramadas/jarbunq/tree/master/src/email-actions), or Javascript file at [/lib/email-actions](https://github.com/igoramadas/jarbunq/tree/master/lib/email-actions).

The module must export an async function (or a Promise) expecting two parameters: `message` and `rule`. It can also have a `defaultRule` property defining its default [rules](https://github.com/igoramadas/jarbunq/wiki/Settings:-email-rules).

#### Specifications

- Optional `defaultRule` property defining the default rules for the action
- Async function or a Promise
- Parameters: (message, rule)
    - message: the email message object
    - rule: the rule that triggered the action
- Returns a PaymentOptions object if the result should be a payment
- Returns null if no payment should be done (or was done inside the action itself)
- Returns an object {error: message} if there was an error
- No need to log exception if rejected, this is done already on the EmailAccount class

#### Sample my-custom-action.js

```javascript
import bunq = require("../bunq")
import logger = require("anyhow")
const settings = require("setmeup").settings

const EmailAction = async (message, rule) => {
    try {
        if (message.subject.indexOf("blablabla") > 0) {
            return {error: "Cancelled because subject has blablabla"}
        }

        if (message.subject.indexOf("skip") > 0) {
            return null
        }

        const amount = getAmountFromEmail()

        // Define some payment options...
        const myPaymentOptions = {
            toAlias: settings.bunq.accounts.myAccount,
            amount: amount /// etc etc
        }

        // Return the payment options.
        return myPaymentOptions

        // You could also do the payment here and return a string with the results.
        // const payment = bunq.makePayment(myPaymentOptions)
        // return `Payment ${payment.id} was processed!`
    } catch (ex) {
        // No need to log the error, as it will be logged
        // automatically by the EmailAccount class.
        throw ex
    }
}

// Default rule is optional.
EmailAction.defaultRule = {
    from: "my-custom-sender@outlook.com",
    subject: "Hello there"
}

export = EmailAction
```

The sample above will check first if subject has "blablabla", and if so, return an object with an error message. If subject has "skip", it will simply stop and return null (meaning no action needed). Otherwise it returns a `PaymentOptions` object that will be processed. It could also do the payment inside the action script, and return the result message as a string.

For real world samples please check the [/src/email-actions](https://github.com/igoramadas/jarbunq/tree/master/src/email-actions) folder.
