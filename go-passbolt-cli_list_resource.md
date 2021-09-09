doc/go-passbolt-cli_list_resource.md## go-passbolt-cli list resource

Lists Passbolt Resources

### Synopsis

Lists Passbolt Resources

```
go-passbolt-cli list resource [flags]
```

### Options

```
  -c, --columns stringArray   Columns to return, possible Columns:
                              ID, FolderParentID, Name, Username, URI, Password, Description (default [ID,FolderParentID,Name,Username,URI])
      --favorite              Resources that are maked as favorite
  -f, --folder stringArray    Resources that are in folder
  -g, --group stringArray     Resources that are shared with group
  -h, --help                  help for resource
      --own                   Resources that are owned by me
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

* [go-passbolt-cli list](go-passbolt-cli_list)	 - Lists Passbolt Entitys

