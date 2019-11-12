This is a step-by-step guide on how to get your bunq OAuth2 credentials and API key, using the Android app. If you're using iPhone, the screenshots and instructions might be slightly different.

Before you proceed, if this is your first time playing with the bunq API, it's highly recommended that you check [this guide](https://medium.com/bunq-developers-corner/the-bunq-api-starters-guide-6ce56b12d370) to create a sandbox user. Jarbunq will target the sandbox when your NODE_ENV is **not** set to "production". Once you have played with the sandbox, replicate the same steps on your production account. API keys and credentials are not shared across environments.

### OAuth2 credentials

1. Go to the Profile tab, then open Security & Settings [(screenshot)](https://raw.githubusercontent.com/igoramadas/jarbunq/master/docs/screenshots/profile-security.png)
2. Now go to the Developers section [(screenshot)](https://raw.githubusercontent.com/igoramadas/jarbunq/master/docs/screenshots/security-developers.png)
3. Now go to the OAuth section [(screenshot)](https://raw.githubusercontent.com/igoramadas/jarbunq/master/docs/screenshots/oauth-apikeys.png)
4. On the OAuth section, add "https://<span></span>bunq.local:8833/bunq/auth/callback" as a redirect URL and confirm [(screenshot)](https://raw.githubusercontent.com/igoramadas/jarbunq/master/docs/screenshots/oauth-settings.png)
    - If you wish to host the service on the cloud, you'll also need to add the redirect URL pointing to the
      cloud instance by changing the hostname and port but keeping the /bunq/auth/callback path
5. Once you have added the redirect URL, tap on "SHOW CLIENT DETAILS" and copy the client details to the clipboard, or share to yourself via a secure channel (email, personal Google Keep, etc)
6. Now open the `settings.private.json` and edit the fields bunq > api > "clientId" and "clientSecret", pasting the values copied from the client details on the previous step
    - If you don't have this file yet on the application root, simply make a copy of
      `settings.private.json.sample` and rename it

### API key

1. Now back to the bunq app, go again to Security & Settings > Developers, and open the API keys [(screenshot)](https://raw.githubusercontent.com/igoramadas/jarbunq/master/docs/screenshots/oauth-apikeys.png)
2. Tap on "ADD API KEY" [(screenshot)](https://github.com/igoramadas/jarbunq/blob/master/docs/screenshots/apikeys-add.png)
3. Then tap "PROCEED" after reading the warning (understand the risks!) [(screenshot)](https://github.com/igoramadas/jarbunq/blob/master/docs/screenshots/apikey-warning.png)
4. Now tap the "Reveal API key" option, and copy it to the clipboard on your phone or share to yourself via a secure channel [(screenshot)](https://github.com/igoramadas/jarbunq/blob/master/docs/screenshots/apikey-details.png)
5. Reopen the `settings.private.json` and edit the field bunq > api > "key", pasting the API key copied from the previous step

Please note that after you have created the API key, you have only 3 hours to get the rest of the setup ready. So if you quit the process in the middle, you might have to do the API key step-by-step again.

Now you can follow to the [Settings](https://github.com/igoramadas/jarbunq/wiki/Settings)...
