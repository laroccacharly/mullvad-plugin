# mullvad-exclude breaks while Tailscale runs

With both Mullvad and Tailscale up, programs started through `mullvad-exclude`
can still reach the LAN, but internet connections time out.

## Cause

Two `type route hook output priority mangle` chains run on every outgoing packet:

1. `inet mullvad` `mangle`: matches the `mullvad-exclusions` cgroup and sets
   `ct mark 0x00000f41` and `meta mark 0x6d6f6c65`.
2. Tailscale's `ip mangle OUTPUT`: whenever `meta mark & 0x00ff0000 != 0`, a
   `CONNMARK` rule saves the packet mark into the conntrack mark.
   Mullvad's mark `0x6d6f6c65` has non-zero bits there (`0x6f0000`), so this
   overwrites `0xf41`.

Mullvad's `nat` chain only masquerades on an exact `ct mark 0x00000f41`, so the
packet leaves `eno1` with the tunnel's source address (`10.x`), and replies
never arrive. An `nft monitor trace` shows the packet rerouted to `eno1` but
falling through `inet mullvad nat` with `policy accept`.

`rp_filter` is not the cause: setting `net.ipv4.conf.all.rp_filter=2` changes
nothing.

## Workaround

Set the marks again later, after Tailscale's `CONNMARK` rule. Chains at
`priority dstnat` (-100) run after `mangle` (-150). `tailscale-reroute.nft` and
`cloudflared-reroute.nft` already do this, matching on destination address.

To fix `mullvad-exclude` itself, re-mark its cgroup the same way (untested). The cgroup id
(`5087041` here) comes from the `meta cgroup` rule in `nft list table inet mullvad`.

```nft
table inet mullvad-exclude-fix {
  chain outgoing {
    type route hook output priority dstnat; policy accept;
    meta cgroup 5087041 ct mark set 0x00000f41 meta mark set 0x6d6f6c65;
  }
}
```

Found with Mullvad 2026.5.
