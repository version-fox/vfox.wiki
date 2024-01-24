**VersionFox** supports some custom configurations, such as proxy settings. You just need to edit the `config.yaml` file in `$HOME/.version-fox` directory. (If you are using `vfox` for the first time, an empty `config.yaml` file will be created automatically when you run `vfox` for the first time.)


## Proxy Setting

> Currently only http(s) proxies are supported.

**format**: `http[s]://[username:password@]host:port`
```yaml
proxy:
  enable: false
  url: http://localhost:7890
```