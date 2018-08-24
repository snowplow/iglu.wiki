[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-an-Iglu-repository) > Iglu server setup

## Overview of the Iglu server

The Iglu server allows you to publish, test and serve schemas via
an easy-to-use RESTful interface.

For more information on the architecture of the Iglu server, please
read [the technical documentation](Iglu-server).

### On local
Setting up an Iglu server in local is a 5-step process:

1. [[Install the Iglu server]]
2. [[Configure the Iglu server]]
3. [[Launch the Iglu server]]
4. [[Create the super API key]]
5. [[Use the API key generation service]]


### On a docker image
Iglu Server, as of `0.3.0`, can also be installed & used through its docker image. Please
see [Iglu Server][iglu-server-docker] in [our docker repository][docker-repo].

### Running integration tests

All unit tests in Iglu Server are integration tests that require Postgres.

If you're contributing to Iglu Server, run below command before running tests.

```
docker run --name postgres -p 5432:5432 \
-e POSTGRES_PASSWORD="testpassword" \
-e POSTGRES_USER="tester" \
-e POSTGRES_DB="testdb" \
-d postgres:9.5
```

[iglu-server-docker]: https://github.com/snowplow/snowplow-docker/tree/master/iglu-server
[docker-repo]: https://github.com/snowplow/snowplow-docker/
