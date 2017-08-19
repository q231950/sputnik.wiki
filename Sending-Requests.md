## The Sputnik Binary




## The Sputnik Package

### Get Requests

### Post Requests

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
