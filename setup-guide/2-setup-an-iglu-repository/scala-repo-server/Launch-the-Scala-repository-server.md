[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-a-repository) > Launch the Scala repository server

The Scala repository server is an executable jar file which should be runnable
from any Unix-like shell.

To explore command line interface of Iglu Server,

```bash
java \
  -jar iglu-server-0.3.0 \
  --help
```

To start your server, provide your configuration file as a parameter:

```bash
java \
  -jar iglu-server-0.3.0 \
  --config /path/to/your/application.conf
```

An example configuration can be found [here](https://github.com/snowplow/iglu/blob/master/2-repositories/scala-repo-server/src/main/resources/application.conf). Make sure that your config file contains correct database credentials.

This will start the HTTP server and you will be able to use the API.

Next: [[Create the super API key]]
