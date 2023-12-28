**Welcome to the neobox wiki!**

***

### 1. What's NeoBox?
[**NeoBox**](https://github.com/moqsien/neobox) is a cmdline tool for **Free VPNs Solutions**.

It has a very powerful interactive shell as client/TUI.

The commands provided by interactive shell are very intuitive.

### 2. Main features.

- Provide free VPNs collected from Internet.
- Filter and test free VPNs.
- Add your own vpn manually.
- With cloudflare edge-tunnel and Wireguard/Warp+ including IP/domain selections supported.
- With QRCode supported.
- With protocols including vmess/vless/shadowsocks/trojan/wireguard supported.
- With global/system proxy supported.
- Switch between [**xray-core**](https://github.com/XTLS/Xray-core) (**by default**) and [**sing-box**](https://github.com/SagerNet/sing-box).
- And more.

### 3. Explains to commands.
An overview of available commands.

```bash
moqsien in [data/projects/go/src/neobox/example]
>>> -h                                                                  09:28:08
This is an interactive shell powered by gshell.

Usage:
   [command]

gshell commands:
  cf          Cloudflare related CLIs.
  exit        Exit gshell.
  help        Help about any command
  ls          Show list of proxies/vpns and neobox running status.
  manual      Manually added proxies/vpns.
  restart     Restart the running neobox server with a chosen proxy/vpn.
  setup       Setup for neobox.
  start       Start a neobox client.
  stop        Stop neobox client.
  tools       Tools for neobox.
  vf          Verifier related CLIs.

Flags:
  -h, --help   help for this command

Use " [command] --help" for more information about a command.

```

- [cf](https://github.com/moqsien/neobox/wiki/cf): cloudflare related VPNs/Proxies.
- [ls](https://github.com/moqsien/neobox/wiki/ls): shows VPN/Proxy list, the status of NeoBox, etc.
- [manual](https://github.com/moqsien/neobox/wiki/manual): adds your own VPNs except for edge-tunnels.
- [restart](https://github.com/moqsien/neobox/wiki/restart): restarts NeoBox Server.
- [setup](https://github.com/moqsien/neobox/wiki/setup): does some setups for NeoBox.
- [start](https://github.com/moqsien/neobox/wiki/start): starts NeoBox Server, this is already covered by **"restart"**.
- [stop](https://github.com/moqsien/neobox/wiki/stop): stops everything that NeoBox runs.
- [tools](https://github.com/moqsien/neobox/wiki/tools): provides some useful tools.
- [vf](https://github.com/moqsien/neobox/wiki/vf): verifier for Free VPNs.


