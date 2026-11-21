# AppArmor

[AppArmor](https://apparmor.net/) is a mandatory access control mechanism (like
SELinux). It can constrain programs based on pre-defined or generated policy
definitions.

Void ships with some default profiles for several services, such as `dhcpcd` and
`wpa_supplicant`. Container runtimes such as LXC and podman integrate with
AppArmor for better security for container payloads.

To use AppArmor install the `apparmor` package and add `apparmor=1 lsm=apparmor`
to the [kernel cmdline](./../kernel.md#cmdline).

By default AppArmor will boot in `enforce` mode and disallow all policy
violations. To boot in `complain` mode, add `apparmor.mode=complain` to the
kernel cmdline.

To customize a profile, it is often enough to put your custom rules in
`/etc/apparmor.d/local/<profile_name>`. They are `include`d by the main profile.

Some of the shipped profiles (e.g. `firefox`) are in `unconfined` mode. The mode
cannot be changed by adding rules in `./local/<profile_name>` and changes to the
shipped profiles will be overwritten by `xbps` on updates. In this case, to use
a custom profile in `enforce` or `complain` mode, disable the system-provided
file by symlinking it in `/etc/apparmor.d/disable/` and copy your custom profile
into `/etc/apparmor.d/` with a different name. E.g.:

```
# ln -s ../<profile_name> /etc/apparmor.d/disable/
# cp </path/to/custom/profile_name> /etc/apparmor.d/<profile_name>_local
```

A few extra profiles, not enabled by default, are shipped in
`/usr/share/apparmor/extra-profiles/`.

AppArmor tools [aa-genprof(8)](https://man.voidlinux.org/aa-genprof.8) and
[aa-logprof(8)](https://man.voidlinux.org/aa-logprof.8) require either
configured [syslog](../services/logging.md) or a running
[auditd(8)](https://man.voidlinux.org/auditd.8) service.
