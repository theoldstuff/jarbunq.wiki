The bunq Assistant is using the [Anyhow](https://github.com/igoramadas/anyhow) library for logging. By default it will log to the console (stdout / stderr) only. But it also supports winston, bunyan and pino, so you can dispatch the logs virtually to any target and using your preferred transport.

For instance to output to a file, you could start the server with a slightly different command:

    $ node index.js > bunq-assistant.log 2>&1

This will save all logs to the file bunq-assistant.log. If you wish to get more advanced, please have a look on the [Anyhow docs](https://github.com/igoramadas/anyhow).