[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU REPOSITORIES**](Iglu-repositories) > The draft schema service

## 1. The draft schema service

The draft schema service lets you interact with draft schemas with simple HTTP requests.

Draft number of a schema starts with `1` and can be increased as needed.

<a name="post" />

### 1.1 POST requests

Send a `POST` request to the schema service to publish new draft schemas to your
repository.

For example, let’s say you own the com.acme prefix (the details regarding
owning a vendor prefix will be covered in
[the API authentication section](API-authentication)) and you have a JSON
schema defined as follows:

```json
{
  "$schema": "http://iglucentral.com/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0#",
  "description": "Schema for an Acme Inc ad click event",
  "self": {
    "vendor": "com.acme",
    "name": "ad_click",
    "format": "jsonschema",
    "version": "1-0-0"
  },
  "type": "object",
  "properties": {
    "clickId": {
      "type": "string"
    },
    "targetUrl": {
      "type": "string",
      "minLength": 1
    }
  },
  "required": ["targetUrl"],
  "additionalProperties": false
}
```

You can add this schema to your repository as draft by making a `POST` request to the
following endpoint:

```
HOST/api/draft/vendor/name/format/draftNumber
```

You can choose how you want to pass the schema you want to add:

* through the request body
* through a form entry named `schema`
* through a query parameter named `schema`

