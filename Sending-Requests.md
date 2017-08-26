## The Sputnik Binary

Using the binary, you can send requests directly from the command line. Get the binary:

`go install github.com/q231950/sputnik`

### Simple example for sending a post request:

- `sputnik requests post -p '{"query": {"recordType":"City"}, "resultsLimit": 1}' -o query`

**-o query** marks the operation. As an example, for creating a record, the operation would be **modify**. Checkout the help by:

`sputnik help requests post`

### More elaborate example

- `sputnik requests post -p '{"query": {"recordType":"City", "filterBy": [{"comparator": "EQUALS", "fieldName": "name", "fieldValue": {"value":"Tokyo"}}]}, "resultsLimit": 10}' -o query`

## The Sputnik Package

### Post Requests

```go
import (
 keymanager "github.com/q231950/sputnik/keymanager"
 requests "github.com/q231950/sputnik/requesthandling"
)

keyManager := keymanager.New()

config := requesthandling.RequestConfig{Version: "1", ContainerID: "iCloud.com..."}
requestManager := requesthandling.New(config, &keyManager, "public")

request, error := requestManager.PostRequest("modify", json)
client := &http.Client{}
response, error := client.Do(request)
```

### Get Requests

not yet supported