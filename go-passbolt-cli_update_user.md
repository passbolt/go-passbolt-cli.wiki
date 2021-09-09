doc/go-passbolt-cli_update_user.md## go-passbolt-cli update user

Updates a Passbolt User

### Synopsis

Updates a Passbolt User

```
go-passbolt-cli update user [flags]
```

### Options

```
  -f, --firstname string   User FirstName
  -h, --help               help for user
      --id string          id of User to Update
  -l, --lastname string    User LastName
  -r, --role string        User Role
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

