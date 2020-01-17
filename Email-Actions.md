Jarbunq can connect to your [email accounts](https://github.com/igoramadas/jarbunq/wiki/Settings:-email-accounts), process incoming messages and trigger actions based on your predefined [rules](https://github.com/igoramadas/jarbunq/wiki/Settings:-email-rules).

It comes with a few default email actions and you can also create your own. Some actions might have no default rules (generic for example). Others will have some defaults (amazon-de and lbb). But you can always override the default rules by adding your own.

## Default actions

- **[amazon-de](https://github.com/igoramadas/jarbunq/wiki/Email-Action:-amazon-de)** Order confirmations from Amazon.de
- **[amazon-de-refund](https://github.com/igoramadas/jarbunq/wiki/Email-Action:-amazon-de-refund)** Order refunds from Amazon.de
- **[amazon-pay](https://github.com/igoramadas/jarbunq/wiki/Email-Action:-amazon-pay)** Payment confirmations from Amazon Pay
- **[lbb](https://github.com/igoramadas/jarbunq/wiki/Email-Action:-lbb)** Bill email notifications from LBB (Amazon's Credit Card provider)
- **[zalando-de](https://github.com/igoramadas/jarbunq/wiki/Email-Action:-zalando-de)** Order confirmations from Zalando.de to be paid via invoice
- **[generic](https://github.com/igoramadas/jarbunq/wiki/Email-Action:-generic)** Generic email action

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
