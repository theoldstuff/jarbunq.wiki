Once you have defined all your settings, you can start the service:

    $ make update run

This will update the dependencies to their latest version, install, compile the TypeScript code and finally start the service. If you see an error on the console due to [ncu](https://www.npmjs.com/package/npm-check-updates) not installed, you can install it by doing:

    $ npm install -g npm-check-updates

This is a very handy module to auto update your dependencies to their latest version. If you don't want to install ncu, or don't have make installed, or just prefer to do things manually then:

    $ npm install
    $ tsc
    $ node index.js

Please note that the `$ tsc` step (TypeScript compilation) is only necessary if you cloned the Jarbunq repo, or if you have custom plugins and code under the /src folder.

### Startup and OAuth2 login

Now you should see on the console the service modules being initiated. At one point it will print on the console asking for you to open https://bunq.local:8833/login (or whatever hostname and port you have set on the [settings](https://github.com/igoramadas/jarbunq/wiki/Settings)). If you're using the default bunq.local, please make sure this host is added to your HOSTS file!

Open the login page and proceed with the authorisation. You will be redirected to bunq, where you can select the accounts which you want to give permissions to. Once the authorisation is confirmed, you should be redirected to the Jarbunq home page (which shows nothing at the moment, just a static landing page).

All good? Everything working as expected? Then proceed and check [these advices](https://github.com/igoramadas/jarbunq/wiki/Running-in-production) for your production setup.
