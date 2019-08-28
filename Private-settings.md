The bunq Assistant uses the [SetMeUp](https://github.com/igoramadas/setmeup) module to handle its configuration, and you'll use the `settings.private.json` file to store all your custom settings for the service.

Some of these fields are optional, depending on which features you want to enable. For instance if you're not interested on the Strava mileage savings, simply leave the `strava.accessToken` undefined. If you don't set the SMTP details, then no email notifications will be sent.

| key | value |
| --- | ----- |
| **bunq.api.clientId** | The client ID of your bunq OAuth2 app |
| **bunq.api.clientSecret**  | The client secret of your bunq OAuth2 app |
| **bunq.api.key** | Your personal API key from bunq |
| bunq.api.cryptoKey | Your random 16 byte encryption hex key [(generate one)](https://www.allkeysgenerator.com/Random/Security-Encryption-Key-Generator.aspx) |
| email.from | The "from" address of emails sent by the server |
| email.to | The default destination address of emails sent, usually it is your own email |
| email.smtp.host | Hostname of the SMTP server, ie. smtp.gmail.com |
| email.smtp.port | Hostname of the SMTP server, ie. 465 |
| email.smtp.secure | Set true to use SSL, otherwise false, ie. true if using Gmail |
| email.smtp.auth.user | Username for the SMTP server, ie. your Gmail address |
| email.smtp.auth.password | Password for the SMTP server, ie. app password from Google |
| email.accounts.$accountID | Replace $accountID with an ID for this IMAP account |
| email.accounts..inboxName | Name of the inbox on the IMAP server, ie. Inbox |
| email.accounts..host | Hostname of the IMAP server, ie. imap.gmail.com |
| email.accounts..port | Port of the IMAP server, ie. 993 |
| email.accounts..user | Username for the IMAP server, ie. your Gmail address |
| email.accounts..password | Password for the IMAP server, ie. app password from Google |
| email.accounts..tls | Set true to use TLS, otherwise false, ie. true if using Gmail |
| rules[].action | Filename of an existing .ts action file under /src/email-actions |
| rules[].from | The "from" address that should trigger this rule |
| rules[].subject | Subject must contain this string to trigger this rule |
| strava.accessToken | Your personal access token for the Strava API |