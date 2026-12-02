# pasmcli
pasmcli is a command line tool to manage, control and access secrets with Entrust Secrets Vault.

Entrust Secrets Vault provides centralized secure storage for managing and controlling access to secrets required to access systems and resources. Access to secrets are restricted to authorized applications and users.

You can securely store, manage, and access control secrets such as credentials, API keys, SSH keys, tokens, certificate private keys, and encryption keys. Secrets are managed, controlled and accessed through the pasmcli.

1. pasmcli v1.9, the latest release and the source in this repo, requires Entrust Cryptographic Security Platform (CSP) Vault (formerly KeyControl) version 10.6.1 or later. For an older CSP Vault, download an earlier release from the Releases section; since v1.1, each release's notes state the minimum version it requires.
2. The Secrets Vault must be created by the KeyControl Vault Administrator.
3. To manage the Secrets Vault using the pasmcli, you must be the admin for that Secrets Vault and have the API Login URL for the same.
4. All users authorized to access the Secrets Vault can use the pasmcli with the API Login URL of that Vault (example format: https://\<csp-vault-ip>/vault/1.0/Login/\<vault-id>/)

## Releases

pasmcli for Linux, for each release can be found in Releases section (https://github.com/EntrustCorporation/pasmcli/releases)

## Build instructions

The code in this repo corresponds to the latest released version of pasmcli. In general, to use pasmcli, head over to Releases section to get pre-compiled binaries. If you do plan to build, follow instructions below.
1. Install Go. Building pasmcli v1.9 needed Go 1.26 or later at the time of release. pasmcli/Makefile expects to find go at /usr/local/go/bin/go
2. cd to pasmcli/
3. To build Linux cli binary,
   
   ```$ gmake all```
5. To clean workspace,
   
   ```$ gmake clean```

For more information, see the "Cryptographic Security Platform Vault for Secrets" chapter in the Key Management Systems documentation at https://trustedcare.entrust.com/.
