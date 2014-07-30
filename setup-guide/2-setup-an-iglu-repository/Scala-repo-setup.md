<a name="top" />

[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-a-repository) > Scala respo setup

There are a few easy steps to the setup of a scala server:

1. [Editing the application.conf file](#1. Editing the application.conf file)
2. [Creating the super api key](#2. Creating the super api key)
3. Using the api key generation service

<a name="conf" />
## 1. Editing the application.conf file

In order to get the server running, you will need a postgre instance, the
connexion details of which can be filled in in the [application.conf file](https://github.com/snowplow/iglu/blob/feature/postgre/2-repositories/scala-repo-server/src/main/resources/application.conf) <!--to modify once it's been merged-->.

In particular, you will need to modify the `host`, `port`, `dbname`, `username`
and `password` fields to match your own postgre instance.

## 2. Creating the super api key

Once your application.conf file has been correctly modified you can launch the
server and the necessary tables (`apikeys` and `schemas`) will be created
automatically.

Since you will be the one running the server, you will also be the one
distributing the api keys to the repository's clients. To do so, you will need
a super api key which will be able to generate the other ones. You will have to
insert this api key manually in the `apikeys` table:

{% highlight sql %}
insert into apikeys (uid, vendor, permission, created)
values ('an-uuid', 'a.vendor', 'super', current_timestamp);
{% endhiglight %}
