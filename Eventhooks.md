You can easily extend and integrate Jarbunq with other systems by using eventhooks. The concept is quite simple: you listen to events triggered on Jarbunq, and execute actions based on event filters.

### Sample eventhooks definition

```json
{
    "eventhooks": {
        "Bunq.callback": [
        {
            "data": {
                "eventType": "payment_received",
                "description": "Rent ABC",
                "amount": ["<", 500]
            },
            "actions": [{
                "payment": {
                    "fromAlias": "my-main-account@myemail.com",
                    "toAlias": "NL01234567890RENT",
                    "toName": "John Doe",
                    "description": "Forward rent",
                    "amount": "@@amount"
                },
                "email": {
                    "to": "my-rent-tracking@myemail.com",
                    "subject": "Payment received",
                    "message": "@@"
                }
            }]
        },
        {
            "data": {
                "eventType": "payment_created",
                "amount": [">=", 1000]
            },
            "actions": [{
                "push": {
                    "subject": "Large payment made: ${amount}",
                    "message": "A payment of ${amount} ${currency} was made to ${counterparty}!"
                }
            }]
        }],
        "Strava.refreshToken": {
            "actions": {
                "url": "https://my-home-automation/strava-is-working"
            }
        }
    }
}
```

On the sample above:

- **Bunq.callback**:  each payment received on any account, being less than 500 EUR, containing "Rent ABC" on the description, will trigger another payment of the same amount with description "Forward rent" to the account "NL01234567890RENT", and send an email to "my-rent-tracking@myemail.com" with the full notification data on the message body.
- **Bunq.callback**: each payment created with the amount of 1000 EUR or higher, will trigger an email to the default user's email with the subject "Large payent made" and a summary of the payment as the message body.
- **Strava.refreshToken**: each time a new token is fetched from Strava, it will post the full token detais to the URL "https://my-home-automation/strava-is-working".

## Defining eventhooks

Each eventhook must contain 2 properties: `data` and `actions`.

### data

Data filters, contains key / pairs to filter specific event data. The filter value can be either a primitive value (string, number, boolean...) or an array with 2 indexes: first the condition, and second the actual value. If you set as a primitive value, then it will assume the default `has` condition and compare as string.

#### Conditions

- **has** Must contain the specified value (case insensitive)
- **eq** Equals to, can also be set as "="
- **neq** Not equals to, can also be set as "!="
- **lt** Less than, can also be set as "<"
- **lte** Less than or equal, can also be set as "<="
- **gt** Greater than, can also be set as ">"
- **gte** Greater than or equal, can also be set as ">="

Please note that `has` will do a case insensitive match, while `eq` and `neq` are case sensitive. This is important as some fields from bunq might come uppercased (callback category, for example).

### actions

Object or array of objects defining the actions to be executed. Each action has its own set of properties, which are detailed further down this page. You can also pass values from the event data to the action, by prefixing the field name with a double `@@`. And to pass the full object from the event to the action, simply set a field to `@@`. You can also use TypeScript style string templates, using `${property}` tags to be replaced with values from the event's data.

Available actions:

- **payment** Make a payment
- **url** Make a REST call (webhook)
- **email** Send an email
- **push** Send a push notification

Some examples for a payment notification (callback) received from bunq:

```json
{
    "actions": {
        "payment": {
            "amount": "@@amount",
            "description": "@@description"
        },
        "url": {
            "uri": "https://some.endpoint.com/hello",
            "body": "@@"
        },
        "email": {
            "subject": "Callback from bunq",
            "message": "Payment of ${amount}: ${description}"
        },
        "push": {
            "subject": "${amount} ${currency} received",
            "message": "@@"
        }
    }
}
```

## Events

Below you'll find a list of events triggered by Jarbunq that you can listen to and trigger actions.

### Bunq.callback

