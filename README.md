# pasmcli
pasmcli is a command line tool to manage, control and access secrets with Entrust Secrets Vault.

Entrust Secrets Vault provides centralized secure storage for managing and controlling access to secrets required to access systems and resources. Access to secrets are restricted to authorized applications and users.

You can securely store, manage, and access control secrets such as credentials, API keys, SSH keys, tokens, certificate private keys, and encryption keys. Secrets are managed, controlled and accessed through the pasmcli.

1. The pasmcli requires Entrust Cryptographic Security Platform (CSP) Vault version 10.6.1 or later.
2. The Secrets Vault must be created by the KeyControl Vault Administrator.
3. To manage the Secrets Vault using the pasmcli, you must be the admin for that Secrets Vault and have the API Login URL for the same.
4. All users authorized to access the Secrets Vault can use the pasmcli with the API Login URL of that Vault (example format: https://\<csp-vault-ip>/vault/1.0/Login/\<vault-id>/)

## Releases

pasmcli for Linux, for each release can be found in Releases section (https://github.com/EntrustCorporation/pasmcli/releases)

## Build instructions

The code in this repo corresponds to the latest released version of pasmcli. In general, to use pasmcli, head over to Releases section to get pre-compiled binaries. If you do plan to build, follow instructions below.
1. Install Go 1.26 or later. pasmcli/Makefile expects to find go at /usr/local/go/bin/go
2. cd to pasmcli/
3. To build Linux cli binary,
   
   ```$ gmake all```
5. To clean workspace,
   
   ```$ gmake clean```

For more information, see the "Cryptographic Security Platform Vault for Secrets" chapter in the Key Management Systems documentation at https://trustedcare.entrust.com/.
