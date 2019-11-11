You can easily integrate Jarbunq with other systems by using eventhooks. The concept is quite simple: you listen to events triggered on Jarbunq, and execute actions based on event filters.

### Sample eventhooks definition

```json
{
    "eventhooks": {
        "Bunq.callback": [{
            "data": {
                "eventType": "payment_received",
                "description": "Rent ABC"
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
                    "to": "myfriend@myemail.com",
                    "subject": "Payment received",
                    "message": "@@"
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

Each eventhook must contain 2 properties: `data` and `actions`.

#### data

The data contains key / pairs to filter specific event data. The filter can be a partial match, so for instance when receiving a `bunq.callback` with description "Rent from John Doe", setting `description` to "Rent from" or "John Doe" will both work. Comparison is case insensitive.

#### actions

Object or array of objects defining the actions to be executed. Each action has its own set of properties, which are detailed further down this page. You can also pass values from the event data to the action, by prefixing the field name with a double @@. And to pass the full object from the event to the action, simply set a field to "@@". Some examples for a payment notification from bunq:

```json
{
    "actions": {
        // Forward payment with same amount and description to another account...
        "payment": {
            "amount": "@@amount",
            "description": "@@description"
        },
        // Send full notification body via email...
        "email": {

            "message": "@@"
        },
        // Post full notification body to another endpoint...
        "url": {
            "uri": "https://some.endpoint.com/hello",
            "body": "@@"
        }
    }
}
```

## Events

Below you'll find a list of events triggered by Jarbunq.

#### Bunq.callback

When Jarbunq receives a notification from bunq, mostly for payments.

```json
{
    "category": "string",
    "description": "string",
    "date": "date",
    "amount": "number",
    "currency": "string",
    "originalAmount": "number",
    "originalCurrency": "string",
    "eventType": "string",
    "accountId": "number",
    "city": "string"
}
```

#### Bunq.makePayment

When Jarbunq makes a payment.

#### Bunq.getAccounts

When Jarbunq refreshes the list of user accounts.

#### Bunq.setupCallbacks

When Jarbunq registers the callback URLs (notification filters) at bunq.

#### Notifications.send

When a notification is sent from Jarbunq to the user.

#### Notifications.toEmail

When an email is sent from Jarbunq to the user.

#### EmailAccount.start

When a registered email account starts up.

#### EmailAccount.stop

When a registered email account stops.

#### EmailAccount.processEmail

When new, relevant email arrives on a registered account.

#### EmailManager.start

When the Email Manager starts up.

#### EmailManager.stop

When the Email Manager stops.

#### EmailManager.sendWeeklyReport

When the weekly report email is sent to the user.

#### Strava.refreshToken

When Strava access tokens are refreshed.

#### Strava.payForActivities

When a payment is made for Strava activities.

## Actions

#### payment

Makes a payment to the specified counterparty.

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

#### url

Calls the specified URL. If you define it as a simple string, it will POST the data passed on the event to the specified URL. Or you can set the full options, according to the `request` module.

```json
{
    "uri": "string, full URL to the endpoint including https://",
    "method": "defaults to POST",
    "json": "boolean, defaults to true"
}
```

List of all available options at https://www.npmjs.com/package/request#requestoptions-callback

#### email

List of all available options at https://jarbunq.devv.com/interfaces/_types_.emailnotificationoptions.html

```json
{
    "subject": "string",
    "message": "string",
    "from": "string, defaults to user's email",
    "to": "string, target email"
}
```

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

To sum up, you must be careful when setting up eventhooks filters to avoid cascading / looping events.
