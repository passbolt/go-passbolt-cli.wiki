doc/passbolt_list.md## passbolt list

Lists Passbolt Entitys

### Synopsis

Lists Passbolt Entitys

### Options

```
      --filter string   Define a CEl expression as filter for any list commands. In the expression, all available columns of subcommand can be used (see -c/--column).
                        See also CEl specifications under https://github.com/google/cel-spec.
                        Examples:
                        	--filter '(Name == "SomeName" || matches(Name, "RegExpr")) && URI.startsWith("https://auth.")'
                        	--filter 'Username == "User" && CreatedTimestamp > timestamp("2022-06-10T00:00:00.000-00:00")'
  -h, --help            help for list
  -j, --json            Output JSON
```

### Options inherited from parent commands

```
      --config string                    Config File
      --debug                            Enable Debug Logging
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

* [passbolt](passbolt)	 - A CLI tool to interact with Passbolt.
* [passbolt list folder](passbolt_list_folder)	 - Lists Passbolt Folders
* [passbolt list group](passbolt_list_group)	 - Lists Passbolt Groups
* [passbolt list resource](passbolt_list_resource)	 - Lists Passbolt Resources
* [passbolt list user](passbolt_list_user)	 - Lists Passbolt Users

