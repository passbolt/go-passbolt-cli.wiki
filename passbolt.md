doc/passbolt.md## passbolt

A CLI tool to interact with Passbolt.

### Synopsis

A CLI tool to interact with Passbolt.

### Options

```
      --config string               Config File
      --debug                       Enable Debug Logging
  -h, --help                        help for passbolt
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

* [passbolt configure](passbolt_configure)	 - Configure saves the provided global flags to the Config File
* [passbolt create](passbolt_create)	 - Creates a Passbolt Entity
* [passbolt delete](passbolt_delete)	 - Deletes a Passbolt Entity
* [passbolt export](passbolt_export)	 - Exports Passbolt Data
* [passbolt get](passbolt_get)	 - Gets a Passbolt Entity
* [passbolt list](passbolt_list)	 - Lists Passbolt Entitys
* [passbolt move](passbolt_move)	 - Moves a Passbolt Entity
* [passbolt share](passbolt_share)	 - Shares a Passbolt Entity
* [passbolt update](passbolt_update)	 - Updates a Passbolt Entity
* [passbolt verify](passbolt_verify)	 - Verify Setup the Server Verification

