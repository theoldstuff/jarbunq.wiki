You can easily integrate Jarbunq with other systems by using webhooks. The concept is quite simple: you define an URL to where data should be posted when a certain event happens, for instance a payment.

### Sample webhooks definition

```json
{
    "webhooks": {
        "bunq": {
            "makePayment": [
                {
                    "url": "https://my-other-server/payment/incoming"
                },
                {
                    "url": "https://my-home-automation/blink-lights",
                    "method": "GET"
                }
            ]
        },
        "strava": {
            "refreshTokens": [
                {
                    "url": "https://my-home-automation/blablabla",
                    "method": "GET"
                }
            ]
        }
    }
}
```

On the sample above we have a total of 3 webhooks defined:

- When `bunq.makePayment`, post the payment summary to https://<span></span>my-other-server/payment/incoming
- When `bunq.makePayment`, make a GET request to blink lights at home
- When `strava.refreshTokens`, make a GET request to do something (blablabla)
