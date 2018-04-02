[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-an-Iglu-repository) > Configure the Iglu server

The Iglu server has a few configuration options available which will
be detailed here.

## Template

Download a template configuration file from Github: [application.conf](https://github.com/snowplow/iglu/blob/master/2-repositories/iglu-server/src/main/resources/application.conf).

Now open the `application.conf` file in your favorite text editor.

## PostgreSQL settings

In order to get the repository server running, you need a PostgreSQL instance,
the connection details of which have to be specified in the `application.conf`
file. In particular, you need to configure:

* `postgres.host`
* `postgres.port`
* `postgres.dbname`
* `postgres.username`
* `postgres.password`

## HTTP server settings

Additionally, you can modify the following fields to fit your needs:

* `repo-server.interface`
* `repo-server.baseURL`
* `repo-server.port`

Next: [[Launch the Iglu server]]
