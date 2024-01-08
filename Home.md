<p style="" align="center">
  <img src="https://github.com/version-fox/vfox/blob/main/logo.png" alt="Logo" width="250" height="250">
</p>

## Why use VersionFox?

- **cross-platform support** (Windows, Linux, macOS)
- single CLI for multiple languages
- **consistent commands** to manage all your languages
- simple **plugin system** to add support for your language of choice
- shell completion available for common shells (Bash, Zsh, Powershell)
- **it's similar to `asdf-vm`, but offers more simple commands and genuine cross-platform unification.**

## Command Overview

```bash
vfox - VersionFox, a tool for sdk version management
vfox available [<category>]     List all available plugins
vfox add [--alias <sdk-name> --source <url/path> ] <plugin-name>  Add a plugin from offical repository or custom source
vfox remove <sdk-name>          Remove a plugin
vfox update <sdk-name>          Update a plugin
vfox info <sdk-name>            Show plugin info
vfox search <sdk-name>          Search available versions of a SDK
vfox install <sdk-name>@<version> Install the specified version of SDK
vfox uninstall <sdk-name>@<version> Uninstall the specified version of SDK
vfox use <sdk-name>@<version>   Use the specified version of SDK
vfox use <sdk-name>             Select the version to use
vfox list <sdk-name>              List all installed versions of SDK
vfox list                      List all installed versions of all SDKs
vfox current <sdk-name>           Show the current version of SDK
vfox current                   Show the current version of all SDKs
vfox help                      Show this help message
```
