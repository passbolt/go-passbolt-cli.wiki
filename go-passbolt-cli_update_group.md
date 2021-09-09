doc/go-passbolt-cli_update_group.md## go-passbolt-cli update group

Updates a Passbolt Group

### Synopsis

Updates a Passbolt Group

```
go-passbolt-cli update group [flags]
```

### Options

```
  -d, --delete                 Remove Users/Managers from Group (default is Adding Users/Managers)
  -h, --help                   help for group
      --id string              id of Group to Update
  -m, --managers stringArray   Managers to Add/Remove to/from Group
  -n, --name string            Group Name
  -u, --users stringArray      Users to Add/Remove to/from Group(Including Group Managers)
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

* [go-passbolt-cli update](go-passbolt-cli_update)	 - Updates a Passbolt Entity

