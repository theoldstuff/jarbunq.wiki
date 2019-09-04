Managed to get bunq Assistant running on your desired environment? Now it's time to get it production-ready, and to do so there are a few considerations.

### Prepare the production environment

First of all, make sure the `NODE_ENV` environment variable is set to "production".

If you're running the bunq Assistant on your own server, chances are that you already have control over who (users and services) can access it. If you plan to run in the cloud (AWS, Azure etc...), it's highly recommended that you do not share the environment with other apps or services that you do not own.

### Using a process manager

You'll want the bunq Assistant to run 24x7, so simply calling `$ make run` or `$ node start` might not be a good idea. It's recommended that you use a Node.js process manager, such as [pm2](http://pm2.keymetrics.io/).

### Want to use Docker?

At the moment there's a very basic Dockerfile included with the repo, that you can use as a basis to create your own Docker image. A fully-working Dockerfile and Docker instructions will be provided in the future.