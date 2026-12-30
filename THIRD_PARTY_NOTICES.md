# Third-Party Notices

AnyRoute includes open-source networking and utility libraries. Full license texts are also bundled inside the app under **Settings → About → Open Source Licenses**.

## Modified MPL-2.0 Component: Xray-core

- **Upstream project:** [XTLS/Xray-core](https://github.com/XTLS/Xray-core)
- **Base version:** `v26.3.27` (`github.com/xtls/xray-core v1.260327.0`)
- **License:** Mozilla Public License 2.0 (MPL-2.0)

AnyRoute maintains local modifications to Xray-core to remove GPL-licensed dependencies (`sagernet/sing*`) and add client-side fixes and observer hooks. The modified files remain licensed under MPL-2.0.

### Summary of modified / added files

- `proxy/shadowsocks_2022/outbound.go`, `client.go`, `client_test.go` (rewritten client without `sing`)
- `proxy/hysteria/frag.go`, `frag_test.go` (fragment buffer copy fix)
- `transport/internet/hysteria/udphop/conn.go`, `conn_test.go` (default hop interval unit fix)
- `proxy/socks/client.go`, `client_nat_test.go` (UDP ASSOCIATE NAT address handling)
- `proxy/shadowsocks/config.proto`, `config.pb.go`, `client.go`, `uot.go`, `infra/conf/shadowsocks.go` (UDP over TCP v2 for classic ciphers)
- `proxy/wireguard/client.go`, `bind.go`, `tun_linux.go`, `udpfan/`, `udpfan_test.go`, `close_test.go` (socket fan-out and close safety)
- `transport/internet/control_func.go`, `system_dialer.go`, `system_listener.go` (socket control hook)
- `app/proxyman/outbound/handler.go` (removed server-side UDP over TCP)
- `app/dispatcher/observer.go`, `default.go` (connection observer hook)
- `app/dns/dns.go` (DNS lookup observer hook)
- `features/dns/localdns/client.go` (DNS error propagation)
- `proxy/tun/handler.go`, `stack_gvisor.go`, `stack_gvisor_endpoint.go`, `stack_gvisor_ipv6_test.go`, `tun_linux.go`, `tun_windows.go`, `app/proxyman/inbound/always.go`, `core/xray.go` (TUN shutdown and IPv6 fallback handling)

Removed components: `common/singbridge`, Shadowsocks 2022 inbounds, `testing/scenarios`, `transport/internet/system_listener_test.go`.

Corresponding modified MPL-2.0 source archives will be published alongside binary releases in [GitHub Releases](https://github.com/luckico/AnyRoute-Release/releases), or may be requested via **support@anyroute.dev**.

## Major Core Dependencies

| Component | Module |
| --- | --- |
| AmneziaWG | `github.com/amnezia-vpn/amneziawg-go/v3` |
| WireGuard | `golang.zx2c4.com/wireguard` |
| Tailscale | `tailscale.com` |
| gVisor | `gvisor.dev/gvisor` |
| NaiveProxy | `github.com/metacubex/naiveproxy-go` |
| quic-go (apernet) | `github.com/apernet/quic-go` |
| uTLS | `github.com/refraction-networking/utls` |
| miekg/dns | `github.com/miekg/dns` |
| goja | `github.com/dop251/goja` |
| juju/ratelimit | `github.com/juju/ratelimit` (LGPLv3) |

Full transitive dependency license texts are included in the app (`Open Source Licenses`).
