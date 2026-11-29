# smokeout

clearing gopher holes

```
 _._     _,-'""`-._
(,-.`._,'(       |\`-/|
    `-.-' \ )-`( , o o)
          `-    \`_`"'-
      _SiCk // afflicted.sh
```

`afflicted.sh` — PoC for **GALA-GOPHER-001** — unprivileged local user to root on hosts running
openEuler's gala-gopher observability agent (java-attach path, symlink-following
`chown()` in `_set_attach_argv`). Validated against gala-gopher 2.0.1-2 on
openEuler 24.03 LTS with `fs.protected_symlinks=1` enabled.

One command, no arguments, no passwords, no setup:

```
$ ./afflicted.sh
[*] checking target
[+] api up, probe armed, bait: JvmProbeAgent1_0.jar, JvmProbeAgent.jar
[*] /etc/pam.d/system-auth
[+] pam_permit in system-auth
...
[+] shell ready
.gala-5.2# id
uid=1000(pentest) gid=1000(pentest) euid=0(root)
```

## How it works

1. preflight — recon via the unauthenticated probe-config API on
   `127.0.0.1:9999`; arms the jvm probe itself (no admin interaction)
2. a process with `comm=java` runs inside `unshare -Ur -m` with a private
   tmpfs `/tmp` — symlink owner matches dir owner, exempting the daemon's
   `chown()` from `fs.protected_symlinks`
3. the root probe attaches to it, `chown()`s
   `/proc/<pid>/root/tmp/JvmProbeAgent1_0.jar` — which follows the attacker
   symlink to any root-owned file
4. stages: flip `/etc/pam.d/*` (pam_permit), flip an existing
   `/etc/profile.d/*.sh`, trigger one root login, root drops
   `/var/tmp/.gala` (setuid 4755), script execs into it

## Modes

| command | result |
|---|---|
| `./afflicted.sh` | interactive root shell |
| `./afflicted.sh pwn` | uid-0 account `sick` / `meow` in passwd + shadow |
| `./afflicted.sh backdoor` | `pam_permit` in both PAM stacks — any user, any password |

## Requirements

- local unprivileged shell on the target
- gala-gopher running (RPM service or the official privileged container —
  it is root in every supported deployment; there is no unprivileged mode)
- python3, openssl, unprivileged user namespaces

## Notes

- `/tmp` is mounted `nosuid` on openEuler — the shell lands in `/var/tmp`
- the daemon's `copy_file` cannot create files, only overwrite — the
  chown target must already exist
- probe config pushes only re-scan on snooper *change*; the script
  alternates snooper content to force re-pushes

## Status

Unreported upstream at time of writing; coordinated disclosure with the
openEuler security team pending. Lab use only — run against systems you
own or are authorized to test.
