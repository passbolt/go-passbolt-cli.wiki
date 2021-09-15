doc/passbolt_list_user.md## passbolt list user

Lists Passbolt Users

### Synopsis

Lists Passbolt Users

```
passbolt list user [flags]
```

### Options

```
  -a, --admin                   Only show Admins
  -c, --column stringArray      Columns to return, possible Columns:
                                ID, Username, FirstName, LastName, Role (default [ID,Username,FirstName,LastName,Role])
  -g, --groups stringArray      Users that are members of groups
  -h, --help                    help for user
  -r, --resources stringArray   Users that have access to resources
  -s, --search string           Search for Users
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

