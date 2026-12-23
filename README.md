# RootPatrol by Digizaal

Malware hunting, cleanup, uptime and reputation monitoring for every website on a Plesk server.

**[Download the latest version (rootpatrol.zip)](https://github.com/dzaal/RootPatrol-for-Plesk/releases/latest/download/rootpatrol.zip)** · [What's new](https://github.com/dzaal/RootPatrol-for-Plesk/releases/latest) · [All versions](https://github.com/dzaal/RootPatrol-for-Plesk/releases)

Requires Plesk 18.0 or newer on Linux. Extension id: `rootpatrol`.

## Install or upgrade

**In Plesk:** download `rootpatrol.zip` and upload it under **Extensions → My Extensions → Upload Extension**.

**On the command line**, as root on the Plesk server:

```bash
plesk bin extension --upgrade-url https://github.com/dzaal/RootPatrol-for-Plesk/releases/latest/download/rootpatrol.zip
```

The same command installs RootPatrol or upgrades an existing installation. An installed RootPatrol also checks this page for new versions and lets an administrator install them from the panel.

For one specific version, take `rootpatrol-<version>.zip` from that [release](https://github.com/dzaal/RootPatrol-for-Plesk/releases). GitHub's **Code → Download ZIP** button does not give a package that Plesk can install.
