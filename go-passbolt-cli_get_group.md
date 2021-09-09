doc/go-passbolt-cli_get_group.md## go-passbolt-cli get group

Gets a Passbolt Group

### Synopsis

Gets a Passbolt Group

```
go-passbolt-cli get group [flags]
```

### Options

```
  -c, --columns stringArray   Membership Columns to return, possible Columns:
                              UserID, Username, UserFirstName, UserLastName, IsGroupManager (default [UserID,IsGroupManager])
  -h, --help                  help for group
      --id string             id of Group to Get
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

* [go-passbolt-cli get](go-passbolt-cli_get)	 - Gets a Passbolt Entity

