## Installation

### macOS

On macOS, you can use Homebrew to quickly install `vfox`:

```bash
$ brew tap version-fox/tap
$ brew install vfox
```

If Homebrew is not installed, you can download the binary directly:

```bash
$ curl -sSL https://raw.githubusercontent.com/version-fox/vfox/main/install.sh | bash
```

### Linux

- Install with APT

  <details><summary><code>sudo apt install vfox</code></summary>

  ```sh
   echo "deb [trusted=yes] https://apt.fury.io/versionfox/ /" | sudo tee /etc/apt/sources.list.d/versionfox.list
   sudo apt-get update
   sudo apt-get install vfox
  ```

  </details>
  
- Install with YUM

  <details><summary><code>sudo apt install vfox</code></summary>

   ```sh
    echo '[vfox]
   name=VersionFox Repo
   baseurl=https://yum.fury.io/versionfox/
   enabled=1
   gpgcheck=0' | sudo tee /etc/yum.repos.d/trzsz.repo

    sudo yum install vfox
    ```

  </details>

others, you can download the binary directly:
```bash
$ curl -sSL https://raw.githubusercontent.com/version-fox/vfox/main/install.sh | bash
```

### Windows

For Windows users, please follow the steps below to install:

1. Navigate to the [Releases](https://github.com/version-fox/vfox/releases) page of this repository.
2. Download the latest `setup.exe` file.
3. Once the download is complete, double-click the `setup.exe` file to start the installation process.
4. Follow the prompts in the installation wizard to complete the installation.

Please ensure that you have the necessary permissions to install software on your machine.

## Hook vfox into your shell (pick the right one for your shell):
```bash
echo 'eval "$(vfox activate bash)"' >> ~/.bashrc
echo 'eval "$(vfox activate zsh)"' >> ~/.zshrc
echo 'vfox activate fish | source' >> ~/.config/fish/config.fish

Add the following line to your $PROFILE:
Invoke-Expression "$(vfox activate pwsh)"
```

## Usage

### Demo

[![asciicast](https://asciinema.org/a/630778.svg)](https://asciinema.org/a/630778)

### 0. List Available Plugins
**Command** : `vfox available [<category>]`
```bash
$ vfox available
Name                     Version         Author          Description
flutter/flutter          0.0.1           Han Li          flutter plugin, support for getting stable, dev, beta version
java/adoptium-jdk        0.0.1           aooohan         Adoptium JDK
...

Please use vfox add <plugin name> to install plugin
```
VersionFox maintains a centralized official plugin repository, which houses all the supported plugins. 
You can use a specific command to check the currently supported plugins.

> NOTE: The naming convention for these plugins is divided into two parts: the category and the plugin name, separated by a slash (/).

### 1. Install Plugin (SDK)

In VersionFox, plugins are SDKs, and SDKs are plugins. So, before using them, you need to install the corresponding
plugin. 

VersionFox supports the installation of both official and custom plugins.

 - `vfox add [--alias <sdk-name>] <plugin-name>`: This command installs a plugin from the official repository. An alias for the plugin can also be set.

 - `vfox add [--source <url/path>]`: This command installs a plugin from a specified path or URL and assigns it a name.

```bash
$ vfox add --alias node nodejs/nodejs
Adding plugin from https://raw.githubusercontent.com/version-fox/version-fox-plugins/main/nodejs/nodejs.lua...
Checking plugin...
Plugin info:
Name    -> nodejs
Author  -> Lihan
Version -> 0.0.1
Path    -> /${HOME}/.version-fox/plugins/nodejs.lua
Add node plugin successfully! 
Please use `vfox install nodejs@<version>` to install the version you need.
```

VersionFox has no restrictions on the installation sources of plug-ins that means you can add your custom plugins
or use plugins shared by others. 

```bash
$ vfox add --source https://raw.githubusercontent.com/version-fox/version-fox-plugins/main/nodejs/nodejs.lua custom-node
Adding plugin from https://raw.githubusercontent.com/version-fox/version-fox-plugins/main/nodejs/nodejs.lua...
Checking plugin...
Plugin info:
Name    -> nodejs
Author  -> Lihan
Version -> 0.0.1
Path    -> /${HOME}/.version-fox/plugins/custom-node.lua
Add custom-node plugin successfully! 
Please use `vfox install custom-node@<version>` to install the version you need.
```

### 2. Get Available Versions of SDK

After installing the corresponding plugin, you can use the `vfox search <sdk-name>` command to get the available versions
of that SDK. For example:

```bash
$ vfox search nodejs
Please select a version of nodejs [type to search]: 
->  v21.4.0 [npm v10.2.4]
   ...
   v20.10.0 (LTS) [npm v10.2.3]
   v20.9.0 (LTS) [npm v10.1.0]
   ...
   v20.1.0 [npm v9.6.4] v20.0.0 [npm v9.6.4]
Press ↑/↓ to select and press ←/→ to page, and press Enter to confirm

```

Here, you can use the up and down arrow keys to select the version you want to install, and then press Enter to confirm
your choice. If you want to view more versions, you can use the left and right arrow keys to navigate.

### 3. Install SDK

VersionFox provides two ways to install SDKs:

1. Similar to the previous step, use the `vfox search <sdk-name>` command to get the available versions of the SDK. Use
   the
   arrow keys to select the target version and press Enter to confirm your choice.
2. Use the `vfox install <sdk-name>@<version>` or `vfox i <sdk-name>@<version>` command to directly install the specified
   version of the SDK. For example:

```bash
$ vfox install nodejs@20.10.0
Installing nodejs@20.10.0...
Downloading... 100% [===========] (6.7 MB/s)        
Unpacking ${HOME}/.version-fox/cache/node/node-v20.10.0-darwin-x64.tar.gz...
Install nodejs@20.10.0 success! 
Please use vfox use nodejs@20.10.0 to use it.
```

Regardless of the platform, VersionFox will install SDKs in a unified directory `${HOME}/.version-fox/cache`, divided
by `<sdk-name>`. Here is the directory structure:

```bash
    ${HOME}/.version-fox/cache
    ├── nodejs
    │   ├── v20.10.0
    │   ├── v18.10.0
    ├── java
    │   ├── v11.0.12
    │   ├── v8.0.302
    ....
```

### 4. Use or Switch SDK Version

1. Use the `vfox use <sdk-name>@<version>` command to use the specified version of the SDK. For example:
    ```bash
    $ vfox use nodejs@20.10.0
    Now using nodejs@20.10.0
    ```
2. Use the `vfox use <sdk-name>` command to list all installed versions. You can use the up and down arrow keys to select
   or directly enter the version number for fuzzy search. Then, press Enter to confirm your choice. For example:
    ```bash
    $ vfox use node
    Please select a version of node [type to search]: 
       8.16.2
    -> 20.10.0
    Now using nodejs@20.10.0
    ```

This is one of the most frequently used commands! If you find the command too long, you can use `vfox u <sdk-name>` as a
shortcut. Congratulations, you have successfully installed and used the version you want! The commands are universal
across all platforms, and you don't need to remember different commands for different platforms!

## More Commands

Of course, VersionFox offers more features!

### Uninstall Specific SDK Version

Command: `vfox uninstall <sdk-name>@<version>` or `vfox un <sdk-name>@<version>`

```bash
$ vfox un nodejs@20.10.0
Uninstall nodejs@20.10.0 success!
```

### View Installed SDK Versions

#### List Versions of a Specific SDK

Command: `vfox list <sdk-name>` or `vfox ls <sdk-name>`

```bash
$ vfox ls nodejs
-> 20.10.0 (current)
-> 18.10.0
...
```

#### List Versions of All SDKs

Command: `vfox list` or `vfox ls`

```bash
$ vfox ls
All installed sdk versions
└─┬nodejs
  ├──v8.16.2
  └──v20.10.0
└─┬java
  ├──v8.0.302
  └──v11.0.12
...
```

### View Current SDK Version

#### Current Version of a Specific SDK

Command : `vfox current <sdk-name>` or `vfox c <sdk-name>`

```bash
$ vfox c nodejs
-> v20.10.0
```

#### Current Versions of All SDKs

Command: `vfox current` or `vfox c`

```bash
$ vfox c
nodejs -> v20.10.0
java -> v11.0.12
```

### View Plugin Information

Command: `vfox info <sdk-name>`

```bash
$ vfox info nodejs
```

### Remove Plugin

Command: `vfox remove <sdk-name>`

```bash
$ vfox remove nodejs
```

### Update Plugin

Command: `vfox update <sdk-name>`

```bash
$ vfox update nodejs
```