You can also make your schema public (available to others) by adding an
`isPublic` query parameter and settings its value to `true` (it defaults to
`false` if not specified.

As an example, using the request body:

```bash
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema/1 \
  -X POST
  -H "apikey: your_apikey"
  -d "{ \"your\": \"json\" }"
```

Or, through a query parameter:

```bash
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema/1 \
  -X POST
  -H "apikey: your_apikey"
  --data-urlencode "schema={ \"your\": \"json\" }"
  -d "isPublic=true"
```

If everything works, you should get a JSON response like this one:

```json
{
  "status": 201,
  "message": "Schema successfully added",
  "location": "/api/draft/com.acme/ad_click/jsonschema/1"
}
```

*Please note:* This endpoint must be used with an API key with permission either
`write` or `super`.

<a name="put" />

### 1.2 PUT requests

You can correct a possible mistake you would have made in a schema with a `PUT`
request to the same endpoint you used for `POST` requests. It also works in the
same way for passing the updated schema (through body request, a form entry or a
query parameter). You can also specify an isPublic parameter if you would like
to change the visibility of your schema (going from a private schema to a public
one and conversely).

For example:

```bash
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema/1 \
  -X PUT \
  -H "apikey: your_apikey" \
  -d "{ \"your\": \"new json\" }"
```

You can also create a schema through a PUT request if it doesn’t already exist.

*Please note:*
  - With both `POST` and `PUT` requests the passed schema will be
validated as a self-describing schema, you can learn more in the
[schema validation wiki page](Schema-validation-and-the-validation-service).
  - This endpoint must be used with an API key with permission `write`.

<a name="get" />

### 1.3 Single GET requests

You can retrieve a schema previously added to the repository by making a `GET`
request:

```bash
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema/1s \
  -X GET \
  -H "apikey: your_apikey"
```

The JSON response should look like this:

```json
{
  "$schema": "http://iglucentral.com/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0#",
  "description": "Schema for an Acme Inc ad click event",
  "self": {
    "vendor": "com.acme",
    "name": "ad_click",
    "format": "jsonschema",
    "version": "1-0-0"
  },
  "type": "object",
  "properties": {
  "clickId": {
    "type": "string"
  },
  "targetUrl": {
    "type": "string",
    "minLength": 1
  }
  },
  "required": ["targetUrl"],
  "additionalProperties": false
}
```

By default, no metadata is attached to schemas. If you want them attached,
add a `metadata` query parameter with the value `1`.

```bash
curl \
  HOST/api/schemas/com.acme/ad_click/jsonschema/1-0-0 \
  -X GET \
  -H "apikey: your_apikey"
  -d "metadata=1"
```

The JSON response should look like this:

```json
{
  "$schema": "http://iglucentral.com/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0#",
  "description": "Schema for an Acme Inc ad click event",
  "self": {
    "vendor": "com.acme",
    "name": "ad_click",
    "format": "jsonschema",
    "version": "1-0-0"
  },
  "type": "object",
  "properties": {
  "clickId": {
    "type": "string"
  },
  "targetUrl": {
    "type": "string",
    "minLength": 1
  }
  },
  "required": ["targetUrl"],
  "additionalProperties": false,
  "metadata": {
    "location": "/api/schemas/com.snowplowanalytics.snplw/ad_click/jsonschema/1-0-0",
    "createdAt": "08/19/2014 12:51:15",
    "updatedAt": "08/22/2014 17:22:02",
    "permissions": {
      "read": "private",
      "write": "private"
    }
  }
}
```

Now there is also metadata coming along with the schema, notably the `permissions`
object which contains the read/write authorizations of this specific schema.
In particular, the `read` field contains the value `public` if your schema is public
or `private` if your schema is private. The `write` field contains `private` if
you have write access for this schema or `none` if you do not, all according to
your API key’s permission.

You can also add a `filter` query parameter with the value `metadata`, if you do
not need the schema itself:

```bash
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema/1 \
  -X GET \
  -H "apikey: your_apikey" \
  -d "filter=metadata"
```

You should get back:

```json
{
  "vendor": "com.acme",
  "name": "ad_click",
  "format": "jsonschema",
  "version": "1-0-0",
  "metadata": {
    "location": "/api/schemas/com.acme/ad_click/jsonschema/1-0-0",
    "createdAt": "08/19/2014 12:51:15",
    "updatedAt": "08/22/2014 17:22:02",
    "permissions": {
      "read": "private",
      "write": "private"
    }
  }
}
```

<a name="get" />

### 1.4 Multiple GET requests

You can also retrieve multiple schemas in a single `GET` request, there are a
few ways to do this which will be describe here.

#### Vendor-based requests

You can retrieve every schema belonging to a vendor by sending a `GET` request
to the following endpoint:

```
HOST/api/draft/vendor
```

```bash
curl \
  HOST/api/draft/com.acme \
  -X GET \
  -H "apikey: your_apikey"
```

You will get back an array of every schema belonging to this vendor.

You can also retrieve every schema from multiple vendors using a comma-separated
list of vendors:

```
HOST/api/draft/vendor1,vendor2
```

```bash
curl \
  HOST/api/draft/com.acme,uk.co.acme \
  -X GET \
  -H "apikey: your_apikey"
```

As expected, you will get back every schema belonging to `com.acme` or
`uk.co.acme`.

*Please note:* if you do not own those vendors, you will still be able to make
these requests but you will only retrieve public schemas (if any).

#### Name-based requests

You can use the same approach to get every version of every format of a schema:

```
HOST/api/draft/vendor/name
```

```bash
curl \
  HOST/api/draft/com.acme/ad_click \
  -X GET \
  -H "apikey: your_apikey"
```

Or, get back every version of every format of multiple schemas:

```
HOST/api/draft/vendor/name1,name2
```

```bash
curl \
  HOST/api/draft/com.acme/ad_click,ad_impression,ad_conversion \
  -X GET
  -H "apikey: your_apikey"
```

#### Format-based requests

The same idea can be applied when you want to retrieve every version of a schema
in a given format:

```
HOST/api/draft/vendor/name/format
```

```bash
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema \
  -X GET
  -H "apikey: your_apikey"
```

If you want to retrieve every version of a schema in multiple formats:

```
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema,jsontable \
  -X GET \
  -H "apikey: your_apikey"
```

#### Version-based requests

You can also retrieve multiple versions of a schema:

```
HOST/api/draft/vendor/name/format/version1,version2
```

```bash
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema/1,2 \
  -X GET \
  -H "apikey: your_apikey"
```

#### Combinations

You can combine those URLs to satisfy your needs, here are a few examples.

If you want to retrieve two specific versions of two differents schemas:

```bash
curl \
  HOST/api/draft/com.acme/ad_click,link_click/jsonschema/1,2 \
  -X GET \
  -H "apikey: your_apikey"
```

If you want to retrieve a specific version of a specific schema in two different
formats:

```bash
curl \
  HOST/api/draft/com.acme/ad_click/jsonschema,jsontable/1 \
  -X GET \
  -H "apikey: your_apikey"
```

Or let’s say you want to compare your schema with a company which has made their
schema public:

```bash
curl \
  HOST/api/draft/com.snowplow.snowplowanalytics,com.acme/ad_click/jsonschema/1 \
  -X GET \
  -H "apikey: your_apikey"
```

#### Retrieving multiple disjoint schemas

Additionally, you can retrieve multiple schemas which are completely independent
of each other like so:

```
HOST/api/draft/vendor1/name1/format1/version1,vendor2/name2/format2/version2
```

```bash
curl \
  HOST/api/draft/com.snowplowanalytics.snowplow/ad_click/jsonschema/1,com.acme/ad_click/jsonschema/1 \
  -X GET \
  -H "apikey: your_apikey"
```

#### Public schemas

You can retrieve every single public schema with the following endpoint:

```
HOST/api/draft/public
```

```
curl \
  HOST/api/draft/public \
  -X GET \
  -H "apikey: your_apikey"
```

#### Supported query parameters

##### 1. `filter`

You can add the aforementioned `filter` query parameter with value `metadata` value if you do not need whole schemas to any of the preceeding requests.

##### 2. `metadata`

You can add the aforementioned `metadata` query parameter with value `1` value if you want metadata information attached to schemas.

<a name="swagger" />

### 1.5 Swagger support

We have added [Swagger](https://swagger.io/) support to
our API so you can explore the repository server’s API interactively.
The Swagger UI is available at the root URL of your repository server.
