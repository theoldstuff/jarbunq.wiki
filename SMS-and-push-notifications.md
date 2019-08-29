By default the bunq Assistant will only send notifications via emails (if you have configured the SMTP settings). If you wish to send push notifications, or via SMS, you can easily write your own custom module that will listen to email notification events.

Custom code can be easily integrated via the `plugins.ts` file on the /src folder. If it does not exist, you can create one.

### Sample plugins.ts for SMS notifications

```javascript
export = () => {
    const logger = require("anyhow")
    const notifications = require("./notifications")
    const settings = require("setmeup").settings

    const toSMS = (message) => {
        let smsNumber = settings.sms.number // your custom phone number
        // Put some code here that will connect to your SMS API and send the notification
    }
    
    notifications.on("toEmail", toSMS)
}
```