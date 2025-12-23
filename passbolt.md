doc/passbolt.md## passbolt

A CLI tool to interact with Passbolt.

### Synopsis

A CLI tool to interact with Passbolt.

### Options

```
      --config string                    Config File
      --debug                            Enable Debug Logging
  -h, --help                             help for passbolt
      --mfaDelay duration                Delay between MFA Attempts, only used in noninteractive modes (default 10s)
      --mfaMode string                   How to Handle MFA, the following Modes exist: none, interactive-totp and noninteractive-totp (default "interactive-totp")
      --mfaRetrys uint                   How often to retry TOTP Auth, only used in nointeractive modes (default 3)
      --mfaTotpOffset duration           TOTP Generation offset only used in noninteractive-totp mode
      --mfaTotpToken string              Token to generate TOTP's, only used in nointeractive-totp mode
      --serverAddress string             Passbolt Server Address (https://passbolt.example.com)
      --timeout duration                 Timeout for the Context (default 1m0s)
      --tlsClientCert string             Client certificate for mtls
      --tlsClientCertFile string         Client certificate path for mtls
      --tlsClientPrivateKey string       Client private key for mtls
      --tlsClientPrivateKeyFile string   Client private key path for mtls
      --tlsSkipVerify                    Allow servers with self-signed certificates
      --userPassword string              Passbolt User Password
      --userPrivateKey string            Passbolt User Private Key
      --userPrivateKeyFile string        Passbolt User Private Key File, if set then the userPrivateKey will be Overwritten with the File Content
      --workers uint                     Number of Concurrent Workers for Expensive Operations. 0 (default) uses the number of CPU cores
```

### SEE ALSO

* [passbolt configure](passbolt_configure)	 - Configure saves the provided global flags to the Config File
* [passbolt create](passbolt_create)	 - Creates a Passbolt Entity
* [passbolt delete](passbolt_delete)	 - Deletes a Passbolt Entity
* [passbolt exec](passbolt_exec)	 - Run a command with secrets injected into the environment.
* [passbolt export](passbolt_export)	 - Exports Passbolt Data
* [passbolt get](passbolt_get)	 - Gets a Passbolt Entity
* [passbolt list](passbolt_list)	 - Lists Passbolt Entitys
* [passbolt move](passbolt_move)	 - Moves a Passbolt Entity
* [passbolt share](passbolt_share)	 - Shares a Passbolt Entity
* [passbolt update](passbolt_update)	 - Updates a Passbolt Entity
* [passbolt verify](passbolt_verify)	 - Verify Setup the Server Verification

