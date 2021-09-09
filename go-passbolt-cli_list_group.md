doc/go-passbolt-cli_list_group.md## go-passbolt-cli list group

Lists Passbolt Groups

### Synopsis

Lists Passbolt Groups

```
go-passbolt-cli list group [flags]
```

### Options

```
  -c, --columns stringArray    Columns to return, possible Columns:
                               ID, Name (default [ID,Name])
  -h, --help                   help for group
  -m, --managers stringArray   Groups that are in folder
  -u, --users stringArray      Groups that are shared with group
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

