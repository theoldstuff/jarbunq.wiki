Managed to get Jarbunq running on your desired environment? Now it's time to get it production-ready, and to do so there are a few considerations.

### Prepare the production environment

First of all, make sure the `NODE_ENV` environment variable is set to "production".

If you're running the Jarbunq on your own server, chances are that you already have control over who (users and services) can access it. If you plan to run in the cloud (AWS, Azure etc...), it's highly recommended that you do not share the environment with other apps or services that you do not own.

### Using a process manager

You'll want the Jarbunq to run 24x7, so simply calling `$ make run` or `$ node start` might not be a good idea. It's recommended that you use a Node.js process manager, such as [pm2](http://pm2.keymetrics.io/), which is not only very robust but also supports a bunch of extra features.

### Logging

By default Jarbunq will output its logs to the console. You should stream these logs elsewhere - be it a file on the same server, or a cloud based aggregator like [Papertrail](https://papertrailapp.com/) or [Loggly](https://www.loggly.com/).

For instance if you're using pm2 and want to stream the logs to a syslog server, you can use the [syslog-logger plugin](https://www.npmjs.com/package/pm2-syslog-logger).

### Want to use Docker?

At the moment there's a very basic Dockerfile included with the repo, that you can use as a basis to create your own Docker image. A fully-working Dockerfile and Docker instructions might be provided in the future.

## My production setup

Here goes some details of my production setup, which some might find helpful:

#### The server

- Hosted on my Intel NUC home server
- Running on Node 10.16 / Ubuntu
- Managed with [pm2](http://pm2.keymetrics.io/), running as a service
- Dispatching logs to local syslog using the [syslog-logger plugin](https://www.npmjs.com/package/pm2-syslog-logger) pm2 plugin
- Syslog dispatched to [Papertrail](https://papertrailapp.com/) - running on the free tier there

#### Deployment

- Custom script on the server that fetches latest from GIT, builds from TS to JS and notifies via email

#### The network

- Using [caddy](https://caddyserver.com/) as a reverse proxy and basic firewall
- No external access, connection allowed only locally or via home VPN
- My router: Synology RT2600AC (love it!)

#### Extras

- Daily backup of the jarbunq.db file using [backupninja](https://0xacab.org/riseuplabs/backupninja)
