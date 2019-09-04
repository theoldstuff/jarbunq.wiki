The bunq Assistant deals with real money. Security and privacy comes first, everything else second. Here you can find what the service does regarding security, and what **you** can do to guarantee that information and credentials won't leak elsewhere, specially if you're running it on the cloud.

### Privacy

The bunq Assistant keeps its data to itself. It does not share any information with any 3rd party whatsoever, and never will. The source code is fully open if you want to make sure :-)

### The settings.private.json file

Treat this file carefully! By default your private settings are defined and stored as plain text. This is mostly fine if you own the server and the service is running in a sandbox / protected environment. Ideally only you and the OS user you're using to run the service should have read permissions.

If you wish to have the settings encrypted, you can do it by using the bunq Assistant CLI via make:

    $ make encrypt

Or directly `$ ./bacli.js encrypt`, if you don't have make. This will encrypt the `settings.private.json` file. The encryption key can be set on the `$SETMEUP_CRYPTO_KEY` environment variable. If no key is set, it will generate one based on the machine ID. *Please note that the machine ID will change if the hardware is upgraded!*

Whenever you need to add or change new settings, you can simply update the file and call `$ make encrypt` again. Whatever is already encrypted stays untouched, whatever is plain text will get encrypted.

To decrypt the file you can use:

    $ make decrypt

Or simply `$ ./bacli.js decrypt`.

For more info about the settings (de)encryption please check the [SetMeUp docs](https://github.com/igoramadas/setmeup).

### Database encryption

The bunq Assistant stores all its data on the `bunq-assistant.db` file.

The [library](https://github.com/bunqCommunity/bunqJSClient) used to communicate with the bunq API stores some of its session data on the database file. Emails processed and payments made are also stored there. None of these data can be used elsewhere to log and act on your bunq accounts. They are purely to keep track of what has been done by the bunq Assistant. Strava tokens are also stored, and this is the main reason why the database encryption is enabled by default.

We highly recommend changing the default encryption key on your `settings.private.json` file. You can also pass it via the `$SMU_CRYPTO_KEY`. The default cipher `aes-256-ctr` should be pretty safe.

### Logging

General information, warning and error messages are logged to the console by default. If you wish to log elsewhere, please check the [Anyhow docs](https://github.com/igoramadas/anyhow).

### The importance of 2FA

It's highly recommended that you use 2FA on your internet accounts. This is already enforced on bunq (via fingerprint + hand scanning or passphrase). But it's still possible to use your email (Gmail, Yahoo, Outlook etc) without 2FA enabled. Once you enable 2FA, you'll have to generate an `app password` that will be used by bunq Assistant to connect to your IMAP email accounts. For more info about app passwords:

- [Gmail](https://support.google.com/accounts/answer/185833)
- [Yahoo](https://help.yahoo.com/kb/SLN15241.html)
- [Outlook](https://support.microsoft.com/en-gb/help/12409/microsoft-account-app-passwords-and-two-step-verification)