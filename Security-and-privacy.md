Jarbunq deals with real money. Security and privacy comes first, everything else second. Here you can find what the service does regarding security, and what **you** can do to guarantee that information and credentials won't leak elsewhere, specially if you're running it on the cloud.

## Privacy

Jarbunq keeps its data to itself. It does not share any information with any 3rd party whatsoever, and never will. No hidden pings, no hidden analytics. The source code is fully open if you want to make sure :-)

## Access control

At the moment Jarbunq has a very basic access control mechanism based on the client IP address and a single user/password combination. It's highly recommended that you do the access control on a layer before hitting Jarbunq, for example on your home router firewall or your load balancer IP filter on the cloud.

By default any IP is allowed to connect to the web interface. If you wish to restrict to certain IP addresses, you can do it so by changing the `settings.routes.ipWhitelist.global`. You can also (and should!) protect access with a username and password, set on `settings.app.auth.password`.

For example to allow connections only from some local clients and authention expecting a "myuser" username and "my-secure-key" password:

```json
{
    "app": {

        "auth": {
            "user": "myuser",
            "password" : "my-secure-key"
        }
    },
    "routes":{
        "ipWhitelist": {
            "global": ["192.168.0.3", "192.168.0.7"]
        }
    }
}
```

## The settings.private.json file

Treat this file carefully! By default your private settings are defined and stored as plain text. This is mostly fine if you own the server and the service is running in its own sandbox (a dedicated VM, for instance). Ideally only you and the OS user you're using to run the service should have read permissions to the folder where Jarbunq is running.

If you wish to have the settings encrypted, you can do it by using the Jarbunq CLI via make:

    $ make encrypt

Or directly `$ ./jarbuncli.js encrypt`, if you don't have make. This will encrypt the `settings.private.json` file. The encryption key can be set on the `$SMU_CRYPTO_KEY` environment variable. If no key is set, it will generate one based on the machine ID. *Please note that the machine ID will change if the hardware is upgraded!*

Whenever you need to add or change new settings, you can simply update the file and call `$ make encrypt` again. Whatever is already encrypted stays untouched, whatever is plain text will get encrypted.

To decrypt the file you can use:

    $ make decrypt

Or simply `$ ./jarbuncli.js decrypt`.

For more info about the settings (de)encryption please check the [SetMeUp docs](https://github.com/igoramadas/setmeup).

## The jarbunq.db database

Jarbunq stores all its data on the `jarbunq.db` file. It's encrypted by default.

The [library](https://github.com/bunqCommunity/bunqJSClient) used to communicate with the bunq API stores some of its session data on the database file. Emails processed, payments and callbacks are also stored there. None of these data can be used elsewhere to log and act on your bunq accounts. They are purely to keep track of what has been done by the Jarbunq. Strava tokens are also stored (if you have enabled the feature).

We highly recommend changing the default encryption key on your `settings.private.json` file. You can also pass it via the `$SMU_CRYPTO_KEY`. The default cipher `aes-256-ctr` should be pretty safe.

## Certificates for bunq.local

You can easily generate the certificates needed to access the default `bunq.local` endpoint on development:

    $ make certificate

The command above will create the "bunq.local.key" and "bunq.local.crt" files.

On production it's recommended that you issue your own certificates, or even better - use a reverse proxy or load balancer integrated with Let's Encrypt, like [caddy](https://caddyserver.com).

## The importance of 2FA

It's highly recommended that you use 2FA on your internet accounts. This is already enforced on bunq (via fingerprint + hand scanning or passphrase). But it's still possible to use email accounts (Gmail, Yahoo, Outlook etc) without 2FA enabled, and this is bad.

Once you enable 2FA, you'll have to generate an `app password` that will be used by Jarbunq to connect to your IMAP email accounts. For more info about app passwords:

- [Yahoo](https://help.yahoo.com/kb/SLN15241.html)
- [Outlook](https://support.microsoft.com/en-gb/help/12409/microsoft-account-app-passwords-and-two-step-verification)

Please note that Google has now deprecated app passwords for IMAP.
