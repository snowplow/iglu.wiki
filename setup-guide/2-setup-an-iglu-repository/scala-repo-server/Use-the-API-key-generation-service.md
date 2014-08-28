[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-a-repository) > Use the API key generation service

As soon as your super API key is created, you will be able to use it to
generate API keys for your clients through the API key generation service.

## 1. API key generation

To generate a pair of read and write API keys for a specific vendor prefix
simply send a `POST` request to this URL using your super API key in an
`api_key` HTTP header:

```
HOST/api/auth/keygen
```

You have the choice of how you want to pass the new API keys' vendor prefix:

* through the request body
* through a form entry named `vendor_prefix`
* through a query parameter named `vendor_prefix`

For example, through a query parameter:

```bash
curl \
  HOST/api/auth/keygen \
  -X POST \
  -H "api_key: your_super_api_key" \
  -d "vendor_prefix=com.acme"
```

You should receive a JSON response like this one:

```json
{
  "read": "an-uuid",
  "write": "another-uuid"
}
```

## 2. Single API key revocation

If you need to revoke a specific API key, you can do so by sending a `DELETE`
request to the following endpoint:

```
HOST/api/auth/keygen?key=some-uuid
```

For example:

```bash
curl \
  HOST/api/auth/keygen \
  -X DELETE \
  -H "api_key: your_super_api_key" \
  -d "key=some-uuid"
```

## 3. Multiple API keys revocation

You can also delete every API key having a specific vendor prefix:

```
HOST/api/auth/keygen?vendor_prefix=some.vendor.prefix
```

```bash
curl \
  HOST/api/auth/keygen \
  -X DELETE \
  -H "api_key: your_super_api_key" \
  -d "vendor_prefix=some.vendor.prefix"
```

You should now be all set up to use the Scala repository server, if you would
like to know more about the Scala repository server, please read the
[technical documentation](Scala-repo-server).
