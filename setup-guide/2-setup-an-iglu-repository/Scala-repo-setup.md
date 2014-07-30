<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-a-repository) > Scala respo setup

There are a few easy steps to the setup of a scala server:

1. [Editing the application.conf file](#1.-Editing-the-application.conf-file)
2. [Creating the super api key](#2.-Creating-the-super-api-key)
3. [Using the api key generation service](#3.-Using-the-api-key-generation-service)

<a name="conf" />
## 1. Editing the application.conf file

In order to get the server running, you will need a postgre instance, the
connexion details of which can be filled in in the [application.conf file](https://github.com/snowplow/iglu/blob/feature/postgre/2-repositories/scala-repo-server/src/main/resources/application.conf) <!--to modify once it's been merged-->.

In particular, you will need to modify the `host`, `port`, `dbname`, `username`
and `password` fields to match your own postgre instance.

## 2. Creating the super api key

Once your `application.conf` file has been correctly modified you can launch the
server and the necessary tables (`apikeys` and `schemas`) will be created
automatically.

Since you will be the one running the server, you will also be the one
distributing the api keys to the repository's clients. To do so, you will need
a super api key which will be able to generate the other ones. You will have to
insert this api key manually in the `apikeys` table:

```sql
insert into apikeys (uid, vendor, permission, created)
values ('an-uuid', 'a.vendor', 'super', current_timestamp);
```

## 3. Using the api key generation service

As soon as you super api key is created you will be able to use the api key
generation service to generate api keys for others by specifying your super
api key in a `api-key` HTTP header every time you make a request to it.

Creating a read and write pair of api keys is as simple as sending a POST
request like this one:

```
/apikeygen?owner=a.owner
```

where `a.owner` is the vendor prefix for which you want to generate the api
keys. You will receive the pair of api keys in the response.

It works in a similar way if you want to revoke every api keys of a specific
owner, but instead of a POST request, send a DELETE request:

```
/apikeygen?owner=a.owner
```

If you want to revoke a specific api key, send a DELETE request to:

```
/apikeygen?key=some-uuid
```

Back to [Iglu setup](Setting-up-Iglu).
