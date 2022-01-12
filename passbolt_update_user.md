doc/passbolt_update_user.md## passbolt update user

Updates a Passbolt User

### Synopsis

Updates a Passbolt User

```
passbolt update user [flags]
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
      --config string               Config File
      --debug                       Enable Debug Logging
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

* [passbolt update](passbolt_update)	 - Updates a Passbolt Entity

