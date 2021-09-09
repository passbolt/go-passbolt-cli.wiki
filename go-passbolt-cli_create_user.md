doc/go-passbolt-cli_create_user.md## go-passbolt-cli create user

Creates a Passbolt User

### Synopsis

Creates a Passbolt User and Returns the Users ID

```
go-passbolt-cli create user [flags]
```

### Options

```
  -f, --firstname string   First Name
  -h, --help               help for user
  -l, --lastname string    Last Name
  -r, --role string        Role of User.
                           Possible: user, admin (default "user")
  -u, --username string    Username (needs to be a email address)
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

