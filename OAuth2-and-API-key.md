Before you proceed with the actual setup of the bunq Assistant itself, you should prepare your bunq account with some basic OAuth 2 settings:

1. Go to the Profile tab, then open Security & Settings [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/profile-security.png)
2. Now go to the Developers section [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/security-developers.png)
3. Now go to the OAuth section [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/oauth-apikeys.png)
4. On the OAuth section, add "https://bunq.local:8833/auth/callback" as a redirect URL [(screenshot)](https://raw.githubusercontent.com/igoramadas/bunq-assistant/master/docs/screenshots/oauth-settings.png)
    1. If you wish to host the service on the cloud, you'll also need to add the redirect URL pointing to the 
       cloud instance, bu changing the hostname and port but keeping the /auth/callback path.
5. Once you have added the redirect URL, tap on "SHOW CLIENT DETAILS" and copy the client details to the clipboard