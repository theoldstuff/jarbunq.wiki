Time to test it locally! Once you have defined all your settings, make sure you have the most up-to-date dependencies by running:

    $ make update

This will install all the required Node.js modules. Then you can run the service:

    $ make run

If you don't have `make` installed, you can also do:

    $ npm update
    $ tsc
    $ node index.js

You should see on the console the service modules being initiated. At one point it will print on the console asking for you to open https://bunq.local:8833/login (or whatever hostname and port you have set on the settings).

Open the login page and proceed with the authorisation. You will be redirected to bunq, where you can select the accounts which you want to give permissions to. Once the authorisation is confirmed, you should be redirected to the bunq Assistant home page.