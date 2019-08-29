The bunq Assistant comes with a few default email actions (Amazon and LBB). You can write your own custom email actions as well, by creating a module as a TypeScript file on [/src/email-actions](https://github.com/igoramadas/bunq-assistant/tree/master/src/email-actions), or directly a Javascript file at `/lib/email-actions`.

The module must export an async function (or a Promise) with a single `message` parameter. You'll probably want to require some basic features as well like the bunq module, the logger and settings from SetMeUp, like the sample `my-custom-stuff.js` action below:

```javascript
import bunq = require("../bunq")
const logger = require("anyhow")
const settings = require("setmeup").settings

export = async (message) => {
    logger.info("EmailAction.MyCustomStuff", message.subject)
    try {
        /// do things here...
    } catch (ex) {
        logger.error("EmailAction.MyCustomStuff", ex)
    }
}
```