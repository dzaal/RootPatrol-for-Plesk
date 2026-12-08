# RootPatrol by Microscience

Malware hunting, cleanup and reputation monitoring for every website on a Plesk server.

Extension id: `rootpatrol`. Panel: `/modules/rootpatrol/`. Current version: 2.26.8.

## Install

Every release has its own package on the public repository [dzaal/RootPatrol-for-Plesk](https://github.com/dzaal/RootPatrol-for-Plesk/releases). The current package is [rootpatrol-2.26.8.zip](https://github.com/dzaal/RootPatrol-for-Plesk/releases/download/v2.26.8/rootpatrol-2.26.8.zip). The same release also includes [rootpatrol.zip](https://github.com/dzaal/RootPatrol-for-Plesk/releases/latest/download/rootpatrol.zip). That address stays the same when a new version is published.

As root:

```bash
ssh root@your-plesk-server 'plesk bin extension --upgrade-url https://github.com/dzaal/RootPatrol-for-Plesk/releases/latest/download/rootpatrol.zip'
```

The same command installs RootPatrol or upgrades an existing installation. For one version, download `rootpatrol-<version>.zip` from that release and upload it in Plesk under **Extensions → My Extensions → Upload Extension**. GitHub's **Code → Download ZIP** button is source code, which Plesk cannot install.
