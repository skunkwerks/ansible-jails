VNET example
============

Nested VNET jails on one FreeBSD host. The jail host runs a single jail,
outer, with its own network stack. Inside outer, the same role builds a
bridge, NAT, and three child jails, inner1 to inner3. The jail host only
sees outer, and the inner jails only see outer's network.

```
                         internet
                             |
                     igb0 (default route)
   jailhost  +---------------+----------------------------------+
             |  pf NAT        bridge100  192.168.100.1/24       |
             |                           fd00:192:168:100::1/64 |
             |                    |                             |
             |                 epair1a                          |
             +--------------------|-----------------------------+
   outer     +-----------------epair1b  192.168.100.2/24 -------+
             |  pf NAT                  fd00:192:168:100::2/64  |
             |                                                  |
             |  bridge0  192.168.200.1/24                       |
             |           fd00:192:168:200::1/64                 |
             |      |            |            |                 |
             |   epair11a     epair12a     epair13a             |
             +------|------------|------------|-----------------+
                 epair11b     epair12b     epair13b
                  inner1       inner2       inner3
                   .11          .12          .13
```

| jail         | interface | IPv4              | IPv6                    |
|--------------|-----------|-------------------|-------------------------|
| jailhost     | bridge100 | 192.168.100.1/24  | fd00:192:168:100::1/64  |
| outer        | epair1b   | 192.168.100.2/24  | fd00:192:168:100::2/64  |
| outer        | bridge0   | 192.168.200.1/24  | fd00:192:168:200::1/64  |
| outer.inner1 | epair11b  | 192.168.200.11/24 | fd00:192:168:200::11/64 |
| outer.inner2 | epair12b  | 192.168.200.12/24 | fd00:192:168:200::12/64 |
| outer.inner3 | epair13b  | 192.168.200.13/24 | fd00:192:168:200::13/64 |

Traffic from an inner jail is translated twice: by pf inside outer, to
outer's address on epair1b, and again by pf on the jail host. The
`fd00::/8` prefixes are the IPv6 equivalent of RFC1918 space (RFC 4193).
A real deployment should pick random `fd` prefixes.

The host bridge is `bridge100` rather than `bridge0`, as podman and other
tools often take `bridge0` and rename it, `cni-podman0` for example. A
renamed interface keeps its unit number, so `bridge0` then cannot be
created even though `ifconfig bridge0` says it does not exist. Inside
outer there is no such problem, it has its own interfaces.

Requirements
------------

The jail host is a VM or similar, where the playbook may change the
network and firewall freely:

- FreeBSD 14 or later, with a ZFS pool called `zroot`
- `lang/python3`, and `security/sudo` or `security/doas` unless you log
    in as root
- an IPv4 default route, and an IPv6 one for the IPv6 test
- `if_bridge`, `if_epair` and `pf` loaded, or loadable by the role. A
    jail cannot load kernel modules, so outer relies on the host's
- no `/etc/pf.conf`, so the role can create one. If there is one, add the
    three anchor lines from the main README first

The controller needs `sysutils/ansible`, `net/py-netaddr` and
`sysutils/ansible-sshjail`.

Files
-----

- `ansible.cfg`: finds the role in this checkout, and turns on become
- `inventory.yml`: the jail host. Change `ansible_ssh_host`
- `group_vars/all.yml`: login user, python and resolvers, shared with
    the jails, which the role adds to the inventory as it goes
- `host_vars/jailhost.yml`: bridge100, NAT, and the outer jail
- `group_vars/outer.yml`: what the role builds inside outer
- `site.yml`: three plays, one per level, then tests from inside each
    inner jail

Running it
----------

```
cd examples/vnet
ansible-playbook site.yml
```

If you log in as root, add `-e ansible_user=root`. To build the jails
from a release other than the host's, add `-e jails_target=15.1-RELEASE`.

The first play, on the jail host:

- creates `zroot/outer` with `jailed=on`, for outer to use
- creates `bridge100`, turns on forwarding, and sets up pf NAT
- builds a template and starts outer on `bridge100`. `zfs jail` hands
    `zroot/outer` to outer when it starts

The second play runs the same role inside outer, over sshjail:

- builds outer's own template under `zroot/outer/jails`, mounted at
    `/jails` inside outer
- creates `bridge0` and pf NAT inside outer's network stack
- starts inner1 to inner3 as children of outer. The role names them
    `outer.inner1@<host>`, which is how the jail host's `jls` and sshjail
    know them

The third play logs in to each inner jail and checks that it can reach
the other inner jails, outer, and the jail host, ping `9.9.9.9`, resolve
a name, fetch over HTTPS, and ping `2620:fe::fe` over IPv6. The last
check fails if the jail host has no IPv6 upstream.

Running it again changes nothing.

What outer is allowed to do
---------------------------

outer runs jail(8) and pkg itself, so `host_vars/jailhost.yml` gives it
more than a normal jail through `tunables`:

- `children.max = 3`, room for the inner jails
- `allow.mount.devfs`, `allow.mount.fdescfs` and `allow.mount.tmpfs`, so
    it can mount what the inner jails mount
- `allow.chflags` and `securelevel = 0`, as pkg sets the `schg` flag on
    files such as `libc.so.7` when outer builds its template
- `daemons: [zfs]`, so outer mounts its datasets at boot, and then its
    own jail service starts the inner jails

The inner jails run at securelevel 2, with no children. VNET jails use
devfs ruleset 5, which shows `/dev/pf` and `/dev/zfs`, so outer has its
own pf, separate from the jail host's.

Looking around
--------------

On the jail host:

```
jls -h name parent vnet children.max securelevel
ifconfig bridge100                      # only epair1a
pfctl -a jails -sn                      # NAT for 192.168.100.0/24
jexec outer ifconfig -l                 # bridge0, epair1b, epair11a-13a
jexec outer pfctl -a jails -sn          # NAT for 192.168.200.0/24
jexec outer.inner1 netstat -rn          # default routes via outer
jexec outer service jail restart inner2
```
