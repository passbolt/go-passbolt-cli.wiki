doc/passbolt_move_resource.md## passbolt move resource

Moves a Passbolt Resource into a Folder

### Synopsis

Moves a Passbolt Resource into a Folder

```
passbolt move resource [flags]
```

### Options

```
  -f, --folderParentID string   Folder in which to Move the Resource
  -h, --help                    help for resource
      --id string               id of Resource to Move
```

### Options inherited from parent commands

```
      --config string               Config File
      --debug                       Enable Debug Logging
      --mfaDelay duration           Delay between MFA Attempts, only used in noninteractive modes (default 10s)
      --mfaMode string              How to Handle MFA, the following Modes exist: none, interactive-totp and noninteractive-totp (default "interactive-totp")
      --mfaRetrys uint              How often to retry TOTP Auth, only used in nointeractive modes (default 3)
      --mfaTotpOffset duration      TOTP Generation offset only used in noninteractive-totp mode
      --mfaTotpToken string         Token to generate TOTP's, only used in nointeractive-totp mode
      --serverAddress string        Passbolt Server Address (https://passbolt.example.com)
      --timeout duration            Timeout for the Context (default 1m0s)
      --userPassword string         Passbolt User Password
      --userPrivateKey string       Passbolt User Private Key
      --userPrivateKeyFile string   Passbolt User Private Key File, if set then the userPrivateKey will be Overwritten with the File Content
```

### SEE ALSO

* [passbolt move](passbolt_move)	 - Moves a Passbolt Entity

