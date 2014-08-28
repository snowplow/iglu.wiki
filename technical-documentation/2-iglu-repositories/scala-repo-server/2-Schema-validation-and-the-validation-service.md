[**HOME**](Home) > [**IGLU TECHNICAL DOCUMENTATION**](Iglu-technical-documentation) > [**IGLU REPOSITORIES**](Iglu-repositories) > Schema validation and the validation service

## 3. Schema validation and the validation service

<a name="valid" />
### 3.1 Schema validation

When adding a schema to the repository, the repository will validate that the
provided schema is self-describing (please read the
[Self describing JSON schemas](Self-describing-JSON-Schemas) wiki page if you
are not familiar with the concept). Concretely, it means that your schema should
contain a `self` property which itself contains the following properties:

* `vendor`
* `name`
* `format`
* `version`

If your schema is not self-describing you will get back this JSON response when
trying to add it to the repository:

```json
{
  "status": 400,
  "message": "The schema provided is not a valid self-describing schema",
  "report": { ... }
}
```

The `report` object will contain the full validation failure message for you to
analyze.

<a name="service" />
### 3.2 The validation service

The validation service takes care of:

* Validating that a schema is valid without adding it to the repository
* Validating an instance against its schema

For example, if you want to make sure that your schema is a valid
self-describing JSON Schema before adding it to the repository:

```
HOST/api/schemas/validate/format?schema={ "some": "schema" }
```

```bash
curl \
  HOST/api/schemas/validate/jsonschema \
  -X GET
  -H "api_key: your_api_key"
  --data-urlencode "schema={ \"schema\": \"to be validated\" }"
```

The `schema` query parameter containing the schema you want to validate.

Similarly to a POST request, if the validation fails you will receive the
following response:

```json
{
  "status": 400,
  "message": "The schema provided is not a valid self-describing schema",
  "report": { ... }
}
```

With the report object containing the full validation failure message.

If the validation succeeds, you should get back something like:

```json
{
  "status": 200,
  "message": "The schema provided is a valid self-describing schema"
}
```

You can also validate an instance against its schema:

```
HOST/api/schemas/validate/vendor/name/format/version?instance={ "some": "instance" }
```

```bash
curl \
  HOST/api/schemas/validate/com.acme/ad_click/jsonschema/1-0-0 \
  -X GET \
  -H "api_key: your_api_key" \
  --data-urlencode "instance={ \"instance\": \"to be validated\" }"
```

Here, the path indicates the schema to validate against and the `instance` query
parameter the instance to be validated.

Similarly to validating a schema, you will receive the following JSON if the
instance is not valid against the schema:

```json
{
  "status": 400,
  "message": "The instance provided is not valid against the schema",
  "report": { ... }
}
```

Like the [schema service](1-The-schema-service), the validation service is also
accessible through Swagger UI.
