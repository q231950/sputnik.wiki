## The Sputnik Binary

Planned API `./sputnik requests post --operation "records/modify" --json-path 'path/to/file.json'`

## The Sputnik Package

### Post Requests

```go
import (
 keymanager "github.com/q231950/sputnik/keymanager"
 requests "github.com/q231950/sputnik/requesthandling"
)

keyManager := keymanager.New()

config := requesthandling.RequestConfig{Version: "1", ContainerID: "iCloud.com.elbedev.bish"}
requestManager := requesthandling.New(config, &keyManager, "public")

request, error := requestManager.PostRequest("records/modify", json)
client := &http.Client{}
response, error := client.Do(request)
```

### Get Requests

not yet supported