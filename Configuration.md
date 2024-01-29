**VersionFox** supports some custom configurations, such as proxy settings. You just need to edit the `config.yaml` file in `$HOME/.version-fox` directory. (If you are using `vfox` for the first time, an empty `config.yaml` file will be created automatically when you run `vfox` for the first time.)


## Proxy Setting (>= v0.2.2)

> Currently only http(s) proxies are supported.

**format**: `http[s]://[username:password@]host:port`
```yaml
proxy:
  enable: false
  url: http://localhost:7890
```

## Storage Setting (>= v0.2.3)

The default SDK cache path is under the user home directory ($HOME/.version-fox/cache) if the following is not configured.

> Make sure the directory has write permissions before configuring it ⚠️ 

```yaml
storage:
  sdkPath: /tmp
```
