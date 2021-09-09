doc/go-passbolt-cli_list_folder.md## go-passbolt-cli list folder

Lists Passbolt Folders

### Synopsis

Lists Passbolt Folders

```
go-passbolt-cli list folder [flags]
```

### Options

```
  -c, --columns stringArray   Columns to return, possible Columns:
                              ID, FolderParentID, Name (default [ID,FolderParentID,Name])
  -g, --group stringArray     Folders that are shared with group
  -h, --help                  help for folder
  -s, --search string         Folders that have this in the name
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

