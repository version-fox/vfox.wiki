> Scope can only be used in shells configured with Hook. If Hook is not configured, only Session can be used in unik-like environment, and only Global can be used in windows environment.

VersionFox provides the following three scopes:


> **Note :warning: :warning: !!** **Scope priority: Project > Session > Global**

### Global
This will create a `.tool-versions` file in `$HOME/.version-fox/` directory to record the used SDK and its versions.

**Command**: `vfox use -g <sdk-name>[@<version>]`

**Desc**: Valid in global scope

### Project
This will create a `.tool-versions` file in the current directory to record the used SDK and its version.

**Command**: `vfox use -p <sdk-name>[@<version>]`

**Desc**: Valid in the current directory

### Session
This will create a `.tool-versions` file in `$HOME/.version-fox/temp` directory to record the used SDK and its version.

**Command**: `vfox use -s <sdk-name>[@<version>]`

**Desc**: Valid in the current shell session
