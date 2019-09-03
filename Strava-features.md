The bunq Assistant can auto save some money from your main account to your desired savings account automatically, based on your daily or weekly mileage on Strava.

### Strava API registration

The first step is to register an OAuth2 app on Strava, in case you haven't done it yet. Please follow [these instructions](https://developers.strava.com/docs/getting-started/).

### Your API credentials

Once you have your Strava API app ready, go to https://www.strava.com/settings/api. Now copy the values from "Your Access Token" and "Your Refresh Token", and paste on your `settings.private.json` file on the key strava > "accessToken" and "refreshToken".

Please note that you now have 3 hours to [start the service](https://github.com/igoramadas/bunq-assistant/wiki/Running-the-service). Also if you stop the bunq Assistant for too long (hours or days) after you have started it, you might need to get a new access token and refresh token from the Strava API page.