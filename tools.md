**This command provides subcommand as some useful tools.**

```bash
moqsien in [data/projects/go/src/neobox/example]
>>> tools -h                                                            10:52:52
Tools for neobox.

Usage:
   tools [flags]
   tools [command]

Available Commands:
  gc          Start GC manually.
  geo         Get new geoip&geosite files for sing-box&xray-core.
  parse       Parse rawURI as xray-core/sing-box outbound string.
  qcode       Generate QRCode for a chosen proxy.
  raw         Manually dowload rawURIs.
  uuid        Generate UUIDs.

Flags:
  -h, --help   help for tools

Use " tools [command] --help" for more information about a command.

```

- **gc**: Manually triggers off the GC for golang.

- **geo**: Downloads/Updates the geoip/geosite files for xray-core/sing-box.

[geo-files for sing-box](https://github.com/lyc8503/sing-box-rules)

[geo-files for xray-core](https://github.com/Loyalsoldier/v2ray-rules-dat)

- **parse**: Parses the URI of a VPN/Proxy into an outbound string for xray-core/sing-box.

```bash
moqsien in [data/projects/go/src/neobox/example]
>>> tools parse -h                                                      11:02:31
Parse rawURI as xray-core/sing-box outbound string.

Usage:
   tools parse [flags]

Flags:
  -d, --domain    Use tested domains (Only for edgetunnel).
  -h, --help      help for parse
  -s, --singbox   Parse sing-box outbound string.

```

- **qcode**: Generates the QRCode for a specified VPN/Proxy. Then you can scan the QRCode to your android/iOS devices.

```bash
moqsien in [data/projects/go/src/neobox/example]
>>> tools qcode -h                                                      11:03:38
Example: qcode <proxy_index>.

Usage:
   tools qcode [flags]

Flags:
  -d, --domain   Use tested domains[Only for edgetunnels].
  -h, --help     help for qcode

```

- **raw**: Manually downloads/updates the Free VPN List.

- **uuid**: Generates uuids for edge-tunnel or other VPNs you are going to deploy.

```bash
moqsien in [data/projects/go/src/neobox/example]
>>> tools uuid -h                                                       11:04:27
Example: uuid <how-many-uuids-to-generate:Int>.

Usage:
   tools uuid [flags]

Flags:
  -h, --help   help for uuid

```
