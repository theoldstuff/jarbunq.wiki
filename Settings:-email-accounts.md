If you want to use the email parsing features of Jarbunq, you'll need to add the details of your IMAP email accounts on the settings. You can add as many accounts as you want.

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

### Note on Gmail accounts

Please note that Google will disable accessing Gmail via non-secure methods from the 21st of February 2020 - and that includes IMAP using your account password or the old implementation of "app passwords".

I am planning to add support for Gmail again using IMAP + XOAuth in the future, but no timeline set yet. Another option is to simply forward the relevant emails to another inbox dedicated to Jarbunq and hosted by Outlook / Yahoo / etc.

## Other settings

For more settings, check [here](https://github.com/igoramadas/jarbunq/wiki/Settings)...
