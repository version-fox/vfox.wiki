# 1.Feature Difference
|Platform support| VersionFox | asdf-vm |
| --- | --- | --- |
| Windows | ✅ | ❌ |
| Linux | ✅ | ✅ |
| macOS | ✅ | ✅ |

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
| Fish | ⌛️ | ✅ |

|Plugin Feature| VersionFox | asdf-vm |
| --- | --- | --- |
| Official Plugin Repository | ✅ | ✅ |
| Remote Plugin | ✅ | ✅|
| Local Plugin | ✅ | ❌|
| Git Dependency | ❌ | ✅|

# 2. Performance Differences
> We use [hyperfine](https://github.com/sharkdp/hyperfine) for benchmarking.

**Prerequisites**:
- node 21.5.0
- node 21.4.0

<img width="905" alt="image" src="https://github.com/version-fox/vfox/assets/40265686/20170958-118b-44a0-9174-689fe6b13d4c">

## 2.1 Switch Version (2.6X Faster)

> Since VersionFox utilizes the shell's hook mechanism to switch environments, it essentially executes two commands.
But you don't need to do the latter when you use it!

<img width="905" alt="image" src="https://github.com/version-fox/vfox/assets/40265686/68c616a1-329c-4906-afd4-07428c68d600">


## 2.2 List installed versions (7.8X Faster)
<img width="905" alt="image" src="https://github.com/version-fox/vfox/assets/40265686/5a1910db-5fd1-400f-851a-35777beb26ca">

## 2.3 Display current version set (10X Faster)
<img width="905" alt="image" src="https://github.com/version-fox/vfox/assets/40265686/e84e1722-1e81-46df-8388-386e0f45b9a3">

