The bunq Assistant can auto save some money from your main account to your desired savings account automatically, based on your daily or weekly mileage.

### Strava API registration

The first step is to register an OAuth2 app on Strava, in case you haven't done it yet. Please follow [these instructions](https://developers.strava.com/docs/getting-started/).

Once you have your Strava API app ready, go to https://www.strava.com/settings/api. Now copy the value from "Your Access Token" and paste on your `settings.private.json` file, on the key strava > "accessToken".