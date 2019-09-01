If you want to use the automated transfers of funds from your main account to a dedicated Amazon Credit Card account, you'll need to add the email account(s) used on your Amazon purchases.

### Sample account on settings.private.json

```json
{
    "email": {
        "accounts": {
            "personal": {
                "inboxName": "Inbox",
                "host": "imap.gmail.com",
                "port": 993,
                "user": "myname@gmail.com",
                "password": "abc-123-456",
                "tls": true
            }
        },
    }
}
```

On the sample above, `personal` is the ID of the email account, and it can be any value ASCII string. The host, port and general server settings are for Gmail. And you set your username (usually your email address) and password (or app password, if using 2FA).