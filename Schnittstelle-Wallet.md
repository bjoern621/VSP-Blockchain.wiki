# keys_api
Mit dieser kann man neue Keys generieren oder mit einem private Key die dazugehörigen anderen Keys erlangen.

Für das korrekte setzen der Dependencies wird folgender Code in der main.go benötigt:

```
keyEncodingsImpl := keys.NewKeyEncodingsImpl()
keyGeneratorImpl := keys.NewKeyGeneratorImpl(keyEncodingsImpl, keyEncodingsImpl)
keyGeneratorApiImpl := api.NewKeyGeneratorApiImpl(keyGeneratorImpl)
```