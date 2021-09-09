doc/passbolt_share_folder.md## passbolt share folder

Shares a Passbolt Folder

### Synopsis

Shares a Passbolt Folder

```
passbolt share folder [flags]
```

### Options

```
  -g, --groups stringArray   Group id's to share with
  -h, --help                 help for folder
      --id string            id of Folder to Share
  -t, --type int             Permission Type (1 Read Only, 7 Can Update, 15 Owner) (default 1)
  -u, --users stringArray    User id's to share with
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

* [passbolt share](passbolt_share)	 - Shares a Passbolt Entity

