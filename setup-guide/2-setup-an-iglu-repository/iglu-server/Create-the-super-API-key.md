[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-an-Iglu-repository) > Create the super API key

Once your server is launched, the necessary tables `schemas` and `apikeys` will
be created automatically.

Since you will be the one running the server, you will also be the one
distributing the API keys to the repository's clients. To do so, you will need a
super API key which will let you generate other ones. You will have to add this
super API key manually to the database.

```sql
insert into apikeys (uid, vendor_prefix, permission, createdat)
values ('an-uuid', '*', 'super', current_timestamp);
```

Thanks to this super API key you will be able to use the API key generation
service which lets you create and revoke API keys.

Next: [[Use the API key generation service]]
