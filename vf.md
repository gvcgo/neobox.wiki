**This command provides subcommands for the management of NeoBox's verifier.**

So, what is a verifier?

Actually, the verifier is sepcially designed for Free VPNs/Proxies. It will use a free VPN/Proxy to send request to google.com, and then decide whether the VPN/Proxy is usable.

To achieve faster completion, the verifier uses as many goroutines as possible. So, it is you decision to enable it or not, just in case this may cause **high CPU/Memory usage** for a moment.

```bash
moqsien in [data/projects/go/src/neobox/example]
>>> vf -h                                                               11:06:37
Verifier related CLIs.

Usage:
   vf [flags]
   vf [command]

Available Commands:
  cron        Set cron time for verifier.
  ping        Get status of the verifier.
  start       Start the verifier manually.
  toggle      Toggle verfier status.

Flags:
  -h, --help   help for vf

Use " vf [command] --help" for more information about a command.

```