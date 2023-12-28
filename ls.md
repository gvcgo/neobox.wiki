**This command will list all the available VPNs, the status of NeoBox and its verifier/keeper, etc.**

```bash
moqsien in [data/projects/go/src/neobox/example]
>>> ls                                                                                                                    23:01:31
RawList[2710@2023-12-01 10:00:15] vmess[801] vless[1095] trojan[189] ss[579] ssr[46]
Pinged[1345@2023-12-26 20:19:52] vmess[432] vless[717] trojan[53] ss[113] ssr[30]
Final[15@2023-12-26 20:23:01] vmess[1] vless[12] trojan[1] ss[1] ssr[0]
Database: History[13] EdgeTunnel[1] Manually[0]

========================================================================
NeoBox[running @vless://www.visa.com.sg:443 (Mem: 119MiB)] Verifier[completed] Keeper[running]
Inbound: http://127.0.0.1:2019
LogFileDir: /Users/moqsien/data/projects/go/src/neobox/test
========================================================================

  Index  Proxy                                                         Location  RTT     Source
 ‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑‑
  0      vmess://jp.takeshi.wiki:80                                     CZE      1445    verified
  1      vless://104.21.84.180:2083                                     USA      888     verified
  2      vless://104.21.48.84:443                                       USA      1128    verified
  3      vless://join---------to.outline-vpn.cl...:2053                 USA      1088    verified
  4      vless://join---------to.outline-vpn.cl...:8443                 USA      1211    verified
  5      vless://join---------to.outline-vpn.cl...:443                  USA      2373    verified
  6      vless://172.64.111.9:443                                       USA      860     verified
  7      vless://172.67.193.36:8443                                     USA      1517    verified

Press "↑" or "k" to move up, "↓" or "j" to move down, "q" to quit. And "g" to goto first line, "G" to last line.
```

As you see, it is very intuitive.

**Note**:
The indexes in the table of VPNs are the ones you are going to use when restarting a NeoBox Server. See command [restart](https://github.com/moqsien/neobox/wiki/restart).