When Jarbunq receives a notification from bunq, mostly for payments and card transactions. Expects a [BunqCallback](https://jarbunq.devv.com/interfaces/_types_.bunqcallback.html) object.

```json
{
    "category": "string",
    "description": "string",
    "dateCreated": "date",
    "dateUpdated": "date, usually right after the dateCreated",
    "counterparty": "string, name or IBAN",
    "amount": "number",
    "currency": "string",
    "originalAmount": "number",
    "originalCurrency": "string",
    "feeAmount": "number",
    "feeCurrency": "string",
    "eventType": "string",
    "accountId": "number, the monetary account ID",
    "cardId": "number, the user card ID (not the credit card number!)",
    "cardType": "string, type of card (MAESTRO, MASTERCARD, MASTERCARD_VIRTUAL etc)",
    "cardLabel": "string, label or description assigned to the card",
    "clearingStatus": "string, payment clearing status",
    "location": "string, city or location details"
}
```

### Bunq.makePayment

When Jarbunq makes a payment. Expects a [PaymentOptions](https://jarbunq.devv.com/interfaces/_types_.paymentoptions.html) object.

```json
{
    "fromAlias": "string or number, source account, defaults to main account",
    "toAlias": "string or number, target account",
    "toName": "string, mandatory if sending to IBAN",
    "description": "string",
    "amount": "number",
    "currency": "string, defaults to EUR",
    "draft": "boolean, defaults to value of global settings",
    "notes": "string or string[]"
}
```

### Bunq.getAccounts

When Jarbunq refreshes the list of user accounts.

### Bunq.setupCallbacks

When Jarbunq registers the callback URLs (notification filters) at bunq.

### Notifications.send

When a notification is sent from Jarbunq to the user. Please note that this is a wrapper for email and push notifications, sending to one or another depending on settings. So it will also trigger a `toEmail` or `toPush`.

### Notifications.toEmail

When an email is sent from Jarbunq to the user. Expects an [EmailNotificationOptions](https://jarbunq.devv.com/interfaces/_types_.emailnotificationoptions.html) object.

### Notifications.toPush

When a push notification is sent from Jarbunq to the user. Expects a [PushNotificationOptions](https://jarbunq.devv.com/interfaces/_types_.pushnotificationoptions.html) object.

### EmailAccount.start

When a registered email account starts up.

### EmailAccount.stop

When a registered email account stops.

### EmailAccount.processEmail

When new, relevant email arrives on a registered account.

### EmailManager.start

When the Email Manager starts up.

### EmailManager.stop

When the Email Manager stops.

### EmailManager.sendWeeklyReport

When the weekly report email is sent to the user.

### Strava.refreshToken

When Strava access tokens are refreshed.

### Strava.payForActivities

When a payment is made for Strava activities.

## Actions

### payment

Makes a payment to the specified counterparty. To use this action in conjuction to `Bunq.callbacks`, you **must** deefine data filters for the incoming callbacks.

```json
{
    "fromAlias": "string or number, source account, defaults to main account",
    "toAlias": "string or number, target account",
    "toName": "string, mandatory if sending to IBAN",
    "description": "string",
    "amount": "number",
    "currency": "string, defaults to EUR",
    "draft": "boolean, defaults to value of global settings",
    "notes": "string or string[]"
}
```

List of all available options at https://jarbunq.devv.com/interfaces/_types_.paymentoptions.html

### url

Calls the specified URL. If you define it as a simple string, it will POST the data passed on the event to the specified URL. Or you can set the full options, according to the `request` module.

```json
{
    "uri": "string, full URL to the endpoint including https://",
    "method": "defaults to POST",
    "json": "boolean, defaults to true"
}
```

List of all available options at https://www.npmjs.com/package/request#requestoptions-callback

### email

Sends an email.

```json
{
    "subject": "string",
    "message": "string",
    "from": "string, defaults to user's email",
    "to": "string, target email"
}
```

List of all available options at https://jarbunq.devv.com/interfaces/_types_.emailnotificationoptions.html

### push

Sends a push notification.

```json
{
    "subject": "string",
    "message": "string"
}
```

List of all available options at https://jarbunq.devv.com/interfaces/_types_.pushnotificationoptions.html

## Avoiding cascading events

Consider the following eventhook example to trigger a payment:

```json
{
    "eventhooks": {
        "Bunq.callback": {
            "data": {
                "eventType": "payment_received",
                "description": "Rent"
            },
            "actions": {
                "payment": {
                    "toAlias": "my-rent-alias@email.com",
                    "description": "@@description",
                    "amount": "@@amount"
                }
            }
        }
    }
}
```

On the sample above, all payments to any of your accounts with the description containing "Rent" will trigger another payment to your "my-rent-alias@email.com" account, passing the same amount and description. But this will retrigger the event, as we're passing the same description received on the original payment.

Jarbunq has some safety measures in place to avoid duplicate payments by default, but depending on how you have crafted your eventhooks these payments might not be identified as duplicate, and this could cause troubles. On the sample above, it would retrigger the payment only once, and then it would fail with a duplicate payment message, but you would still have 1 undesired payment. To fix this, you could add more fields on the data filter, for instance "accountId" = 0123445.

Another common sample of (not really cascading) duplicates is regarding payment notifications. If you have `notification.events.paymentSuccess` set to true, you'll get push notifications for all sucessful payments made via Jarbunq. So if you have an eventhook with a `push` action, you'll end up receiving 2 notifications for the same payment, even thou their contents might be different.

To sum up, you must be careful when setting up eventhooks filters to avoid cascading / looping events.
