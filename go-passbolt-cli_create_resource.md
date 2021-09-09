doc/go-passbolt-cli_create_resource.md## go-passbolt-cli create resource

Creates a Passbolt Resource

### Synopsis

Creates a Passbolt Resource and Returns the Resources ID

```
go-passbolt-cli create resource [flags]
```

### Options

```
  -d, --description string      Resource Description
  -f, --folderParentID string   Folder in which to create the Resource
  -h, --help                    help for resource
  -n, --name string             Resource Name
  -p, --password string         Resource Password
      --uri string              Resource URI
  -u, --username string         Resource Username
```

### Options inherited from parent commands

```
      --config string           Config File
      --debug                   Enable Debug Logging
      --serverAddress string    Passbolt Server Address (https://passbolt.example.com)
      --timeout duration        Timeout for the Context (default 1m0s)
      --userPassword string     Passbolt User Password
      --userPrivateKey string   Passbolt User Private Key
```

### SEE ALSO

* [go-passbolt-cli create](go-passbolt-cli_create)	 - Creates a Passbolt Entity

