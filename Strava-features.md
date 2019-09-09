Jarbunq can auto save some money from your main account to your desired savings account automatically, based on your daily or weekly mileage on Strava.

### Strava API registration

The first step is to register an OAuth2 app on Strava, in case you haven't done it yet. Please follow [these instructions](https://developers.strava.com/docs/getting-started/).

### Your API credentials

Once you have your Strava API app ready, go to https://www.strava.com/settings/api. Now copy the API credentials shown there to the `settings.private.json` file, as follows [(screenshot)](https://raw.githubusercontent.com/igoramadas/jarbunq/master/docs/screenshots/strava-api.png):

| Strava API field | Settings Key |
| ---------------- | ------------ |
| Client ID | strava.clientId
| Client Secret | strava.clientSecret |
| Your Refresh Token | strava.refreshToken |

Still on the API settings page, at the very end please add the hostname you're using to turn Jarbunq on the field "Authorization Callback Domain". By default this is "bunq.local". The port is not needed, only the actual host.

Please note that you now have 3 hours to [start the service](https://github.com/igoramadas/jarbunq/wiki/Running-the-service). Also if you stop the Jarbunq for too long (hours or days) after you have started it, you might need to get a new refresh token from the Strava API page.

### Granting access.

How open the URL https://bunq.local:8833/strava/auth (or whatever hostname and port you have set). You should see the Strava page confirming the requested access. Once you accept it, you'll be redirected back to Jarbunq and the Strava features will be enabled :-)
