doc/passbolt_list_folder.md## passbolt list folder

Lists Passbolt Folders

### Synopsis

Lists Passbolt Folders

```
passbolt list folder [flags]
```

### Options

```
  -c, --columns stringArray   Columns to return, possible Columns:
                              ID, FolderParentID, Name (default [ID,FolderParentID,Name])
  -f, --folder stringArray    Folders that are in this Folder
  -g, --group stringArray     Folders that are shared with group
  -h, --help                  help for folder
  -s, --search string         Folders that have this in the Name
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

* [passbolt list](passbolt_list)	 - Lists Passbolt Entitys

