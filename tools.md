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

- **parse**: Parses the URI of a VPN/Proxy into an outbound string for xray-core/sing-box.

- **qcode**: Generates the QRCode for a specified VPN/Proxy. Then you can scan the QRCode to your android/iOS devices.

-- **raw**: Manually downloads/updates the Free VPN List.

--**uuid**: Generates uuids for edge-tunnel or other VPNs you are going to deploy.
