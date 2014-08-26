[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-a-repository) > Launch the Scala repository server

The Scala repository server is an executable jarfile which should be runnable
from any Unix-like shell. Simply provide the configuration file as a parameter:

    ./iglu-server-0.1.0 --config application.conf

This will start the HTTP server and you will be able to use the API.

Next: [[Create the super API key]]
