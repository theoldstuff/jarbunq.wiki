Before you proceed with the actual setup of the bunq Assistant itself, you should prepare your bunq account with some basic OAuth 2 settings.

### OAuth2 credentials

1. Go to the Profile tab, then open Security & Settings [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/profile-security.png)
2. Now go to the Developers section [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/security-developers.png)
3. Now go to the OAuth section [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/oauth-apikeys.png)
4. On the OAuth section, add "https://<span></span>bunq.local:8833/auth/callback" as a redirect URL and confirm [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/oauth-settings.png)
    1. If you wish to host the service on the cloud, you'll also need to add the redirect URL pointing to the 
       cloud instance by changing the hostname and port but keeping the /auth/callback path
5. Once you have added the redirect URL, tap on "SHOW CLIENT DETAILS" and copy the client details to the clipboard, or share to yourself via a secure channel (email, personal Google Keep, etc)
6. Now open the `settings.private.json` and edit the fields bunq > api > "clientId" and "clientSecret", pasting the values copied from the client details on the previous step
    1. If you don't have this file yet on the application root, simply make a copy of 
       `settings.private.json.sample` and rename it

### API key

1. Now back to the bunq app, go again to Security & Settings > Developers, and open the API keys [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/oauth-apikeys.png)
2. Tap on "ADD API KEY" [(screenshot)](https://github.com/igoramadas/bunq-assistant/blob/master/docs/screenshots/apikeys-add.png)
3. Then tap "PROCEED" after reading the warning (understand the risks!) [(screenshot)](https://github.com/igoramadas/bunq-assistant/blob/master/docs/screenshots/apikey-warning.png)
4. Now tap the "Reveal API key" option, and copy it to the clipboard on your phone or share to yourself via a secure channel [(screenshot)](https://github.com/igoramadas/bunq-assistant/blob/master/docs/screenshots/apikey-details.png)
5. Reopen the `settings.private.json` and edit the field bunq > api > "key", pasting the API key copied from the previous step

Please note that after you have created the API key, you have only 3 hours to get the rest of the setup ready. So if you quit the process in the middle, you might have to return and do the API key step once again.

Now you can follow to the [Private settings](https://github.com/igoramadas/bunq-assistant/wiki/Private-settings)...