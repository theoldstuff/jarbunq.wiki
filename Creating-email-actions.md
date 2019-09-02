The bunq Assistant comes with a few default email actions (Generic, Amazon.de and LBB). You can write your own custom email actions as well, by creating a module as a TypeScript file on [/src/email-actions](https://github.com/igoramadas/bunq-assistant/tree/master/src/email-actions), or Javascript file at [/lib/email-actions](https://github.com/igoramadas/bunq-assistant/tree/master/lib/email-actions).

The module must export an async function (or a Promise) expecting two parameters: `message` and `rule`. It can also have a `defaultRule` property defining its default [rules](https://github.com/igoramadas/bunq-assistant/wiki/Settings:-email-rules).

### Specifications

- Optional `defaultRule` property defining the default rules for the action
- Async function or a Promise
- Parameters: (message, rule)
    - message: the email message object
    - rule: the rule that triggered the action
- Returns true or false
- If returning false, should log the reason why it was skipped / cancelled
- No need to log exception if rejected, this is done already on the EmailAccount

### Sample my-custom-action.js

```javascript
import bunq = require("../bunq")
import logger = require("anyhow")
const settings = require("setmeup").settings

const EmailAction = async (message, rule) => {
    try {
        if (message.subject.indexOf("blablabla") > 0) {
            logger.warn("EmailAction.MyCustomAction", "Cancelled because subject has blablabla")
            return false
        }
        // do more things here...
        // create a payment...
        await bunq.makePayment(myPaymentOptions)

        // All good!
        return true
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

For real world samples please check the [/src/email-actions](https://github.com/igoramadas/bunq-assistant/tree/master/src/email-actions) folder.