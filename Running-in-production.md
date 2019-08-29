Once you have managed to run the bunq Assistant locally on your development environment, it's time to move and get it ready in production. And for this we have a few considerations:

### Use a process manager

You'll want the bunq Assistant to run 24x7, so simply calling `$ make run` might not be a good idea. It's recommended that you use a Node.js process manager, such as [pm2](http://pm2.keymetrics.io/).