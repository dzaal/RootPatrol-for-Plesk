# RootPatrol by Microscience

Malware hunting, cleanup and reputation monitoring for every website on a Plesk server.

Extension id: `rootpatrol`. Panel: `/modules/rootpatrol/`. Current version: 2.26.7.

This repository is public and contains the installable packages only. Each release has its own zip.

## Install

The current package is [rootpatrol-2.26.7.zip](https://github.com/dzaal/RootPatrol-for-Plesk/releases/download/v2.26.7/rootpatrol-2.26.7.zip). The same release also includes [rootpatrol.zip](https://github.com/dzaal/RootPatrol-for-Plesk/releases/latest/download/rootpatrol.zip), which is always the newest package.

As root:

```bash
ssh root@your-plesk-server 'plesk bin extension --upgrade-url https://github.com/dzaal/RootPatrol-for-Plesk/releases/latest/download/rootpatrol.zip'
```

The same command installs RootPatrol or upgrades an existing installation. For one version, download `rootpatrol-<version>.zip` from [Releases](https://github.com/dzaal/RootPatrol-for-Plesk/releases) and upload it in Plesk under **Extensions → My Extensions → Upload Extension**.
