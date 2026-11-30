# smokeout

clearing gopher holes

```
 _._     _,-'""`-._
(,-.`._,'(       |\`-/|
    `-.-' \ )-`( , o o)
          `-    \`_`"'-
      _SiCk // afflicted.sh
```

local root exploit for gala-gopher, the monitoring daemon openEuler ships for
its observability stack. one command from any unprivileged account, no
passwords, no setup:

```
$ ./exploit
[*] checking target
[+] gopher up, jvmprobe waiting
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

`./exploit reset` puts the box back: it reuses the dropped shell to
restore every flipped file from copies taken before each flip, then
removes the shell and the copies. wrong passwords fail again after.

## versions

the vulnerable code is the shared java attach library
(`ebpf.probe/src/lib/java_support.c`), used by both jvmprobe and
l7probe with ssl support. checked against upstream tags:

- 2.0.2, current release and the version in the main update channel:
  same `access()` and `chown()` lines, source identical to what is
  exploited here
- 2.0.1: lab validated
- 1.0.0: no java attach code at all, the feature postdates it

adapting to another gala-gopher target is mostly nothing. the jar
filename is auto detected (version suffixes are tried in parallel), arming
goes through the same unauthenticated config api, and the chown,
namespace and drop stages are version independent. an older or newer 2.x
on another openEuler release should run as-is; the only expected
adjustment is a jar filename not in the candidate list.

## the target

gala-gopher is the data collection daemon of openEuler's gala observability
platform. it uses eBPF and injected java bytecode to watch a host without touching the
applications: cpu, memory, io and network stats per node and per container,
per connection tcp health, per process dns latency, layer 7 protocol metrics
including tls plaintext, java method level timings, on and off cpu flame
graphs. the data feeds gala-spider (cluster topology) and gala-anteater
(anomaly detection), with gala-ops on the server side. the branding is
a-ops, "intelligent operations". openEuler's home turf is chinese
infrastructure. the three carriers (china mobile, china telecom, china
unicom) and six major banks run it in core business systems. telecom's
ctyunos, built on openEuler, ships in telecom, state owned enterprise
and government sectors, and some twenty one vendors sell commercial
derivatives (kylin, uniontech, ctyunos among them) that carry it into
their own. it holds roughly 60 percent of the chinese server os market
with a projected 22 million installations by end of 2026. gala-gopher ships in the main update channel.

documented real world use:

- huawei cloud stack. huawei's engineering blog states hcs runs
  gala-gopher as its ebpf collection component, with sermant added
  inside the gopher framework. hcs has thousands of production
  customers. reported results: 99 percent topology accuracy,
  communication matrix testing down from a week to a day, three elb and
  apic cases worked from the data
- upstream issues filed by production operators: a rich container host
  shared by several departments where the single flame graph config
  failed, gaussdb primary and standby under pgsliprobe, a request for
  running pyroscope reliably under a-ops
- china mobile, china telecom and china unicom use openEuler in core
  business systems. no carrier has publicly named a gala-gopher
  deployment

it is an optional package (`dnf install gala-gopher`, from the EPOL repo),
but wherever it is installed it runs as root. two supported deployments,
both root:

- systemd service. the shipped unit has no User= line, stock install runs
  as root
- the official container: `docker run --privileged --pid=host
  --network=host -v /:/host`, or the k8s daemonset equivalent, one per node

the official docs say it outright: "the root permission is required for
deploying and running gala-gopher". there is no unprivileged mode and
there cannot be one. loading the eBPF programs
needs CAP_BPF, the daemon reads every process in /proc, and the java feature
injects its jar into jvms belonging to other users. its control plane is a
rest api on 127.0.0.1:9999. ssl auth for it exists but the docs only
"recommend" it for production, so it ships off, and any local user can
reconfigure it.

if gala-gopher is on the box, it is root, on every node of the fleet.

## how it works

the java monitoring feature works by attaching a jar to processes named
`java`. to do that the daemon copies its jar into `/tmp` of the target
process and chowns it to the process owner. it does this with plain
`chown()`, which follows symlinks, and it believes a process is java
because the process name says so.

1. run a process with its name set to `java` (prctl) inside a user and
   mount namespace with a private `/tmp`. in our own `/tmp` the symlink
   owner matches the directory owner, which exempts the daemon from the
   kernel's symlink protection
2. the config api has no auth, so the script arms jvmprobe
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
- the demo target file is `/etc/profile.d/sm3sum.sh`, shipped by
  coreutils on every openEuler install (it aliases sm3sum, the chinese
  sm3 hash, to cksum), so the target exists on any box

## refs

- hcs running gala-gopher as its ebpf collection component (thousands of
  production customers, 99 percent topology accuracy, elb/apic cases):
  https://bbs.huaweicloud.cn/blogs/456067
- carriers and banks running openEuler in core business systems:
  https://wap.eastmoney.com/a/202312212939166062.html
- china mobile (zhejiang) service adaptation on openEuler:
  https://www.openeuler.org/en/showcase/provider/005p41c5-a0b2-e850f4211aa0/
- china telecom ctyunos, soe and government sector deployments:
  https://superuser.openinfra.org/articles/china-telecom-esurfing-cloud-showcases-openeuler-whitepaper
- openEuler industry case collection (telecom, mobile cloud, finance):
  https://www.openeuler.org/whitepaper/OpenAtom%20openEuler%20%E8%A1%8C%E4%B8%9A%E5%BA%94%E7%94%A8%E6%A1%88%E4%BE%8B%E9%9B%86.pdf
- market share and install base projections:
  https://news.mydrivers.com/1/1152/1152100.htm
  https://www.openeuler.org/zh/news/openEuler/20241122-1000/20241122-1000
- root requirement quote, official docs:
  https://docs.openeuler.org/en/docs/25.03/server/maintenance/gala/using-gala-gopher.html
- gala-gopher upstream, atomgit:
  https://atomgit.com/openeuler/gala-gopher
- prior cve in the same package, ioprobe command injection:
  https://nvd.nist.gov/vuln/detail/CVE-2024-24890

## requirements

local unprivileged shell, gala-gopher running, python3 (present on stock
openEuler images: dnf and cloud-init are python), unprivileged user
namespaces.
