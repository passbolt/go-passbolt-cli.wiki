doc/go-passbolt-cli_create_group.md## go-passbolt-cli create group

Creates a Passbolt Group

### Synopsis

Creates a Passbolt Group and Returns the Groups ID

```
go-passbolt-cli create group [flags]
```

### Options

```
  -h, --help                   help for group
  -m, --managers stringArray   Managers to Add to Group (atleast 1 is required)
  -n, --name string            Group Name
  -u, --users stringArray      Users to Add to Group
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

