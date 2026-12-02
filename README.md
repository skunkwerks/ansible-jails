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
