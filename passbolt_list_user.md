doc/passbolt_list_user.md## passbolt list user

Lists Passbolt Users

### Synopsis

Lists Passbolt Users

```
passbolt list user [flags]
```

### Options

```
  -a, --admin                  Only show Admins
  -c, --column stringArray     Columns to return, possible Columns:
                               ID, Username, FirstName, LastName, Role, CreatedTimestamp, ModifiedTimestamp (default [ID,Username,FirstName,LastName,Role])
  -g, --group stringArray      Users that are members of groups
  -h, --help                   help for user
  -r, --resource stringArray   Users that have access to resources
  -s, --search string          Search for Users
```

### Options inherited from parent commands

```
      --config string               Config File
      --debug                       Enable Debug Logging
  -j, --json                        Output JSON
      --mfaDelay duration           Delay between MFA Attempts, only used in noninteractive modes (default 10s)
      --mfaMode string              How to Handle MFA, the following Modes exist: none, interactive-totp and noninteractive-totp (default "interactive-totp")
      --mfaRetrys uint              How often to retry TOTP Auth, only used in nointeractive modes (default 3)
      --serverAddress string        Passbolt Server Address (https://passbolt.example.com)
      --timeout duration            Timeout for the Context (default 1m0s)
      --totpOffset duration         TOTP Generation offset only used in noninteractive-totp mode
      --totpToken string            Token to generate TOTP's, only used in nointeractive-totp mode
      --userPassword string         Passbolt User Password
      --userPrivateKey string       Passbolt User Private Key
      --userPrivateKeyFile string   Passbolt User Private Key File, if set then the userPrivateKey will be Overwritten with the File Content
```

### SEE ALSO

* [passbolt list](passbolt_list)	 - Lists Passbolt Entitys

