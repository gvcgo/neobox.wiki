**This command provides operations for your own VPNs.**

If you have deployed your own VPN, you can add it to NeoBox by using URI.

**Note**: **Edge-tunnel** from cloudflare is added through command [cf](https://github.com/moqsien/neobox/wiki/cf), not this one. However, you can remove an edge-tunnel by using the **"manual remove"** subcommand.

```bash
moqsien in [data/projects/go/src/neobox/example]
>>> manual -h                                                           09:52:26
Manually added proxies.

Usage:
   manual [flags]
   manual [command]

Available Commands:
  add         Add proxies to neobox mannually.
  remove      Remove a manually added proxy(edgetunnel included).

Flags:
  -h, --help   help for manual

Use " manual [command] --help" for more information about a command.

```