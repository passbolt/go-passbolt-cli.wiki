doc/go-passbolt-cli_configure.md## go-passbolt-cli configure

Configure saves the provided global flags to the Config File

### Synopsis

Configure saves the provided global flags to the Config File.
this makes using the cli easier as they don't have to be specifed all the time.

```
go-passbolt-cli configure [flags]
```

### Options

```
  -h, --help   help for configure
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

* [go-passbolt-cli](go-passbolt-cli)	 - A CLI tool to interact with Passbolt.

