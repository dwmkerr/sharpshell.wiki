The Server Registration Manager (srm.exe) is a command line tool that allows you to perorm various installation and diagnostic activities for SharpShell servers. You can use srm to install or unisnstall servers, check diagnostic settings and change the SharpShell settings.

### Installing Servers

Install servers with the verb `install`:

    srm install <serverpath>

When a server is installed like this, it will need to be added to the GAC. If you want to install a server from its current location (meaning it does not needed to be added to the GAC), use the `-codebase` flag.

    srm install <serverpath> -codebase

### Uninstalling Servers

To uninstall a server, just use the `uninstall` verb:

   srm uninstall <serverpath>

### Showing SharpShell Config

SharpShell config is stored locally in the registry. It is only used for diagnostic purposes, typically SharpShell config will not be present unless diagnosing issues. Show current config with:

   srm config

### Setting SharpShell Config

Set SharpShell settings with the verb `config`:

   srm config <setting> <value>

The following settings are supported:

| Setting            | Value                              |
|--------------------|------------------------------------|
| LoggingMode        | Disabled, Debug, EventLog, File    | 
| LogPath            | *Any file path*                    | 

Currently, all SharpShell settings are related to Diagnostics, hit the [[Debugging & Diagnostics]] wiki page for more details.