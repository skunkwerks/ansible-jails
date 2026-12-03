ansible-jails
=============

ansible-jails is a FreeBSD-specific jails management tool, targeted
specifically for immutable jail management, based off poudriere images,
with permanent data held in zfs datasets.

In most deployments there will be load balancers that provide continuous
service availability, even if a given jail is temporarily down for
upgrades and maintenance.

There are two main modes for this role:

- a constrained deployment, where immutable jail templates are built
    via [`poudriere-image(8)`](https://man.freebsd.org/poudriere-image)
    with `-t tar` option, and jails do not need any external access
- a permissive deployment, where jails can access pkg.FreeBSD.org directly

If you build a custom image, make sure you have these packages included:

    - lang/python3
    - ports-mgmt/pkg

The minimal image required is simply the standard FreeBSD `base.txz`
tarball, for your appropriate release and architecture.

See Usage section below for jail layout and general tips.

Bugs
----

The `/etc/rc.conf.d/jail` file does not remove jails that are no longer
in use, or have been removed from the playbook, from the `jail_list`
variable. This is a trade-off between having an accurate list of jails,
versus being able to deploy jails in parallel, across different plays.

History
-------

- 2.5.0: add VNET jails
    - `vnet: <bridge>` jails get an epair per interface, made by jail(8)
    - `vnet: true` jails get their own stack with only lo0
    - create and persist host bridges from `jails_bridges`
    - optional NAT for bridges, using a pf anchor
    - nested jails, when the role runs inside a VNET jail
    - add `examples/vnet`, an outer VNET jail with three inner jails
- 2.4.0: minor clean-ups mostly for IPv6 handling
    - enforce no trailing whitespace incl newlines in addresses
    - use ansible subnet module instead of lazy ipv6 string truncation
    - quote all strings in templates as ansible is confused by ::
    - allow tagging instance directly via `--tag instance` in plays
- 2.3.0: add base system packages
- 2.2.2: fix idempotence when re-running the role
  - only report jail_list changes when a jail is newly added
  - only report instance package installs when packages changed
  - do not report addinntory as a changew
- 2.2.1: fix no-ip jail support
- 2.2.0: add molecule role testing
- 2.1.3: fix group fact refresh loop to delegate to each group member, not instance
- 2.1.2: minor updates for Ansible-core 2.19.9+
- 2.1.1: add debugging vars at -vv or higher level
- 2.1.0: template handling no longer uses instances and delegations
- 2.0.1: relax permissions on key mountpoints
- 2.0.0: use blocks to speed up deploys when template is already present
  - support multiple IP/IPv6 addresses per jail
  - change fact name from "instance_$jail" to "instance" only
  - add optional FQDN fact per jail
- 1.0.3: tidy return message from zfs dataset verification
- 1.0.2: allow parallel jail deployments
- 1.0.1: ensure zfs datasets exist before starting jail
- 1.0.0: public release

Requirements
------------

- zfs-enabled FreeBSD on target machines
- these packages on your ansible playbook host:
    - net/py-netaddr, which the role installs with pkg if that host
        runs FreeBSD, unless `jails_install_controller_deps` is false
    - sysutils/ansible-sshjail
    - security/sudo
- these packages on the target ansible jail host:
    - lang/python
    - security/sudo, security/doas, or similar

It should be possible to run playbooks from Linux or Mac OS hosts, assuming
the python dependencies above are made available.

Role Variables
--------------

Refer to the example playbook for details.

Dependencies
------------

n/a

Example Playbook
----------------

```yaml
---
# prepare jail templates, and register in ansible
- hosts: just_servers
  become: yes
  roles:
   - jails # apply this role

  vars:
    # mandatory
    # the destination zpool to hold jails, downloads, templates, and jails
    jails_zpool: ocean

    # optional, self-explanatory
    jails_mount: '/jails'

    # build templates from FreeBSD base system packages (pkgbase), the default.
    # The release, ABI and repo URL are derived from jails_target, and the
    # host's /usr/share/keys/pkgbase-<major> signing keys are used.
    # Set to false to fetch and unpack jails_url instead, as below.
    # Changing this does not rebuild an existing template.
    jails_base_pkg: true
    # FreeBSD-set-base-jail matches base.txz, FreeBSD-set-minimal-jail is smaller
    jails_base_pkg_sets:
      - FreeBSD-set-base-jail
    # optionally use your own base package repo, also enabled inside jails
    # jails_base_pkg_url: 'https://pkg.example.org/${ABI}/base'
    # jails_base_pkg_repo_config: |
    #   FreeBSD-base: { url: ..., signature_type: pubkey, pubkey: ..., enabled: yes }

    # with jails_base_pkg false only:
    # URL to fetch from, either FreeBSD base or a poudriere-image(8) tarball
    # self-built images should contain lang/python3 /usr/local/bin/python3
    # for ansible to work
    jails_url: 'https://example.org/poudriere/images/1999-01-01.txz'

    # system-wide jail.conf settings, see templates/ dir for default
    jails_jail_conf: 'jail.conf.j2'

    # Only the URL actually needs to be overridden but all can be customised.
    # Leaving all settings blank will fetch the official FreeBSD tarball,
    # matching the architecture of the destination jail host.
    jails_site: 'https://download.freebsd.org/ftp/releases/'
    jails_arch: '{{ "aarch64" if ansible_facts["machine"] == "arm64" else ansible_facts["machine"] }}'
    jails_target: '{{ ansible_facts["distribution_release"] | regex_replace("-p[0-9]+$", "") }}'
    jails_tarball: 'base.txz'
    jails_tarball_sha256: 'abc123cafedeadb33f' # used if provided
    # these are combined by default into an architecture-dependent path
    # jails_url: '{{ [jails_site, jails_arch, jails_target, jails_tarball] | join("/") }}'

    # resolv.conf for use within jail
    jails_resolv_conf: |
      nameserver 9.9.9.9
      search example.org

    # optionally, if you use DNS to resolve jail names, this sets a fact per jail
    jails_domain: 'jails.my.domain'

    jails_repo: 'FreeBSD-ports' # FreeBSD before 15.0, or your custom package repo
    jails_repo_config: |
        pkg: {
        url: https://private.package.repo/${ABI}
        enabled: yes
        }
    # ABI if you wish to enforce an ABI less than that of the host machine
    # by default the architecture is auto-detected as amd64 | aarch64
    jails_abi:  'FreeBSD:13:aarch64'
    # overridable per jail with `packages: ...`
    jails_default_packages:
        - lang/python3
        - sysutils/spiped

    # optionally patch template with freebsd-update and verify with IDS
    # freebsd-update is skipped for base packages and non-RELEASE targets.
    # With jails_base_pkg, templates are installed fully patched, and
    # jails_verify_template runs `pkg check --checksums` instead of IDS,
    # so the @verified snapshot is still taken.
    # these are enabled by default but if you are deploying from
    # custom sources, or do not have public internet, disable them
    jails_patch_template: true
    jails_verify_template: true
    # a list of jails to create, or just a variable from inventory or vars
    # if undefined, no jails will be created, only templates
    jails_list:
    # a rose by any other name would smell as sweet
    # without addresses, the jail has no IPv4 nor IPv6 networking at all
    - name: espresso
      log: /var/log/jail_espresso.log
    # use a specific interface, ip, and subnet (single IP address)
    # every address must be interface|address, the interface is mandatory
    - name: ristretto
      ip4_addr: vtnet1|10.0.0.1/30
    # use multiple IP addresses (array format)
    - name: macchiato
      ip4_addrs:
        - vtnet0|192.168.1.10/24
        - vtnet1|10.0.0.5/30
      ip6_addrs:
        - vtnet0|2001:db8::1/64
        - vtnet1|2001:db8:1::5/64
    # provide a custom jail.conf template
    - name: oatmilk
      hostname: oatmilk.example.org
      jail_conf: template.j2
    # too lazy to do a custom template but a few options would be nice
    - name: soy_latte
      tunables: |
        # read jail(8) for more useful settings
        allow.maximum.damage;
        permit.mayhem;
    # a tmpfs on /tmp, mounted and unmounted by jail(8)
    - name: affogato
      tmp: true
    # bind a zfs dataset into the jail
    # the dataset must exist, with properties jailed=on and mountpoint set
    - name: full_cream
      zfs: zpool/awesome/dataset
    # to use a different ABI for packages
    - name: minimal
      abi: FreeBSD:12:amd64
    # with extra packages
    - name: flat_white
      packages:
        - ftp/curl
    # enable daemons in rc.conf - none is started by default
    - name: daemonic
      daemons:
        - cron
        - sshd
        - syslogd

    # VNET, the jail gets its own network stack, see VNET jails below
    # addresses must be on epair<N>b, the epair is made when the jail starts
    - name: cortado
      vnet: bridge0
      ip4_addr: epair10b|10.0.0.10/24
      ip6_addr: epair10b|fd00::10/64
    # own network stack with only lo0
    - name: decaf
      vnet: true

    # host bridges for VNET jails, created and kept in /etc/rc.conf
    jails_bridges:
      - name: bridge0
        ip4_addr: 10.0.0.1/24
        ip6_addr: fd00::1/64
        # NAT out of the default route interface, or name one, e.g. vtnet0
        nat: true

    # your ansible role to be applied to the templated directory prior to final snapshot
    # note this is *not* a jail yet, so your roles should rely on chroot or full paths.
    jails_template_role: 'my_template_role'

# do jail things to your new jails after provisioning
- hosts: just_jails
  become: yes
  roles:
   - example_role

```

Usage
-----

Your jails have a standard `/etc/jail.conf.d/<name>.conf` file, and
will start and stop using the standard FreeBSD `jail` service:

```shell
# service jail start monkey
# service jail console monkey
# service jail stop monkey
```

Enter the jail via either `service jail console <name>` for a full
shell, or use the quick `jexec <name> ...`.

After deployment, you will have the following directory / dataset layout:

- /etc/rc.conf.d/jail       - enables the standard FreeBSD jail service
- /etc/jail.conf            - default jail.conf settings
- /etc/jail.conf.d/<name>   - per-jail jail.conf settings
- /jails                                                    [dataset]
- /jails/downloads/<tag>-<machine>-<architecture>           [dataset]
- /jails/templates/<tag>-<machine>-<architecture>           [dataset]
- /jails/instances/<tag>-<machine>-<architecture>/<name>    [dataset]

The latter is your jail, cloned from the prior template. This layout
permits to have multiple generations of a given name present, to
simplify upgrades and deployments.

If you provide a per-jail zfs dataset, it will be mounted at the
appropriate place in your jail's filesystem tree. `jailed: on`
must be set at creation time, to avoid polluting the host system.

It is highly recommended, that permanent datasets live outside
the immutable jail images, so that ephemeral jail content can be
managed separately from critical jailed data:

```yaml
- name: create future jailed zfs dataset for awesome DB
  zfs:
    name: zroot/jailed/awesome-db
    state: present
    extra_zfs_properties:
      compression:        "zstd"
      jailed:             "on"
      checksum:           "skein"
      logbias:            "throughput"
      mountpoint:         "/var/db/awesome"
      primarycache:       "metadata"
      readonly:           "off"
      recordsize:         "16k"
      redundant_metadata: "most"
```

If this dataset is set with `canmount: off`, you can create child
datasets that can mounted at arbitrary locations within the jail.

Adding mountpoints
------------------

Host directories, tmpfs, and other filesystems can be mounted into a jail
with the jail.conf `mount` parameter. Each entry is a single line in
[`fstab(5)`](https://man.freebsd.org/fstab) format: source, mountpoint,
type, options, dump, and pass. `${path}` expands to the jail's root:

```
mount += "tmpfs  ${path}/tmp       tmpfs  rw,mode=1777 0 0";
mount += "/repos ${path}/repos     nullfs rw           0 0";
mount += "/usr/src ${path}/usr/src nullfs ro           0 0";
```

[`jail(8)`](https://man.freebsd.org/jail) mounts these on the host, in
order, when the jail is created, and unmounts them in reverse order when
it is removed, so no matching `exec.release` umount lines are needed.
Keep these points in mind:

- the mountpoint must already exist inside the jail, and no part of
    its path inside the jail may be a symlink, or the jail fails to
    start. Instances are clones of the template, so create the
    directory in the instance or via `jails_template_role`
- list parents before children, e.g. `/projects/rx` before
    `/projects/rx/ports`, so that the child is not hidden by the parent
- prefer `ro` for nullfs mounts, as an `rw` mount gives the jail write
    access to the host's files
- Linux compatibility mounts (`linprocfs`, `linsysfs`, a `devfs` with
    its own ruleset under `compat/linux/dev`) need a suitable
    `devfs_ruleset`. mount(8) loads the filesystem modules itself, but
    running Linux binaries needs `linux_enable="YES"` on the host
- `allow.mount` is not required, as the host performs these mounts,
    not the jail
- a jail that fails to start unmounts whatever it had already mounted.
    A stop that fails after the jail is removed can leave mounts behind,
    and `service jail stop` skips jails that no longer exist, so clean
    up with `jail -f /etc/jail.conf.d/<name>.conf -Cr <name>`, which runs
    only the post-removal steps: `exec.poststop`, unmounts, removing
    IP addresses, and `exec.release`. Expect warnings for anything already
    unmounted

The default per-instance template has no dedicated variable for mounts,
but `tunables` is copied verbatim into the jail's block, so mounts can
be added per jail. No escaping is needed, as Jinja leaves `${path}` alone:

```yaml
jails_list:
  - name: horse
    tunables: |
      mount += "tmpfs  ${path}/var/cache/build tmpfs  rw,size=1g 0 0";
      mount += "/repos ${path}/repos           nullfs ro         0 0";
```

For a tmpfs on `/tmp`, set `tmp: true` on the jail instead, which the
default template mounts and unmounts itself. Do not also add a `mount`
line for `/tmp`, or it is mounted twice.

For anything more involved, such as the Linux compatibility mounts,
provide a custom template with `jail_conf:`.

VNET jails
----------

A jail with `vnet` gets its own network stack, with its own interfaces,
routes, and firewall. There are two forms:

- `vnet: <bridge>` attaches the jail to a host bridge with an
    [`epair(4)`](https://man.freebsd.org/epair) per in-jail interface
- `vnet: true` gives the jail only `lo0`, with no route to anywhere

Each address names the interface inside the jail, which must be
`epair<N>b`. The role derives `epair<N>` from it, so pick a unit number
that no other jail or host interface uses. The role checks there are no
duplicates within `jails_list`, but not across plays.

```yaml
jails_list:
  - name: cortado
    vnet: bridge0
    ip4_addrs:
      - epair10b|10.0.0.10/24
      - epair10b|10.0.0.11/32
    ip6_addr: epair10b|fd00::10/64
```

jail(8) does the work when the jail starts and stops:

- `exec.prestart` creates `epair10`, adds `epair10a` to `bridge0` and
    brings it up
- `vnet.interface` moves `epair10b` into the jail, where the jail's own
    `/etc/rc.conf` sets the addresses, in a block marked `ansible-jails vnet`.
    Extra addresses become `ifconfig_epair10b_alias<N>` entries
- `exec.poststop` destroys `epair10a`, which also destroys `epair10b`

VNET jails use devfs ruleset 5, `devfsrules_jail_vnet`, set by
`jails_vnet_devfs_ruleset`. The kernel needs `options VIMAGE`, which
GENERIC has.

### Bridges

The bridge named in `vnet:` can be one you manage yourself, or one listed
in `jails_bridges`. For those, the role creates the bridge if it is
missing, adds any missing addresses and members, adds it to
`cloned_interfaces`, and writes its `ifconfig_bridge<N>` settings into
`/etc/rc.conf` in a block of its own, marked `ansible-jails bridge<N>`,
so plays with different bridges on one host do not overwrite each other.
It never removes addresses or members from a running bridge, and a
bridge dropped from the play keeps its block and `cloned_interfaces`
entry.

```yaml
jails_bridges:
  - name: bridge0          # must be bridge<N>
    ip4_addrs:             # or ip4_addr, the first is the jails' gateway
      - 10.0.0.1/24
    ip6_addr: fd00::1/64   # or ip6_addrs
    members: [vtnet1]      # optional host interfaces to bridge
    nat: true              # or an interface name, see below
    nat6: false            # NAT the IPv6 subnets too
```

A jail on a bridge from `jails_bridges` gets `defaultrouter` and
`ipv6_defaultrouter` set to the bridge's first address of each family,
when the jail has an address of that family. Override this per jail with
`ip4_gateway` and `ip6_gateway`, or set them to `''` for no default route.

Adding a physical interface with `members` puts the jails on that
network directly, so NAT is not needed. Members must be up, and should
not hold the host's own addresses, as those belong on the bridge.

### NAT

`nat: true` translates the bridge's subnets to the address of the
interface holding the host's default IPv4 route. `nat: vtnet0` names the
egress interface instead. For any bridge with NAT, the role:

- sets `gateway_enable` and `pf_enable` in `/etc/rc.conf`, plus
    `ipv6_gateway_enable` if `nat6` is set, and turns forwarding on now
- writes the bridge's rules to `/etc/pf.jails.conf.d/`, and assembles
    every file there into `/etc/pf.jails.conf`, loaded into the pf
    anchor `jails`. Plays with different bridges on one host each keep
    their own rules
- creates `/etc/pf.conf` from `templates/pf.conf.j2.default` only if
    the host has none, and starts pf if it is not running
- reloads only the anchor when its rules change, so other rules and
    existing states stay

An existing `/etc/pf.conf` is never changed. It must use the anchor, or
the role stops with an error before loading anything:

```
nat-anchor "jails"
anchor "jails"
load anchor "jails" from "/etc/pf.jails.conf"
```

The `anchor` line is needed only if your own filter rules block traffic.
The anchor passes everything on the bridge, on the host side of every
epair, and the translated traffic leaving the egress interface. Change
the anchor name and file with `jails_pf_anchor` and `jails_pf_anchor_conf`.

Starting pf for the first time can drop existing connections, including
the one ansible is using, if a pre-existing `/etc/pf.conf` blocks them.

### Nested VNET jails

A VNET jail can run the role itself, with its own bridges, NAT and
jails. Run the role on the host, then again on the jail, which the role
has added to the inventory as `<jail>@<host>`. The jails it creates
there are children of that jail, and are added as `<jail>.<child>@<host>`,
the name the host's `jls` and sshjail use for them.

The parent jail needs more than a normal jail. Give it through
`tunables`, and a dataset of its own through `zfs`:

```yaml
jails_list:
  - name: outer
    vnet: bridge100
    ip4_addr: epair1b|192.168.100.2/24
    zfs: zroot/outer       # create with jailed=on, before the jail starts
    daemons: [zfs]         # mount it, and start the children, at boot
    tunables: |
      children.max = 3;
      allow.mount.devfs;
      allow.mount.fdescfs;
      allow.mount.tmpfs;
      allow.chflags;
      securelevel = 0;
```

`allow.chflags` and `securelevel = 0` are only needed to build a
template inside the jail, as pkg sets the `schg` flag on some files.
Inside a jail the role skips `/boot/loader.conf`. A jail cannot load
kernel modules, so the host must have loaded `if_bridge`, `if_epair` and
`pf` already. The role run on the host does this if it creates a bridge,
starts a VNET jail, and sets up NAT. Each VNET jail has its own pf, so
NAT inside it is separate from the host's.

[`examples/vnet`](examples/vnet/) builds an outer jail with three inner
jails this way, and checks that the inner jails reach the internet
through both layers of NAT.

Testing
-------

The role changes the host it runs on: zfs datasets, `/etc/jail.conf`,
`/etc/rc.conf`, and for VNET, bridges, forwarding and pf. Test it on a
FreeBSD VM you can throw away, never on a host you care about.

The [molecule](https://ansible.readthedocs.io/projects/molecule/)
scenarios run the role against the local host, with the `default`
driver. They need a pool named `zroot`, `sudo` for the user running
them, and `devel/py-molecule-plugins`, `net/py-netaddr` and
`sysutils/ansible`:

```
make test-default       # build a template
make test-instances     # jails from the template
make test-pkgbase       # template from pkgbase, FreeBSD 15 and later
make test-tarball       # template from release tarballs
make test-vnet          # bridge99, NAT, and three VNET jails
make destroy            # remove what any scenario left behind
```

Each scenario destroys, converges, verifies, and destroys. The default,
with_instances and vnet scenarios also converge a second time, to check
that nothing changes. Run `test-vnet` last, as it changes
host networking.

The `.builds/` manifests run the same targets on
[sourcehut builds](https://builds.sr.ht/) for FreeBSD 14, 15 and
CURRENT, on a fresh VM each time. Their images use UFS, so the manifests
create `zroot` on a file-backed memory disk first. Submit one with
`hut builds submit -f .builds/freebsd-15.yml`.

The [VNET example](examples/vnet/) is also a test, over ssh rather than
locally, and it needs internet access from the jail host. See its README.

License
-------

BSD-2-Clause

Credits and Acknowledgements
----------------------------

- https://klara.systems/ - production usage and joint development
- Florian Paul Azim Hoberg <gyptazy@gyptazy.ch> - testing and docs feedback

Author Information
------------------

See https://skunkwerks.at/ for contact details.
