doc/passbolt_get_resource_permission.md## passbolt get resource permission

Gets Permissions for a Passbolt Resource

### Synopsis

Gets Permissions for a Passbolt Resource

```
passbolt get resource permission [flags]
```

### Options

```
  -c, --column stringArray   Columns to return, possible Columns:
                             ID, Aco, AcoForeignKey, Aro, AroForeignKey, Type, CreatedTimestamp, ModifiedTimestamp (default [ID,Aco,AcoForeignKey,Aro,AroForeignKey,Type])
  -h, --help                 help for permission
      --id string            id of Resource to Get
```

### Options inherited from parent commands

```
      --config string                    Config File
      --debug                            Enable Debug Logging
  -j, --json                             Output JSON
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

* [passbolt get resource](passbolt_get_resource)	 - Gets a Passbolt Resource

