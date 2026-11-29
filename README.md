# smokeout

clearing gopher holes

```
 _._     _,-'""`-._
(,-.`._,'(       |\`-/|
    `-.-' \ )-`( , o o)
          `-    \`_`"'-
      _SiCk // afflicted.sh
```

local root exploit for gala-gopher, the monitoring agent openEuler ships for
its observability stack. one command from any unprivileged account, no
passwords, no setup:

```
$ ./exploit
[*] checking target
[+] api up, probe armed, bait: JvmProbeAgent1_0.jar, JvmProbeAgent.jar
[*] /etc/pam.d/system-auth
[+] pam_permit in system-auth
[*] /etc/pam.d/password-auth
[+] pam_permit in password-auth
[*] /etc/profile.d/sm3sum.sh
[*] waiting on root login
[+] /var/tmp/.gala uid=0 4755
[+] shell ready
.gala-5.2# id
uid=1000(pentest) gid=1000(pentest) euid=0(root)
```

tested against gala-gopher 2.0.1 on openEuler 24.03 LTS, default install,
kernel symlink protections on.

## the target

gala-gopher is the data collection agent of openEuler's gala observability
platform. it uses eBPF and java agents to watch a host without touching the
applications: cpu, memory, io and network stats per node and per container,
per connection tcp health, per process dns latency, layer 7 protocol metrics
including tls plaintext, java method level timings, on and off cpu flame
graphs. the data feeds gala-spider (cluster topology) and gala-anteater
(anomaly detection), with gala-ops on the server side. the branding is
a-ops, "intelligent operations". openEuler's home turf is chinese
infrastructure: the three major carriers (china mobile, china telecom,
china unicom) and six major banks run it in core business systems, china
telecom's ctyunos is built on it, and it holds roughly 60 percent of the
chinese server os market with a projected 22 million installations by end
of 2026. gala-gopher ships in the main update channel. the one clearly
documented large scale user is huawei cloud stack, which runs it as its
ebpf collection agent; huawei reports thousands of hcs production
customers, 99 percent topology accuracy and three real elb
troubleshooting cases from phase one.

it is an optional package (`dnf install gala-gopher`, from the EPOL repo),
but wherever it is installed it runs as root. two supported deployments,
both root:

- systemd service. the shipped unit has no User= line, stock install runs
  as root
- the official container: `docker run --privileged --pid=host
  --network=host -v /:/host`, or the k8s daemonset equivalent, one per node

the official docs say it outright: "the root permission is required for
deploying and running gala-gopher". there is no unprivileged mode and
there cannot be one. loading eBPF probes
needs CAP_BPF, the agent reads every process in /proc, and the java feature
injects agents into jvms belonging to other users. its control plane is a
rest api on 127.0.0.1:9999. ssl auth for it exists but the docs only
"recommend" it for production, so it ships off, and any local user can
reconfigure the probes.

if gala-gopher is on the box, it is root, on every node of the fleet.

## how it works

the java monitoring feature works by attaching a jar to processes named
`java`. to do that the agent copies its jar into `/tmp` of the target
process and chowns it to the process owner. it does this with plain
`chown()`, which follows symlinks, and it believes a process is java
because the process name says so.

1. run a process with its name set to `java` (prctl) inside a user and
   mount namespace with a private `/tmp`. in our own `/tmp` the symlink
   owner matches the directory owner, which exempts the daemon from the
   kernel's symlink protection
2. the probe config api has no auth, so the script enables the java probe
   itself and toggles the config to force the daemon to rescan processes
3. the root daemon attaches, chowns what it thinks is its jar in our
   `/tmp`. it is our symlink. we point it at any root owned file and now
   we own that file
4. own `/etc/pam.d/*`, prepend `pam_permit`: any password logs in as
   anyone. own an existing `/etc/profile.d/*.sh` (no ownership check on
   sourcing): the next root login shell runs our two lines, drops
   `/var/tmp/.gala` as setuid root. the script triggers the login itself
   and execs into the shell

## notes

- `/tmp` is mounted nosuid on openEuler, the shell lands in `/var/tmp`
- the daemon can only overwrite files, not create them, so the target
  must already exist
- the demo target file is `/etc/profile.d/sm3sum.sh`, restored by the lab
  reset script

## requirements

local unprivileged shell, gala-gopher running, python3 (present on stock
openEuler images: dnf and cloud-init are python), unprivileged user
namespaces.
