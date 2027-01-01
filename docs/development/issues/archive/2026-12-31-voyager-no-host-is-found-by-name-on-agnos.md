# On AGNOS no host is found by its name: the lookup needs AGNOS's own UDP calls, and its nameserver from the kernel — fixed (1.15.0)

**Resolved:** ✅ sandhi 1.15.0 (2027-01-01): on AGNOS the lookup is the stdlib's, over AGNOS's own UDP calls. See *Resolution* at the end.
**Status when filed:** 🟡 **OPEN**
**Filed:** 2026-12-31
**Reporter:** voyager (a web browser in Cyrius, begun today)
**Severity:** High on AGNOS: every request to a host by name fails there, http and https alike. No other system is affected.
**Version checked:** run with sandhi 1.14.10 (as folded into cyrius 6.7.24) on agnos 1.59.1 in QEMU, with a virtio network card
and QEMU's user network. Read in the code of 1.14.16, where `_sandhi_resolve_ns_open` and
`_sandhi_resolve_read_resolv_conf_a` do the same. Line numbers are those of 1.14.16.

## What happens (measured)

In one boot, one after the other:

| Program | Answer |
|---|---|
| `whirl https://example.com` (it finds names with taar) | the page |
| voyager, `sandhi_http_get_auto_a` on `https://example.com` | `SANDHI_ERR_DISCOVERY`, after about 20 ms |
| the same on `http://example.com` | `SANDHI_ERR_DISCOVERY` |
| the same on `http://10.0.2.2:<port>/`, an address | 200, the page |
| voyager with `sandhi_client_set_resolver` and taar's lookup, `https://example.com` | 200 in 336 ms, TLS and certificate checked |

So the connection, HTTP and TLS are all right on AGNOS. Only the lookup is not.

## Why: two causes, one behind the other

1. **There is no BSD UDP socket on AGNOS.** `_sandhi_resolve_ns_open` (`src/net/resolve.cyr`) calls `udp_socket()`, which on
   AGNOS always answers `Err(1)`; the stdlib says there: "use sys_udp_bind/send/recv/unbind (#51-#54) on agnos"
   (`lib/net.cyr`). So no query is ever sent.
2. **AGNOS has no `/etc/resolv.conf`.** Its nameserver is in the DHCP lease, which the kernel holds: `net_config`#61, field 3
   (`sys_net_config(3)`, packed as the other fields). sandhi would ask 127.0.0.1, where nothing answers.
   ⚠ With an `/etc/resolv.conf` put on the disk by hand it fails just the same, because of 1.

taar has both, for AGNOS and for Linux: `_taar_plat_dns_server()` and its UDP calls, and `_taar_resolv_choose` for the order
(the kernel's lease, then the file, then a fallback).

## Asked

That `sandhi_resolve_ipv4` finds a name on AGNOS, with its answers checked as they are elsewhere (the random id, the
question, the CNAME chain). Two ways:

- **In the stdlib**, and sandhi calls it there: `net_resolve_ipv4` has the same gap, and every program that uses it has as
  well. Filed in cyrius as `docs/development/issues/2026-12-31-net-resolve-ipv4-asks-no-nameserver-on-agnos.md`.
- **In sandhi**, with an AGNOS half of `_sandhi_resolve_ns_open` and its send and receive.

No AAAA there: agnos has no IPv6.

⚠ **Byte order, for whoever takes the address from the kernel or from taar.** taar has 10.0.2.3 as 0x0A000203, the stdlib and
sandhi as 0x0302000A. voyager got that wrong first: the lookup worked, and the connection ran into its 8 seconds.

## Until then

voyager installs a lookup of its own on AGNOS (`src/fetch.cyr`, `vf_lookup`), with taar behind it. It goes when this is closed.
The other programs that use sandhi and run on AGNOS have the same gap wherever they reach a host by name and not by
address or over the loopback.

## Reproduce

On an agnos image with a network card, from a program built with `cyrius build --agnos`:

```
fn main() {
    alloc_init();
    var r = sandhi_http_get("http://example.com/", 0);
    print_num(sandhi_http_status(r));               # 0
    print_num(sandhi_http_err_kind(r));             # 8, SANDHI_ERR_DISCOVERY
    return 0;
}
var r = main();
sys_exit_group(r);
```

Or with voyager's harness, which boots the image: `python3 scripts/agnos-test.py text`, after taking `vf_lookup` out.

## Resolution (1.15.0)

`net_resolve_ipv4_ms` of cyrius 6.8.8 asks there, and sandhi calls it on AGNOS as it does on Windows. The nameserver is the one
that the kernel has from its DHCP lease, or the one in `/etc/resolv.conf` when it has none, and `total_ms` bounds the lookup. No
IPv6 address is looked up there, for AGNOS has no IPv6.

Checked against cyrius's scripted fake kernel: a lookup was -1 with no call made, and now finds the address and dials it. With a
nameserver that says nothing the request ends as `SANDHI_ERR_TIMEOUT`. It was not run on a booted AGNOS.

It reaches voyager once a cyrius release re-vendors `lib/sandhi.cyr` from the 1.15.0 `dist/sandhi.cyr`; cyrius 6.8.9 is to do that.
