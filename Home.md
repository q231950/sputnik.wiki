
- [Managing the Signing Identity](https://github.com/q231950/sputnik/wiki/Home/_edit#managing-the-signing-identity)
- [Sending Requests](https://github.com/q231950/sputnik/wiki/Home/_edit#sending-requests)

## Sending Requests

```go
keyManager := keymanager.New()
containerID := "iCloud.com.elbedev.bish"
subpath := "records/modify"
database := "public"

config := requesthandling.RequestConfig{Version: "1", ContainerID: containerID}
requestManager := requesthandling.New(config, &keyManager, database)

request, error := requestManager.PostRequest(subpath, json)
client := &http.Client{}
response, error := client.Do(request)
```
