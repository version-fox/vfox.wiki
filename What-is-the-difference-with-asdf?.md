# 1.Feature Difference
|Platform support| VersionFox | asdf-vm |
| --- | --- | --- |
| Windows | ✅ | ❌ |
| Linux | ✅ | ✅ |
| macOS | ✅ | ✅ |

> [About the use of scope](https://github.com/version-fox/vfox/wiki/About-the-use-of-scope)

|Scope support| VersionFox | asdf-vm ||
| --- | --- | --- | --- |
| Session | ✅ | ❌ | Only valid within the current shell session |
| Global | ✅ | ✅ | Valid globally |
| Project | ✅ | ✅(Local) | Only valid in the current directory |

|Shell support| VersionFox | asdf-vm |
| --- | --- | --- |
| Powershell | ✅ | ✅ |
| Cmd | ✅ | ❌ |
| Bash | ✅ | ✅ |
| Zsh | ✅ | ✅ |
| Fish | ✅ | ✅ |

|Plugin Feature| VersionFox | asdf-vm |
| --- | --- | --- |
| Official Plugin Repository | ✅ | ✅ |
| Remote Plugin | ✅ | ✅|
| Local Plugin | ✅ | ❌|
| Git Dependency | ❌ | ✅|

|Dependency| VersionFox | asdf-vm |
| --- | --- | --- |
| git | ❌ | ✅ |
| curl | ❌ | ✅|
| coreutils | ❌ | ✅|

# 2. Performance Differences
> We use [hyperfine](https://github.com/sharkdp/hyperfine) for benchmarking.

**Prerequisites**:
- node 21.5.0
- node 21.4.0

<img width="905" alt="image" src="https://github.com/version-fox/vfox/assets/40265686/20170958-118b-44a0-9174-689fe6b13d4c">

## 2.1 Switch Version (5X Faster)

<img width="905" alt="image" src="https://github.com/version-fox/vfox/assets/40265686/7e262bb3-8164-4d9c-a8d2-da65564b9b9c">


## 2.2 List installed versions (7.8X Faster)
<img width="905" alt="image" src="https://github.com/version-fox/vfox/assets/40265686/5a1910db-5fd1-400f-851a-35777beb26ca">

## 2.3 Display current version set (10X Faster)
<img width="905" alt="image" src="https://github.com/version-fox/vfox/assets/40265686/e84e1722-1e81-46df-8388-386e0f45b9a3">

