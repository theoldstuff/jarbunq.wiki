The bunq Assistant deals with real money. Security and privacy comes first, everything else second. Here you can find what the service does regarding security, and what **you** can do to guarantee that information and credentials won't leak elsewhere, specially if you're running it on the cloud.

### Privacy

The bunq Assistant keeps all its data to itself. It does not share any information with any 3rd party whatsoever, and never will. You can obviously check the source code to make sure - it's all open :-)

### The database.json file

The [library](https://github.com/bunqCommunity/bunqJSClient) used to communicate with the bunq API stores some of its session data on the `database.json` file. Emails processed and payments made are also stored on the `database.json`, as plain text. None of the information stored on the database can be used elsewhere to log and act on your bunq accounts.

### The settings.private.json file

Treat this file carefully! By default your private settings are defined and stored as plain text. This is mostly fine if you own the server and the service is running in a sandbox / protected environment. Ideally only you and the OS user you're using to run the service should have read permissions.

If you wish to have the settings encrypted, you can do it by using the bunq Assistant CLI:

    $ ./bacli.js encrypt

This will encrypt the `settings.private.json` file. The encryption key can be set on the `$SETMEUP_CRYPTO_KEY` environment variable. If no key is set, it will generate one based on the machine ID. Please note that the machine ID can change if the hardware has changed (boards, RAM etc)!

Whenever you need to add or change new settings, you can simply update the file and call `$ bacli.js encrypt` again. Whatever is already encrypted stays untouched, whatever is plain text will get encrypted.

To decrypt the file you can use

    $ ./bacli.js decrypt

For more information about the settings encryption and decryption, please check the [SetMeUp docs](https://github.com/igoramadas/setmeup).

### Logging

General information, warning and error messages are logged to the console by default.