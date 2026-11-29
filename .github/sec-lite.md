```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:lite (alpine 3.25.0_alpha20260805) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-127039 
│                       │      ├ PkgID           : gnutls@3.8.13-r0 
│                       │      ├ PkgName         : gnutls 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/gnutls@3.8.13-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 9395473033d099a5 
│                       │      ├ InstalledVersion: 3.8.13-r0 
│                       │      ├ FixedVersion    : 3.8.14-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-127039 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:00d9da027d142e6e0a9f1e9c1e8466688eb07ff3751f9872bd84d
│                       │      │                   64a50ffa3b4 
│                       │      ├ Title           : The certificate authentication info handling in gnutls from
│                       │      │                   2.5.9 up t ... 
│                       │      ├ Description     : The certificate authentication info handling in gnutls from
│                       │      │                   2.5.9 up to 3.8.13 does not reset the certificate count and
│                       │      │                   list pointer when re-allocation of raw_certificate_list
│                       │      │                   fails, which allows remote attackers to cause a denial of
│                       │      │                   service for a peer under heap pressure. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ References       ╭ [0]: https://gitlab.com/gnutls/gnutls/-/work_items/1863 
│                       │      │                  ╰ [1]: https://gnutls.org/security-new.html 
│                       │      ├ PublishedDate   : 2026-11-19T00:17:41.443Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:06:05.54Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-127040 
│                       │      ├ PkgID           : gnutls@3.8.13-r0 
│                       │      ├ PkgName         : gnutls 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/gnutls@3.8.13-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 9395473033d099a5 
│                       │      ├ InstalledVersion: 3.8.13-r0 
│                       │      ├ FixedVersion    : 3.8.14-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-127040 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:33741667e46a3d107ee012b5e55bb1dff3840730d3d031291ca83
│                       │      │                   65dad18253c 
│                       │      ├ Title           : The RSA-PSK ClientKeyExchange handler in gnutls before
│                       │      │                   3.8.14 does not ... 
│                       │      ├ Description     : The RSA-PSK ClientKeyExchange handler in gnutls before
│                       │      │                   3.8.14 does not return after detecting a memory allocation
│                       │      │                   failure when copying the PSK username, which allows remote
│                       │      │                   attackers to cause a denial of service for a peer under heap
│                       │      │                    pressure. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ References       ╭ [0]: https://gitlab.com/gnutls/gnutls/-/work_items/1868 
│                       │      │                  ╰ [1]: https://gnutls.org/security-new.html 
│                       │      ├ PublishedDate   : 2026-11-19T00:17:41.597Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:06:05.54Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-127231 
│                       │      ├ PkgID           : gnutls@3.8.13-r0 
│                       │      ├ PkgName         : gnutls 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/gnutls@3.8.13-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 9395473033d099a5 
│                       │      ├ InstalledVersion: 3.8.13-r0 
│                       │      ├ FixedVersion    : 3.8.14-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-127231 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f274c23c3ffb58031fa3843d01c16e1d0ca8dac483c662dbf8f95
│                       │      │                   de1a5a656f7 
│                       │      ├ Title           : A double free in the X.509 name constraints enforcement of
│                       │      │                   GnuTLS 3.8. ... 
│                       │      ├ Description     : A double free in the X.509 name constraints enforcement of
│                       │      │                   GnuTLS 3.8.13 on all platforms allows a remote attacker to
│                       │      │                   cause a denial of service (application crash) via a
│                       │      │                   certificate chain containing a NameConstraints extension
│                       │      │                   processed while the application is under memory pressure.
│                       │      │                   When an already populated name constraints object is
│                       │      │                   reinitialized, previously freed list pointers are not
│                       │      │                   cleared, so a memory allocation failure precisely at
│                       │      │                   reinitialization leaves a dangling pointer that is freed
│                       │      │                   again during a later cleanup. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-415 
│                       │      ├ References       ╭ [0]: https://gitlab.com/gnutls/gnutls/-/work_items/1906 
│                       │      │                  ╰ [1]: https://gnutls.org/security-new.html 
│                       │      ├ PublishedDate   : 2026-11-19T00:17:41.717Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:06:05.54Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-107364 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107364 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8936fd4b9a3d567a5d430c624903091550eb75d1d3eb9b05d4dd0
│                       │      │                   9494d944c3b 
│                       │      ├ Title           : krb5: Unauthenticated KDC DoS based on ASN.1 decoder read
│                       │      │                   overrun 
│                       │      ├ Description     : In all released versions of MIT krb5, an unauthenticated
│                       │      │                   attacker can cause a KDC process to perform a large read
│                       │      │                   overrun, likely causing the process to terminate. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │                         ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107364 
│                       │                         ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                         ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                         ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                         ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                         ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                         ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                         ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                         ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                         ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                         ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                         ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                         ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                         ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                         ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                         ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                         ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                         ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                         ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                         ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                         ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                         ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                         ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                         ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                         ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                         ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                         ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                         ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                         ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                         ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                         ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                         ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                         ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                         ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                         ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                         ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                         ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                         ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                         ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                         ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                         ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107364 
│                       │                         ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107708 
│                       │                         ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107778 
│                       │                         ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107884 
│                       │                         ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-111423 
│                       │                         ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112314 
│                       │                         ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112315 
│                       │                         ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112316 
│                       │                         ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112317 
│                       │                         ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112318 
│                       │                         ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112319 
│                       │                         ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112320 
│                       │                         ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112321 
│                       │                         ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112322 
│                       │                         ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112323 
│                       │                         ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-118380 
│                       │                         ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-119079 
│                       │                         ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71199 
│                       │                         ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71200 
│                       │                         ├ [60]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │                         ├ [61]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │                         ├ [62]: https://linux.oracle.com/cve/CVE-2026-107364.html 
│                       │                         ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                         ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/2
│                       │                         │       026q4/000212.html 
│                       │                         ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-107364 
│                       │                         ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                         ╰ [67]: https://www.cve.org/CVERecord?id=CVE-2026-107364 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-112315 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112315 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8e213581317ec9b9e9a2d903562a21c033101d9c7cbc86bdc25e2
│                       │      │                   85e6a3f385c 
│                       │      ├ Title           : krb5: MIT krb5 kadmind unauthenticated memory leak DoS in
│                       │      │                   RPCSEC_GSS buffer decode failure 
│                       │      ├ Description     : The RPCSEC_GSS authentication routines in
│                       │      │                   lib/rpc/authgss_prot.c in MIT Kerberos 5 (aka krb5) 1.4 and
│                       │      │                   later do not free partially decoded buffers on failure,
│                       │      │                   which allows remote attackers to cause a denial of service
│                       │      │                   (memory leak in kadmind) via crafted RPCSEC_GSS messages. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-772 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [7] : https://access.redhat.com/security/cve/CVE-2026-112315 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [46]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [66]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [67]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [68]: https://linux.oracle.com/cve/CVE-2026-112315.html 
│                       │      │                  ├ [69]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [70]: https://nvd.nist.gov/vuln/detail/CVE-2026-112315 
│                       │      │                  ├ [71]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ╰ [72]: https://www.cve.org/CVERecord?id=CVE-2026-112315 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:40.077Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:45.673Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-112316 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112316 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b77dfcdaef4a4c836b89989414943166d744eecec179bbe6b469d
│                       │      │                   53b38acf428 
│                       │      ├ Title           : krb5: MIT krb5 kadmind authenticated memory leak DoS in
│                       │      │                   xdr_krb5_tl_data() decode failure 
│                       │      ├ Description     : xdr_krb5_tl_data() in lib/kadm5/kadm_rpc_xdr.c in MIT
│                       │      │                   Kerberos 5 (aka krb5) does not free partially decoded data
│                       │      │                   on failure, which allows remote authenticated users to cause
│                       │      │                    a denial of service (memory leak in kadmind) via crafted
│                       │      │                   RPC requests that trigger a decode failure. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-772 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [7] : https://access.redhat.com/security/cve/CVE-2026-112316 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [46]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [66]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [67]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [68]: https://linux.oracle.com/cve/CVE-2026-112316.html 
│                       │      │                  ├ [69]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [70]: https://nvd.nist.gov/vuln/detail/CVE-2026-112316 
│                       │      │                  ├ [71]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ╰ [72]: https://www.cve.org/CVERecord?id=CVE-2026-112316 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:40.243Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:45.967Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-112317 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112317 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8db23cd86aff5715b5cbadcbe427e83a5cb4c5064bc5a46c348bc
│                       │      │                   297b76436a4 
│                       │      ├ Title           : krb5: MIT krb5 KDC unauthenticated memory leak DoS in KDB
│                       │      │                   keytab key decryption error path 
│                       │      ├ Description     : krb5_ktkdb_get_entry() in lib/kdb/keytab.c in MIT Kerberos 5
│                       │      │                    (aka krb5) 1.2.8 and later does not free decrypted key
│                       │      │                   material when a post-decryption check fails, which allows
│                       │      │                   remote attackers to cause a denial of service (memory leak
│                       │      │                   in the KDC or kadmind) via requests that repeatedly trigger
│                       │      │                   key decryption failures. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-772 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [7] : https://access.redhat.com/security/cve/CVE-2026-112317 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [46]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [66]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [67]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [68]: https://linux.oracle.com/cve/CVE-2026-112317.html 
│                       │      │                  ├ [69]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [70]: https://nvd.nist.gov/vuln/detail/CVE-2026-112317 
│                       │      │                  ├ [71]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ╰ [72]: https://www.cve.org/CVERecord?id=CVE-2026-112317 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:40.407Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:49.187Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-112318 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112318 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:d0ae206509caf939cc876f682a451158828665068e6a6f1868abc
│                       │      │                   863828f55de 
│                       │      ├ Title           : krb5: MIT krb5 kadmind authenticated DoS exploiting
│                       │      │                   dereference of null policy name pointers 
│                       │      ├ Description     : The policy RPC stubs in kadmin/server/server_stubs.c in MIT
│                       │      │                   Kerberos 5 (aka krb5) 1.5.3 and later do not reject a NULL
│                       │      │                   policy name decoded by xdr_nullstring(), which allows remote
│                       │      │                    authenticated users to cause a denial of service (kadmind
│                       │      │                   crash via NULL pointer dereference) by sending a policy
│                       │      │                   request with an empty policy name that reaches authorization
│                       │      │                    checks or logging code. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [7] : https://access.redhat.com/security/cve/CVE-2026-112318 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [46]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [66]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [67]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [68]: https://linux.oracle.com/cve/CVE-2026-112318.html 
│                       │      │                  ├ [69]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [70]: https://nvd.nist.gov/vuln/detail/CVE-2026-112318 
│                       │      │                  ├ [71]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ╰ [72]: https://www.cve.org/CVERecord?id=CVE-2026-112318 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:40.56Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:49.407Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-112319 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112319 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:18e13f3be2de6aed1a911f7524ca8e3163950b99bed9463e5c565
│                       │      │                   87afc05bb60 
│                       │      ├ Title           : krb5: MIT krb5 kadmind authenticated memory exhaustion DoS
│                       │      │                   via unbounded RPC XDR allocation 
│                       │      ├ Description     : The GSS-RPC layer in MIT Kerberos 5 (aka krb5) does not
│                       │      │                   enforce size limits on XDR-decoded data, which allows remote
│                       │      │                    authenticated users to cause a denial of service (memory
│                       │      │                   exhaustion or excessive CPU consumption in kadmind) via
│                       │      │                   crafted RPC requests that trigger unbounded memory
│                       │      │                   allocations during XDR decoding. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [7] : https://access.redhat.com/security/cve/CVE-2026-112319 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [46]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [66]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [67]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [68]: https://linux.oracle.com/cve/CVE-2026-112319.html 
│                       │      │                  ├ [69]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [70]: https://nvd.nist.gov/vuln/detail/CVE-2026-112319 
│                       │      │                  ├ [71]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ╰ [72]: https://www.cve.org/CVERecord?id=CVE-2026-112319 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:40.727Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:49.59Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-112320 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112320 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:08e466cdaf9f532293b640d9b6367f4f0b77beae8ae48afa1dd34
│                       │      │                   eeaca9b13b2 
│                       │      ├ Title           : krb5: MIT krb5 kadmind unauthenticated memory leak DoS via
│                       │      │                   GSS-RPC auth flavor switching 
│                       │      ├ Description     : The GSS-RPC transport layer in MIT Kerberos 5 (aka krb5) 1.4
│                       │      │                    and later does not release the previous authentication
│                       │      │                   context when a client switches from an RPCSEC_GSS or
│                       │      │                   AUTH_GSSAPI flavor to a non-GSS flavor on the same TCP
│                       │      │                   connection. This allows remote attackers to cause a denial
│                       │      │                   of service (memory exhaustion in kadmind) by repeatedly
│                       │      │                   establishing and abandoning GSS authentication contexts. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-772 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [7] : https://access.redhat.com/security/cve/CVE-2026-112320 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [46]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [66]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [67]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [68]: https://linux.oracle.com/cve/CVE-2026-112320.html 
│                       │      │                  ├ [69]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [70]: https://nvd.nist.gov/vuln/detail/CVE-2026-112320 
│                       │      │                  ├ [71]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ╰ [72]: https://www.cve.org/CVERecord?id=CVE-2026-112320 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:40.887Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:49.783Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-112321 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112321 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:aff6224c0437e51cde0de2d0ddf294025be95be3547b34a2fefba
│                       │      │                   edc9a07e366 
│                       │      ├ Title           : krb5: MIT krb5 kadmind unauthenticated memory leak DoS via
│                       │      │                   AUTH_GSSAPI_INIT error paths 
│                       │      ├ Description     : The AUTH_GSSAPI handler in lib/rpc/svc_auth_gssapi.c in MIT
│                       │      │                   Kerberos 5 (aka krb5) does not free decoded arguments on
│                       │      │                   certain error paths, which allows remote attackers to cause
│                       │      │                   a denial of service (memory exhaustion in kadmind) via
│                       │      │                   crafted AUTH_GSSAPI_INIT requests that trigger
│                       │      │                   authentication failures. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-772 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : github.com/krb5/krb5/commit/89ea06778fe893a8fdad483f7
│                       │      │                  │       716fe8309521603 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [8] : https://access.redhat.com/security/cve/CVE-2026-112321 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [47]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [67]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [68]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [69]: https://linux.oracle.com/cve/CVE-2026-112321.html 
│                       │      │                  ├ [70]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [71]: https://nvd.nist.gov/vuln/detail/CVE-2026-112321 
│                       │      │                  ├ [72]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ├ [73]: https://www.cve.org/CVERecord?id=CVE-2026-112321 
│                       │      │                  ╰ [74]: security-tracker.debian.org/tracker/cve-2026-112321 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:41.05Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:49.97Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-112322 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112322 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a901d7f3b6f725c62687459e2d9a8b03c4e1ef9b9e8e1da315843
│                       │      │                   48042c2aa6b 
│                       │      ├ Title           : krb5: MIT krb5 kadmind unauthenticated CPU DoS via
│                       │      │                   AUTH_GSSAPI client states cleanup 
│                       │      ├ Description     : clean_client() in lib/rpc/svc_auth_gssapi.c in MIT Kerberos
│                       │      │                   5 (aka krb5) restarts its scan from the head of the client
│                       │      │                   list after each removal, resulting in quadratic CPU cost.
│                       │      │                   Remote attackers can cause a denial of service (CPU
│                       │      │                   consumption in kadmind) by accumulating a large number of
│                       │      │                   AUTH_GSSAPI client entries. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [2] : github.com/krb5/krb5/commit/8aab893c6eb17125e1518f992
│                       │      │                  │       6bc3593cf19303c 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [9] : https://access.redhat.com/security/cve/CVE-2026-112322 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [48]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [68]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [69]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [70]: https://linux.oracle.com/cve/CVE-2026-112322.html 
│                       │      │                  ├ [71]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [72]: https://nvd.nist.gov/vuln/detail/CVE-2026-112322 
│                       │      │                  ├ [73]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ├ [74]: https://www.cve.org/CVERecord?id=CVE-2026-112322 
│                       │      │                  ╰ [75]: security-tracker.debian.org/tracker/cve-2026-112322 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:41.207Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:50.173Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-112323 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112323 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:af84a74ca7a89ce83b4e963590335e5d4ff539c7e9450d712ce12
│                       │      │                   ff9f1497ca7 
│                       │      ├ Title           : krb5: MIT krb5 kadmind unauthenticated memory exhaustion via
│                       │      │                    failed AUTH_GSSAPI_INIT requests 
│                       │      ├ Description     : The AUTH_GSSAPI handler in lib/rpc/svc_auth_gssapi.c in MIT
│                       │      │                   Kerberos 5 (aka krb5) 1.5.2 and later allows remote
│                       │      │                   attackers to cause a denial of service (memory exhaustion in
│                       │      │                    kadmind) by sending repeated failed AUTH_GSSAPI_INIT
│                       │      │                   requests. Each failed request allocates client state that is
│                       │      │                    only freed after a 15-minute expiration timeout, allowing
│                       │      │                   an attacker to accumulate memory faster than it is
│                       │      │                   reclaimed. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-772 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [2] : github.com/krb5/krb5/commit/8aab893c6eb17125e1518f992
│                       │      │                  │       6bc3593cf19303c 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [9] : https://access.redhat.com/security/cve/CVE-2026-112323 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [48]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [68]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [69]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [70]: https://linux.oracle.com/cve/CVE-2026-112323.html 
│                       │      │                  ├ [71]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [72]: https://nvd.nist.gov/vuln/detail/CVE-2026-112323 
│                       │      │                  ├ [73]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ├ [74]: https://www.cve.org/CVERecord?id=CVE-2026-112323 
│                       │      │                  ╰ [75]: security-tracker.debian.org/tracker/cve-2026-112323 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:41.36Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:50.4Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-118380 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-118380 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4266389ea61c147475d605a7738924251b339013674c015572609
│                       │      │                   89defc5244a 
│                       │      ├ Title           : krb5: kadmind: request alteration and protected information
│                       │      │                   disclosure 
│                       │      ├ Description     : In MIT krb5 release 1.4 and later, an active network
│                       │      │                   attacker can alter the arguments sent by a legitimate client
│                       │      │                    to RPC services protected by RPCSEC_GSS, or cause return
│                       │      │                   values to be sent in plain text. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.4 
│                       │      ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │                         ├ [1] : https://access.redhat.com/security/cve/CVE-2026-118380 
│                       │                         ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                         ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                         ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                         ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                         ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                         ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                         ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                         ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                         ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                         ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                         ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                         ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                         ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                         ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                         ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                         ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                         ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                         ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                         ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                         ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                         ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                         ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                         ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                         ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                         ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                         ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                         ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                         ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                         ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                         ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                         ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                         ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                         ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                         ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                         ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                         ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                         ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                         ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                         ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                         ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107364 
│                       │                         ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107708 
│                       │                         ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107778 
│                       │                         ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107884 
│                       │                         ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-111423 
│                       │                         ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112314 
│                       │                         ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112315 
│                       │                         ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112316 
│                       │                         ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112317 
│                       │                         ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112318 
│                       │                         ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112319 
│                       │                         ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112320 
│                       │                         ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112321 
│                       │                         ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112322 
│                       │                         ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112323 
│                       │                         ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-118380 
│                       │                         ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-119079 
│                       │                         ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71199 
│                       │                         ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71200 
│                       │                         ├ [60]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │                         ├ [61]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │                         ├ [62]: https://linux.oracle.com/cve/CVE-2026-118380.html 
│                       │                         ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                         ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/2
│                       │                         │       026q4/000212.html 
│                       │                         ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-118380 
│                       │                         ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                         ╰ [67]: https://www.cve.org/CVERecord?id=CVE-2026-118380 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-119079 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119079 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7569daaefa20cf51d7581f51e010a574fc95e874b1c369abdc013
│                       │      │                   ddf92167c0b 
│                       │      ├ Title           : krb5: MIT krb5 KDC unauthenticated CPU DoS via quadratic
│                       │      │                   ASN.1 SEQUENCE OF decoding 
│                       │      ├ Description     : decode_sequence_of() in lib/krb5/asn.1/asn1_encode.c in MIT
│                       │      │                   Kerberos 5 (aka krb5) 1.11 and later grows the decoded
│                       │      │                   element array one entry at a time, which allows remote
│                       │      │                   attackers to cause a denial of service (CPU consumption in
│                       │      │                   the KDC) by sending an unauthenticated AS-REQ or TGS-REQ
│                       │      │                   with a large number of elements in a SEQUENCE OF field over
│                       │      │                   TCP. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-408 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [2] : github.com/krb5/krb5/commit/782e5ac4fb1496a79de0b87e1
│                       │      │                  │       fc485f897e97d6d 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [9] : https://access.redhat.com/security/cve/CVE-2026-119079 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [48]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [68]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [69]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [70]: https://linux.oracle.com/cve/CVE-2026-119079.html 
│                       │      │                  ├ [71]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [72]: https://nvd.nist.gov/vuln/detail/CVE-2026-119079 
│                       │      │                  ├ [73]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ├ [74]: https://www.cve.org/CVERecord?id=CVE-2026-119079 
│                       │      │                  ╰ [75]: security-tracker.debian.org/tracker/cve-2026-119079 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:43.023Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T19:17:51.29Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-40355 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40355 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:de7268ebee453223cd9dfbdf24dd7b84dae31598bef741be06b69
│                       │      │                   d3df45d8010 
│                       │      ├ Title           : krb5: MIT Kerberos 5: Denial of Service via NULL pointer
│                       │      │                   dereference in NegoEx mechanism 
│                       │      ├ Description     : In MIT Kerberos 5 (aka krb5) before 1.22.3, there is a NULL
│                       │      │                   pointer dereference if an application calls
│                       │      │                   gss_accept_sec_context() on a system with a NegoEx mechanism
│                       │      │                    registered in /etc/gss/mech. An unauthenticated remote
│                       │      │                   attacker can trigger this, causing the process to terminate
│                       │      │                   in parse_nego_message. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:19357 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:97456 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-40355 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2463368 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2463370 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2463368 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2463370 
│                       │      │                  ├ [7] : https://cems.fun/2026/04/27/krb5-two-unauthenticated-
│                       │      │                  │       network-vulnerabilities.html 
│                       │      │                  ├ [8] : https://cert-portal.siemens.com/productcert/html/ssa-
│                       │      │                  │       019113.html 
│                       │      │                  ├ [9] : https://cert-portal.siemens.com/productcert/html/ssa-
│                       │      │                  │       082556.html 
│                       │      │                  ├ [10]: https://cert-portal.siemens.com/productcert/html/ssa-
│                       │      │                  │       457936.html 
│                       │      │                  ├ [11]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-40355 
│                       │      │                  ├ [13]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-40356 
│                       │      │                  ├ [14]: https://errata.almalinux.org/9/ALSA-2026-19357.html 
│                       │      │                  ├ [15]: https://errata.rockylinux.org/RLSA-2026:97456 
│                       │      │                  ├ [16]: https://github.com/advisories/GHSA-8qgv-wm66-hrmc 
│                       │      │                  ├ [17]: https://github.com/krb5/krb5/commit/2e75f0d9362fb979f
│                       │      │                  │       5fc92829431a590a130929f 
│                       │      │                  ├ [18]: https://linux.oracle.com/cve/CVE-2026-40355.html 
│                       │      │                  ├ [19]: https://linux.oracle.com/errata/ELSA-2026-97456.html 
│                       │      │                  ├ [20]: https://nvd.nist.gov/vuln/detail/CVE-2026-40355 
│                       │      │                  ├ [21]: https://ubuntu.com/security/notices/USN-8585-1 
│                       │      │                  ├ [22]: https://web.mit.edu/kerberos/advisories 
│                       │      │                  ├ [23]: https://web.mit.edu/kerberos/advisories/ 
│                       │      │                  ╰ [24]: https://www.cve.org/CVERecord?id=CVE-2026-40355 
│                       │      ├ PublishedDate   : 2026-04-28T06:16:03.663Z 
│                       │      ╰ LastModifiedDate: 2026-11-10T13:19:06.667Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-40356 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40356 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c046ddceabbd31fa8825910395ed3a7017734abfcb409cc4530bc
│                       │      │                   6adb6565755 
│                       │      ├ Title           : krb5: MIT Kerberos 5 (krb5): Denial of Service via integer
│                       │      │                   underflow and out-of-bounds read 
│                       │      ├ Description     : In MIT Kerberos 5 (aka krb5) before 1.22.3, there is an
│                       │      │                   integer underflow and resultant out-of-bounds read if an
│                       │      │                   application calls gss_accept_sec_context() on a system with
│                       │      │                   a NegoEx mechanism registered in /etc/gss/mech. An
│                       │      │                   unauthenticated remote attacker can trigger this, possibly
│                       │      │                   causing the process to terminate in parse_message. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-191 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:19357 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:97456 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-40356 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2463368 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2463370 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2463368 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2463370 
│                       │      │                  ├ [7] : https://cems.fun/2026/04/27/krb5-two-unauthenticated-
│                       │      │                  │       network-vulnerabilities.html 
│                       │      │                  ├ [8] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-40355 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-40356 
│                       │      │                  ├ [11]: https://errata.almalinux.org/9/ALSA-2026-19357.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:97456 
│                       │      │                  ├ [13]: https://github.com/advisories/GHSA-f7p3-6rhj-p7jv 
│                       │      │                  ├ [14]: https://github.com/krb5/krb5/commit/2e75f0d9362fb979f
│                       │      │                  │       5fc92829431a590a130929f 
│                       │      │                  ├ [15]: https://linux.oracle.com/cve/CVE-2026-40356.html 
│                       │      │                  ├ [16]: https://linux.oracle.com/errata/ELSA-2026-97456.html 
│                       │      │                  ├ [17]: https://nvd.nist.gov/vuln/detail/CVE-2026-40356 
│                       │      │                  ├ [18]: https://ubuntu.com/security/notices/USN-8585-1 
│                       │      │                  ├ [19]: https://web.mit.edu/kerberos/advisories 
│                       │      │                  ├ [20]: https://web.mit.edu/kerberos/advisories/ 
│                       │      │                  ╰ [21]: https://www.cve.org/CVERecord?id=CVE-2026-40356 
│                       │      ├ PublishedDate   : 2026-04-28T07:16:03.197Z 
│                       │      ╰ LastModifiedDate: 2026-10-26T22:10:00.163Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-71199 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-71199 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9b28d69be1dbda7fa4f8326379c2fb79584d115528968da130a81
│                       │      │                   255a6743d62 
│                       │      ├ Title           : krb5: Alteration of authentication indicators in CAMMAC
│                       │      │                   container 
│                       │      ├ Description     : In MIT krb5 release 1.14 and later (since authentication
│                       │      │                   indicator support was added), an authenticated attacker can
│                       │      │                   bypass authentication indicator requirements using an
│                       │      │                   unkeyed checksum in the CAMMAC authdata container. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 8.1 
│                       │      ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │                         ├ [1] : https://access.redhat.com/security/cve/CVE-2026-71199 
│                       │                         ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                         ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                         ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                         ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                         ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                         ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                         ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                         ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                         ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                         ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                         ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                         ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                         ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                         ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                         ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                         ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                         ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                         ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                         ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                         ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                         ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                         ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                         ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                         ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                         ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                         ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                         ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                         ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                         ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                         ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                         ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                         ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                         ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                         ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                         ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                         ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                         ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                         ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                         ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                         ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107364 
│                       │                         ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107708 
│                       │                         ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107778 
│                       │                         ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107884 
│                       │                         ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-111423 
│                       │                         ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112314 
│                       │                         ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112315 
│                       │                         ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112316 
│                       │                         ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112317 
│                       │                         ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112318 
│                       │                         ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112319 
│                       │                         ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112320 
│                       │                         ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112321 
│                       │                         ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112322 
│                       │                         ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112323 
│                       │                         ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-118380 
│                       │                         ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-119079 
│                       │                         ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71199 
│                       │                         ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71200 
│                       │                         ├ [60]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │                         ├ [61]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │                         ├ [62]: https://linux.oracle.com/cve/CVE-2026-71199.html 
│                       │                         ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                         ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/2
│                       │                         │       026q4/000212.html 
│                       │                         ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-71199 
│                       │                         ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                         ╰ [67]: https://www.cve.org/CVERecord?id=CVE-2026-71199 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-71200 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-71200 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:14f8dd4d8bd91873e12f17db394971775e979fe896162da5e6953
│                       │      │                   8320ae98fba 
│                       │      ├ Title           : krb5: Unauthenticated KDC NULL pointer dereference KDC DoS
│                       │      │                   via crafted PKINIT pre-auth request 
│                       │      ├ Description     : If a KDC is configured to allow PKINIT authentication, an
│                       │      │                   unauthenticated attacker can trigger a null pointer
│                       │      │                   dereference, causing the process to terminate. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │                         ├ [1] : https://access.redhat.com/security/cve/CVE-2026-71200 
│                       │                         ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                         ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                         ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                         ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                         ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                         ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                         ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                         ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                         ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                         ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                         ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                         ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                         ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                         ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                         ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                         ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                         ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                         ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                         ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                         ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                         ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                         ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                         ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                         ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                         ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                         ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                         ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                         ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                         ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                         ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                         ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                         ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                         ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                         ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                         ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                         ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                         ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                         ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                         ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                         ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107364 
│                       │                         ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107708 
│                       │                         ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107778 
│                       │                         ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107884 
│                       │                         ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-111423 
│                       │                         ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112314 
│                       │                         ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112315 
│                       │                         ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112316 
│                       │                         ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112317 
│                       │                         ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112318 
│                       │                         ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112319 
│                       │                         ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112320 
│                       │                         ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112321 
│                       │                         ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112322 
│                       │                         ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112323 
│                       │                         ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-118380 
│                       │                         ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-119079 
│                       │                         ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71199 
│                       │                         ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71200 
│                       │                         ├ [60]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │                         ├ [61]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │                         ├ [62]: https://linux.oracle.com/cve/CVE-2026-71200.html 
│                       │                         ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                         ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/2
│                       │                         │       026q4/000212.html 
│                       │                         ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-71200 
│                       │                         ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                         ╰ [67]: https://www.cve.org/CVERecord?id=CVE-2026-71200 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-107708 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107708 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5bbdc7a2e8d2792ec5387e301c71ae3e6d430eb6285ca9420a3f6
│                       │      │                   c713eb263b7 
│                       │      ├ Title           : krb5: krb5: Denial of Service via malformed PAC in S4U2Proxy
│                       │      │                    requests 
│                       │      ├ Description     : MIT krb5 through 1.22.2 contains a NULL pointer dereference
│                       │      │                   vulnerability in the KDC's get_pac_princ_with_realm() that
│                       │      │                   returns success while leaving the client principal NULL on
│                       │      │                   malformed names. A malicious or compromised cross-realm
│                       │      │                   trusted KDC can send an S4U2Proxy request with a PAC
│                       │      │                   carrying a malformed client name to crash krb5kdc and deny
│                       │      │                   authentication. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 4.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107708 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [60]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [61]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [62]: https://github.com/krb5/krb5 
│                       │      │                  ├ [63]: https://github.com/krb5/krb5/blob/krb5-1.22.2-final/s
│                       │      │                  │       rc/kdc/kdc_util.c#L639-L676 
│                       │      │                  ├ [64]: https://github.com/krb5/krb5/commit/a88a18cafa1040a0c
│                       │      │                  │       4f9c8d08288fc98831ec86d 
│                       │      │                  ├ [65]: https://github.com/krb5/krb5/commit/f6e2c397ceda6467e
│                       │      │                  │       bbaab8ed66d4895c9f1d6a7 
│                       │      │                  ├ [66]: https://github.com/krb5/krb5/pull/1510 
│                       │      │                  ├ [67]: https://linux.oracle.com/cve/CVE-2026-107708.html 
│                       │      │                  ├ [68]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [69]: https://nvd.nist.gov/vuln/detail/CVE-2026-107708 
│                       │      │                  ├ [70]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ├ [71]: https://www.cve.org/CVERecord?id=CVE-2026-107708 
│                       │      │                  ╰ [72]: https://www.vulncheck.com/advisories/mit-krb5-through
│                       │      │                          -1.22.2-kdc-null-pointer-dereference-via-s4u2proxy-pa
│                       │      │                          c 
│                       │      ├ PublishedDate   : 2026-10-08T21:17:52.223Z 
│                       │      ╰ LastModifiedDate: 2026-10-14T02:16:57.58Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-107778 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107778 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6dd5cc1e9db291cd2231a7c39a54f418d4a3691048f3dc3feb60a
│                       │      │                   0a8dbf897c7 
│                       │      ├ Title           : krb5: krb5: Denial of Service via crafted forwarded
│                       │      │                   credentials 
│                       │      ├ Description     : MIT Kerberos 5 (krb5) through 1.22.2 contains a NULL pointer
│                       │      │                    dereference in make_cred_list() in rd_cred.c that allows
│                       │      │                   authenticated Kerberos clients to crash services by sending
│                       │      │                   mismatched KRB-CRED arrays. Attackers can send forwarded
│                       │      │                   credentials with more tickets than ticket_info entries
│                       │      │                   through gss_accept_sec_context() to crash GSS-API acceptor
│                       │      │                   services, causing denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107778 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [60]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [61]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [62]: https://github.com/krb5/krb5 
│                       │      │                  ├ [63]: https://github.com/krb5/krb5/blob/krb5-1.22.2-final/s
│                       │      │                  │       rc/lib/krb5/krb/rd_cred.c#L77-L112 
│                       │      │                  ├ [64]: https://github.com/krb5/krb5/commit/48afa9abb89ab2176
│                       │      │                  │       bb20624d87d010b9984fc08 
│                       │      │                  ├ [65]: https://github.com/krb5/krb5/commit/62196e2b269159a54
│                       │      │                  │       65f5b8d0ed7cf6f29c3282a 
│                       │      │                  ├ [66]: https://github.com/krb5/krb5/pull/1511 
│                       │      │                  ├ [67]: https://linux.oracle.com/cve/CVE-2026-107778.html 
│                       │      │                  ├ [68]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [69]: https://nvd.nist.gov/vuln/detail/CVE-2026-107778 
│                       │      │                  ├ [70]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ├ [71]: https://www.cve.org/CVERecord?id=CVE-2026-107778 
│                       │      │                  ╰ [72]: https://www.vulncheck.com/advisories/mit-krb5-through
│                       │      │                          -1.22.2-null-pointer-dereference-via-krb5-rd-cred 
│                       │      ├ PublishedDate   : 2026-10-08T21:17:52.63Z 
│                       │      ╰ LastModifiedDate: 2026-10-09T12:17:09.41Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-107884 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107884 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5782a012177a61add1e9962c7d0b9c2bb5433f7143b8872d331b2
│                       │      │                   15ce7cfacd3 
│                       │      ├ Title           : krb5: Unauthorized key reset of protected principal via
│                       │      │                   kpasswd 
│                       │      ├ Description     : In MIT krb5 release 1.15 and later, a client with kadmin
│                       │      │                   administrative privileges can bypass the lockdown_keys
│                       │      │                   attribute by using the password change protocol instead of
│                       │      │                   the kadmin protocol. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 6.7 
│                       │      ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │                         ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107884 
│                       │                         ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                         ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                         ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                         ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                         ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                         ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                         ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                         ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                         ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                         ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                         ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                         ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                         ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                         ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                         ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                         ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                         ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                         ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                         ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                         ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                         ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                         ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                         ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                         ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                         ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                         ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                         ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                         ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                         ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                         ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                         ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                         ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                         ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                         ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                         ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                         ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                         ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                         ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                         ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                         ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107364 
│                       │                         ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107708 
│                       │                         ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107778 
│                       │                         ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107884 
│                       │                         ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-111423 
│                       │                         ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112314 
│                       │                         ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112315 
│                       │                         ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112316 
│                       │                         ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112317 
│                       │                         ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112318 
│                       │                         ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112319 
│                       │                         ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112320 
│                       │                         ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112321 
│                       │                         ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112322 
│                       │                         ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112323 
│                       │                         ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-118380 
│                       │                         ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-119079 
│                       │                         ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71199 
│                       │                         ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71200 
│                       │                         ├ [60]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │                         ├ [61]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │                         ├ [62]: https://linux.oracle.com/cve/CVE-2026-107884.html 
│                       │                         ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                         ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/2
│                       │                         │       026q4/000212.html 
│                       │                         ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-107884 
│                       │                         ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                         ╰ [67]: https://www.cve.org/CVERecord?id=CVE-2026-107884 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-111423 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111423 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7458c453b1c9479fb441d46c69e57e9935066784aa142f9f3118b
│                       │      │                   8d0b54acc5d 
│                       │      ├ Title           : krb5: Improper authorization via flawed PAC checksum
│                       │      │                   verification 
│                       │      ├ Description     : In MIT krb5 release 1.21 and later, server applications will
│                       │      │                    erroneously treat the PAC within a ticket as verified when
│                       │      │                   the server checksum is invalid. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4.2 
│                       │      ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │                         ├ [1] : https://access.redhat.com/security/cve/CVE-2026-111423 
│                       │                         ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                         ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                         ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                         ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                         ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                         ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                         ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                         ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                         ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                         ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                         ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                         ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                         ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                         ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                         ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                         ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                         ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                         ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                         ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                         ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                         ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                         ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                         ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                         ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                         ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                         ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                         ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                         ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                         ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                         ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                         ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                         ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                         ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                         ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                         ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                         ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                         ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                         ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                         ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                         ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107364 
│                       │                         ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107708 
│                       │                         ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107778 
│                       │                         ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-107884 
│                       │                         ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-111423 
│                       │                         ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112314 
│                       │                         ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112315 
│                       │                         ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112316 
│                       │                         ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112317 
│                       │                         ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112318 
│                       │                         ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112319 
│                       │                         ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112320 
│                       │                         ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112321 
│                       │                         ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112322 
│                       │                         ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-112323 
│                       │                         ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-118380 
│                       │                         ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-119079 
│                       │                         ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71199 
│                       │                         ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │                         │       26-71200 
│                       │                         ├ [60]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │                         ├ [61]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │                         ├ [62]: https://linux.oracle.com/cve/CVE-2026-111423.html 
│                       │                         ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                         ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/2
│                       │                         │       026q4/000212.html 
│                       │                         ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-111423 
│                       │                         ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                         ╰ [67]: https://www.cve.org/CVERecord?id=CVE-2026-111423 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-112314 
│                       │      ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 7ede7898c8ea6433 
│                       │      ├ InstalledVersion: 1.22.2-r1 
│                       │      ├ FixedVersion    : 1.22.3-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112314 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8425b25e8f47135aa393ea7a13d1fbf94c926bdb458d898dea839
│                       │      │                   e8e44a75b86 
│                       │      ├ Title           : krb5: MIT krb5 GSS-RPC client memory leak on XID mismatch
│                       │      │                   retries 
│                       │      ├ Description     : clnttcp_call() in lib/rpc/clnt_tcp.c in MIT Kerberos 5 (aka
│                       │      │                   krb5) does not free the RPC reply verifier between retries,
│                       │      │                   which allows remote attackers to cause a denial of service
│                       │      │                   (memory leak in GSS-RPC client programs) by injecting RPC
│                       │      │                   replies with mismatched XIDs or by triggering authentication
│                       │      │                    retries. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-772 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:97811 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:99625 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:99715 
│                       │      │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:99716 
│                       │      │                  ├ [7] : https://access.redhat.com/security/cve/CVE-2026-112314 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2478440 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2478445 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2478446 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2478447 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2478448 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2478449 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2478672 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2478684 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/2478792 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/2479209 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/2479231 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/2479331 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/2479394 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/2479403 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/2548262 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/2548269 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/2563453 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/2563461 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/2569161 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │      │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │      │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │      │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │      │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │      │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │      │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │      │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │      │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │      │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │      │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │      │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │      │                  ├ [40]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │      │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │      │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │      │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │      │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │      │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │      │                  ├ [46]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107364 
│                       │      │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107708 
│                       │      │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107778 
│                       │      │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107884 
│                       │      │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-111423 
│                       │      │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112314 
│                       │      │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112315 
│                       │      │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112316 
│                       │      │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112317 
│                       │      │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112318 
│                       │      │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112319 
│                       │      │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112320 
│                       │      │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112321 
│                       │      │                  ├ [60]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112322 
│                       │      │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-112323 
│                       │      │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118380 
│                       │      │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-119079 
│                       │      │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71199 
│                       │      │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-71200 
│                       │      │                  ├ [66]: https://errata.almalinux.org/9/ALSA-2026-99715.html 
│                       │      │                  ├ [67]: https://errata.rockylinux.org/RLSA-2026:99715 
│                       │      │                  ├ [68]: https://linux.oracle.com/cve/CVE-2026-112314.html 
│                       │      │                  ├ [69]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │      │                  ├ [70]: https://nvd.nist.gov/vuln/detail/CVE-2026-112314 
│                       │      │                  ├ [71]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │      │                  ╰ [72]: https://www.cve.org/CVERecord?id=CVE-2026-112314 
│                       │      ├ PublishedDate   : 2026-11-09T19:16:39.867Z 
│                       │      ╰ LastModifiedDate: 2026-11-25T03:17:27.71Z 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 54053281f5effac8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:804f35e8bd02c51df31609edb6b2d8112f13ca5fdee11a7c5e1d7
│                       │      │                   c7ee203d2df 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │      │                   certificate in CMS encryption 
│                       │      ├ Description     : Issue summary: Encrypting a CMS message to an EC certificate
│                       │      │                    whose group order
│                       │      │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │      │                   indefinitely.
│                       │      │                   
│                       │      │                   Impact summary: An attacker able to supply the recipient
│                       │      │                   certificate to an
│                       │      │                   application performing CMS encryption can cause that
│                       │      │                   application to loop
│                       │      │                   indefinitely, consuming CPU and resulting in Denial of
│                       │      │                   Service.
│                       │      │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │      │                   ('Infinite Loop')
│                       │      │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │      │                   message to one or
│                       │      │                   more recipient certificates and, for an EC recipient,
│                       │      │                   generate an ephemeral
│                       │      │                   key in the recipient's group. If the certificate declares a
│                       │      │                   group order of 1,
│                       │      │                   random scalar generation can only produce zero. The key
│                       │      │                   generation routine
│                       │      │                   then retries without limit while waiting for a nonzero
│                       │      │                   private scalar, so the
│                       │      │                   call never returns.
│                       │      │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │      │                   path. An application
│                       │      │                   is exposed only if it calls CMS_encrypt() or
│                       │      │                   CMS_encrypt_ex() with a recipient
│                       │      │                   certificate whose EC parameters are attacker-controlled.
│                       │      │                   Certificates with
│                       │      │                   normal EC group orders do not trigger the loop.
│                       │      │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │      │                   default builds.
│                       │      │                   These versions are affected only when configured with the
│                       │      │                   enable-ec_explicit_curves option.
│                       │      │                   The result is a hang that consumes a CPU core until the
│                       │      │                   process is
│                       │      │                   interrupted, a Denial of Service. The severity is Low
│                       │      │                   because the attacker
│                       │      │                   must supply the recipient certificate and the application
│                       │      │                   must choose to
│                       │      │                   encrypt to it; ordinary CMS encryption to trusted recipients
│                       │      │                    is unaffected.
│                       │      │                   The fix makes EC key generation fail when the group has no
│                       │      │                   valid nonzero
│                       │      │                   private scalar, instead of retrying indefinitely.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │      │                   The FIPS provider
│                       │      │                   does not support arbitrary explicit EC domain parameters, so
│                       │      │                    an order-1 group
│                       │      │                   is rejected during key import before the vulnerable key
│                       │      │                   generation path is
│                       │      │                   reached. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-835 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/36e15b618dec
│                       │      │                  │      dff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/a0051cfe699b
│                       │      │                  │      f5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a8531368ddb1
│                       │      │                  │      f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 54053281f5effac8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7f9d17b9c090da7870610bf109f796080cbec3877f0ffc08be5c1
│                       │      │                   2e22219a2cd 
│                       │      ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │      │                   CRYPTO frame processing 
│                       │      ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can release
│                       │      │                    packet storage
│                       │      │                   while the TLS record layer retains a direct pointer into
│                       │      │                   that storage causing
│                       │      │                   use after free.
│                       │      │                   
│                       │      │                   Impact summary: A malicious QUIC server can cause a
│                       │      │                   heap-use-after-free read
│                       │      │                   in the OpenSSL QUIC client. The server can also identify one
│                       │      │                    allocator-adjacent
│                       │      │                   byte through the client's protected Handshake response.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: During CRYPTO stream processing, a pointer into
│                       │      │                    the first frame's
│                       │      │                   memory on the stream is lent to the TLS handshake
│                       │      │                   processing. The memory
│                       │      │                   must remain stable until it is processed and released.
│                       │      │                   However the processing
│                       │      │                   of retransmitted CRYPTO frames could release the memory if
│                       │      │                   the retransmitted
│                       │      │                   frame fully overlapped the existing frame. This then causes
│                       │      │                   use-after-free read
│                       │      │                   when the TLS handshake processing continues.
│                       │      │                   The use-after-free read can lead to a Denial-of-Service of
│                       │      │                   the client
│                       │      │                   application or a minor leak of information about the heap
│                       │      │                   memory contents
│                       │      │                   that might be overwritten with other data, subsequently
│                       │      │                   allocated by
│                       │      │                   the application, to the peer.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside of
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/dd90ceb99a3c
│                       │      │                  │      2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ec9d4de9d039
│                       │      │                  │      89b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f6244675833e
│                       │      │                  │      097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 54053281f5effac8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1eae8dc1e83366bf3d040993e89e16c3d62dbd76392159cf7cd80
│                       │      │                   b4eafd70250 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │      │                   in AES-GCM-SIV 
│                       │      ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │      │                   expected nonce
│                       │      │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │      │                   out-of-bounds read.
│                       │      │                   Supplying a longer IV is silently truncated instead of
│                       │      │                   rejected.
│                       │      │                   
│                       │      │                   Impact summary: An application passing a caller-supplied IV
│                       │      │                   of the wrong
│                       │      │                   length may crash or read beyond its buffer. Because trailing
│                       │      │                    IV bytes are
│                       │      │                   ignored, an attacker who knows one message and tag may forge
│                       │      │                    messages under a
│                       │      │                   different IV.
│                       │      │                   CWE: CWE-125: Out-of-bounds Read
│                       │      │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │      │                   nonce into its
│                       │      │                   internal state using a copy whose length is taken from the
│                       │      │                   expected nonce size
│                       │      │                   rather than from the length the caller actually provided.
│                       │      │                   When the caller
│                       │      │                   passes a shorter IV, the copy reads past the end of the
│                       │      │                   caller's buffer;
│                       │      │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │      │                   through
│                       │      │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │      │                   caller passes a
│                       │      │                   longer IV, the implementation silently discards the trailing
│                       │      │                    bytes instead of
│                       │      │                   rejecting the length.
│                       │      │                   The truncation breaks the binding between the IV and the
│                       │      │                   computed
│                       │      │                   authentication tag. An attacker who has observed a message
│                       │      │                   and its tag under
│                       │      │                   one IV can produce a message and tag that verify under a
│                       │      │                   different IV whose
│                       │      │                   first bytes match, since the surplus bytes never influence
│                       │      │                   the computation.
│                       │      │                   The message itself is unchanged, so this is a failure of IV
│                       │      │                   commitment rather
│                       │      │                   than a classic existential forgery.
│                       │      │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │      │                   equivalent provider
│                       │      │                   cipher initialization) with an IV length other than the
│                       │      │                   standard 12 bytes for
│                       │      │                   AES-GCM-SIV are affected. The severity is limited because
│                       │      │                   the out-of-bounds
│                       │      │                   read is small and attacker-controlled only in length, and
│                       │      │                   the forgery requires
│                       │      │                   an unusual IV length choice by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected by this issue, as
│                       │      │                   AES-GCM-SIV is not an
│                       │      │                   approved algorithm. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/257a3427aa0e
│                       │      │                  │      f8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/510872388f5d
│                       │      │                  │      145cf870868b3d288a23822cb776 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/70a47ac78b6f
│                       │      │                  │      3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 54053281f5effac8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c38f8ce9c44f942ff58e603bd874a96e23eaf378f20cab487c104
│                       │      │                   4257965ff9e 
│                       │      ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │      │                   memory in QUIC peer detection 
│                       │      ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │      │                   detection, may allow
│                       │      │                   uninitialized stack data to leak into the received address
│                       │      │                   which is then used
│                       │      │                   as the destination for outgoing packets.
│                       │      │                   
│                       │      │                   Impact summary: Applications using QUIC's automated peer
│                       │      │                   detection mechanism
│                       │      │                   may receive an invalid address, leading to connection loss
│                       │      │                   and disclosure of
│                       │      │                   uninitialized stack data to an attacker observing the
│                       │      │                   outgoing network traffic.
│                       │      │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │      │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │      │                   which, when using an
│                       │      │                   already connected socket, it will auto-detect the peer
│                       │      │                   address during the SSL
│                       │      │                   handshake.  This feature uses the getpeername() function,
│                       │      │                   passing a buffer of
│                       │      │                   sufficient length to hold any supported address family, but
│                       │      │                   passes a buffer
│                       │      │                   length that is only sized such that larger addresses, such
│                       │      │                   as IPv6, cannot be
│                       │      │                   retrieved. The getpeername() function however, still returns
│                       │      │                    the full address
│                       │      │                   length, which is accepted as the valid input buffer length,
│                       │      │                   leading to the
│                       │      │                   address buffer containing uninitialized stack data instead
│                       │      │                   of the actual peer
│                       │      │                   address. The invalid peer address is then used as
│                       │      │                   destination for the outgoing
│                       │      │                   packets which leads to a connectivity breakage and a leakage
│                       │      │                    of the
│                       │      │                   uninitialized stack data to passive network observers.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │      │                   affected by this CVE as
│                       │      │                   the affected protocol is not implemented in the FIPS
│                       │      │                   module. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-457 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/1a73dc590cba
│                       │      │                  │      d62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/7b4f5344aa04
│                       │      │                  │      01e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/911eee8eb755
│                       │      │                  │      0b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 54053281f5effac8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a2c82ba6312500ea958b51ad6a95dfd323121cac6abb5c3cd0d67
│                       │      │                   f798025e0f1 
│                       │      ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │      │                   zero-length AAD update 
│                       │      ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │      │                   zero-length Additional
│                       │      │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │      │                   supplied so far,
│                       │      │                   instead of leaving the AAD unchanged. An application that
│                       │      │                   supplies its AAD in
│                       │      │                   several fragments, one of which is empty, therefore produces
│                       │      │                    or verifies
│                       │      │                   messages whose authentication tag does not cover the AAD
│                       │      │                   supplied before
│                       │      │                   the empty fragment.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    alongside a
│                       │      │                   message is silently left unauthenticated. An attacker can
│                       │      │                   forge the AAD of such
│                       │      │                   a message.
│                       │      │                   CWE: CWE-325: Missing Cryptographic Step
│                       │      │                   Description: An application passing AAD in multiple chunks
│                       │      │                   of which some have
│                       │      │                   zero length will have the previous AAD chunks effectively
│                       │      │                   unauthenticated. Also,
│                       │      │                   on context re-initialisation, the AAD was not reset, which
│                       │      │                   meant that any AAD
│                       │      │                   accumulated from the previous context usage were also
│                       │      │                   included in the AAD of the
│                       │      │                   new message.
│                       │      │                   The fix makes a zero-length AAD update a no-op and clears
│                       │      │                   any accumulated AAD
│                       │      │                   whenever the context is re-initialised with a key or a
│                       │      │                   nonce.
│                       │      │                   A re-initialisation that only changes parameters keeps the
│                       │      │                   AAD.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │      │                   FIPS approved
│                       │      │                   algorithm and is implemented only in the default provider,
│                       │      │                   outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-325 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/159e1de0c448
│                       │      │                  │      d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/2f5fc833ff9b
│                       │      │                  │      5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/6747b1a27881
│                       │      │                  │      6dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-113351 
│                       │      ├ PkgID           : libexpat@2.9.0-r0 
│                       │      ├ PkgName         : libexpat 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : f82f4662e57daf87 
│                       │      ├ InstalledVersion: 2.9.0-r0 
│                       │      ├ FixedVersion    : 2.10.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-113351 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8dd66cc5230fd2ca2ece4b17966af2a2e30076f4c3735fd097714
│                       │      │                   8a046a15878 
│                       │      ├ Title           : expat: expat: Denial of Service via improper memory tracking
│                       │      │                    in XML_ParserReset 
│                       │      ├ Description     : libexpat 2.7.2 through 2.9.0 contains a denial of service
│                       │      │                   vulnerability because XML_ParserReset zeroes the direct byte
│                       │      │                    count but never offsets tracked heap allocations. Attackers
│                       │      │                    can submit a large XML document so later documents on the
│                       │      │                   same reset parser fail with XML_ERROR_NO_MEMORY until it is
│                       │      │                   recreated. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-909 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector : CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                  │        │            N/A:H 
│                       │      │                  │        ├ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/
│                       │      │                  │        │            VI:N/VA:H/SC:N/SI:N/SA:N 
│                       │      │                  │        ├ V3Score  : 7.5 
│                       │      │                  │        ╰ V40Score : 8.2 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:100679 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-113351 
│                       │      │                  ├ [2] : https://advisory.echohq.com/cve/cve-2026-113351 
│                       │      │                  ├ [3] : https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=115
│                       │      │                  │       1840 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2556110 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2562538 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2562544 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2556110 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2559312 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2562538 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2562544 
│                       │      │                  ├ [11]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-113351 
│                       │      │                  ├ [13]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-115506 
│                       │      │                  ├ [14]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-117610 
│                       │      │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118370 
│                       │      │                  ├ [16]: https://docs.bell-sw.com/security/cves/cve-2026-113351 
│                       │      │                  ├ [17]: https://errata.almalinux.org/9/ALSA-2026-100679.html 
│                       │      │                  ├ [18]: https://errata.rockylinux.org/RLSA-2026:100679 
│                       │      │                  ├ [19]: https://github.com/cveproject/cvelistv5/tree/main/cve
│                       │      │                  │       s/2026/113xxx/cve-2026-113351.json 
│                       │      │                  ├ [20]: https://github.com/libexpat/libexpat 
│                       │      │                  ├ [21]: https://github.com/libexpat/libexpat/blob/a76b1174c1e
│                       │      │                  │       a52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#L1
│                       │      │                  │       560 
│                       │      │                  ├ [22]: https://github.com/libexpat/libexpat/blob/a76b1174c1e
│                       │      │                  │       a52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#L8
│                       │      │                  │       60-L884 
│                       │      │                  ├ [23]: https://github.com/libexpat/libexpat/blob/a76b1174c1e
│                       │      │                  │       a52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#l1
│                       │      │                  │       560 
│                       │      │                  ├ [24]: https://github.com/libexpat/libexpat/blob/a76b1174c1e
│                       │      │                  │       a52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#l8
│                       │      │                  │       60-l884 
│                       │      │                  ├ [25]: https://github.com/libexpat/libexpat/pull/1431 
│                       │      │                  ├ [26]: https://linux.oracle.com/cve/CVE-2026-113351.html 
│                       │      │                  ├ [27]: https://linux.oracle.com/errata/ELSA-2026-100681.html 
│                       │      │                  ├ [28]: https://nvd.nist.gov/vuln/detail/CVE-2026-113351 
│                       │      │                  ├ [29]: https://nvd.nist.gov/vuln/detail/cve-2026-113351 
│                       │      │                  ├ [30]: https://security-tracker.debian.org/tracker/cve-2026-
│                       │      │                  │       113351 
│                       │      │                  ├ [31]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │      │                  ├ [32]: https://www.cve.org/CVERecord?id=CVE-2026-113351 
│                       │      │                  ╰ [33]: https://www.vulncheck.com/advisories/libexpat-2.7.2-t
│                       │      │                          hrough-2.9.0-denial-of-service-via-xml-parserreset 
│                       │      ├ PublishedDate   : 2026-10-20T11:17:19.363Z 
│                       │      ╰ LastModifiedDate: 2026-11-03T21:26:47.25Z 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-115506 
│                       │      ├ PkgID           : libexpat@2.9.0-r0 
│                       │      ├ PkgName         : libexpat 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : f82f4662e57daf87 
│                       │      ├ InstalledVersion: 2.9.0-r0 
│                       │      ├ FixedVersion    : 2.10.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115506 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:95c81d8fc8e07830fe7b41903ae6951ef922014663af25763eea7
│                       │      │                   1a42a87359e 
│                       │      ├ Title           : expat: expat: Denial of Service via delayed entity
│                       │      │                   amplification detection 
│                       │      ├ Description     : libexpat through 2.9.0 contains a denial of service
│                       │      │                   vulnerability because billion laughs protection in
│                       │      │                   accountingDiffTolerated() in xmlparse.c detects entity
│                       │      │                   amplification too late. Attackers can supply a moderately
│                       │      │                   sized XML document with a large DTD and nested entity
│                       │      │                   expansions to consume tens of seconds of CPU per parse. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-776 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector : CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                  │        │            N/A:H 
│                       │      │                  │        ├ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/
│                       │      │                  │        │            VI:N/VA:H/SC:N/SI:N/SA:N 
│                       │      │                  │        ├ V3Score  : 7.5 
│                       │      │                  │        ╰ V40Score : 8.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:100679 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-115506 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2556110 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2562538 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2562544 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2556110 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2559312 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2562538 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2562544 
│                       │      │                  ├ [9] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-113351 
│                       │      │                  ├ [11]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-115506 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-117610 
│                       │      │                  ├ [13]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118370 
│                       │      │                  ├ [14]: https://errata.almalinux.org/9/ALSA-2026-100679.html 
│                       │      │                  ├ [15]: https://errata.rockylinux.org/RLSA-2026:100679 
│                       │      │                  ├ [16]: https://github.com/hannob/lololol 
│                       │      │                  ├ [17]: https://github.com/libexpat/libexpat 
│                       │      │                  ├ [18]: https://github.com/libexpat/libexpat/issues/1160 
│                       │      │                  ├ [19]: https://github.com/libexpat/libexpat/pull/1433 
│                       │      │                  ├ [20]: https://linux.oracle.com/cve/CVE-2026-115506.html 
│                       │      │                  ├ [21]: https://linux.oracle.com/errata/ELSA-2026-102193.html 
│                       │      │                  ├ [22]: https://nvd.nist.gov/vuln/detail/CVE-2026-115506 
│                       │      │                  ├ [23]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │      │                  ├ [24]: https://www.cve.org/CVERecord?id=CVE-2026-115506 
│                       │      │                  ╰ [25]: https://www.vulncheck.com/advisories/libexpat-through
│                       │      │                          -2.9.0-denial-of-service-via-billion-laughs-detection
│                       │      │                          -delay 
│                       │      ├ PublishedDate   : 2026-10-22T20:17:06.62Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T18:27:06.127Z 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-117610 
│                       │      ├ PkgID           : libexpat@2.9.0-r0 
│                       │      ├ PkgName         : libexpat 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : f82f4662e57daf87 
│                       │      ├ InstalledVersion: 2.9.0-r0 
│                       │      ├ FixedVersion    : 2.10.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-117610 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:45d1861a2d24a1afb91697d758c1a21212fde659f8bdbbb8ccfb2
│                       │      │                   50b71a6e086 
│                       │      ├ Title           : expat: expat: Denial of Service via NULL pointer dereference
│                       │      │                    in external entity parsing 
│                       │      ├ Description     : libexpat through 2.9.0 contains a NULL pointer dereference
│                       │      │                   vulnerability in externalEntityInitProcessor2() in
│                       │      │                   lib/xmlparse.c that mishandles the XML_TOK_NONE token from
│                       │      │                   empty input. Attackers who control stream chunking can force
│                       │      │                    an empty non-final first parse on an external entity
│                       │      │                   subparser, causing a later parse to crash the application.[
│                       │      │                   m 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector : CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                  │        │            N/A:H 
│                       │      │                  │        ├ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/
│                       │      │                  │        │            VI:N/VA:H/SC:N/SI:N/SA:N 
│                       │      │                  │        ├ V3Score  : 7.5 
│                       │      │                  │        ╰ V40Score : 8.2 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:100679 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-117610 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2556110 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2562538 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2562544 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2556110 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2559312 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2562538 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2562544 
│                       │      │                  ├ [9] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-113351 
│                       │      │                  ├ [11]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-115506 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-117610 
│                       │      │                  ├ [13]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118370 
│                       │      │                  ├ [14]: https://errata.almalinux.org/9/ALSA-2026-100679.html 
│                       │      │                  ├ [15]: https://errata.rockylinux.org/RLSA-2026:100679 
│                       │      │                  ├ [16]: https://github.com/libexpat/libexpat 
│                       │      │                  ├ [17]: https://github.com/libexpat/libexpat/blob/a76b1174c1e
│                       │      │                  │       a52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#L3
│                       │      │                  │       468-L3510 
│                       │      │                  ├ [18]: https://github.com/libexpat/libexpat/commit/7b0d50e4b
│                       │      │                  │       1d16fafd55876260701e04279a7489d 
│                       │      │                  ├ [19]: https://github.com/libexpat/libexpat/commit/bfc28346f
│                       │      │                  │       a3efeb8ca56c17437d24a7344e5feab 
│                       │      │                  ├ [20]: https://github.com/libexpat/libexpat/commit/cedb704d2
│                       │      │                  │       cad9d6ef77f8f172104d3e751eccfd2 
│                       │      │                  ├ [21]: https://github.com/libexpat/libexpat/pull/1444 
│                       │      │                  ├ [22]: https://linux.oracle.com/cve/CVE-2026-117610.html 
│                       │      │                  ├ [23]: https://linux.oracle.com/errata/ELSA-2026-102193.html 
│                       │      │                  ├ [24]: https://nvd.nist.gov/vuln/detail/CVE-2026-117610 
│                       │      │                  ├ [25]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │      │                  ├ [26]: https://www.cve.org/CVERecord?id=CVE-2026-117610 
│                       │      │                  ╰ [27]: https://www.vulncheck.com/advisories/libexpat-through
│                       │      │                          -2.9.0-null-pointer-dereference-via-external-entity-s
│                       │      │                          ubparser 
│                       │      ├ PublishedDate   : 2026-10-28T03:17:12.777Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T16:17:35.787Z 
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-118370 
│                       │      ├ PkgID           : libexpat@2.9.0-r0 
│                       │      ├ PkgName         : libexpat 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : f82f4662e57daf87 
│                       │      ├ InstalledVersion: 2.9.0-r0 
│                       │      ├ FixedVersion    : 2.10.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-118370 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f89fc1a093b3adaae663a4489f3019e4f977411072591098b2704
│                       │      │                   f574adeeda4 
│                       │      ├ Title           : expat: expat: Denial of Service via integer overflow during
│                       │      │                   XML attribute parsing 
│                       │      ├ Description     : libexpat through 2.9.0 contains a signed integer overflow
│                       │      │                   vulnerability in storeAtts() in lib/xmlparse.c that allows
│                       │      │                   attackers to trigger out-of-bounds writes via oversized
│                       │      │                   attribute counts. Attackers can supply a multi-gigabyte
│                       │      │                   document with a start tag carrying over 2^30 attributes to
│                       │      │                   overflow attIndex and nPrefixes, crashing applications or
│                       │      │                   corrupting heap memory. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-190 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector : CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                  │        │            L/A:H 
│                       │      │                  │        ├ V40Vector: CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/
│                       │      │                  │        │            VI:N/VA:H/SC:N/SI:N/SA:N 
│                       │      │                  │        ├ V3Score  : 8.2 
│                       │      │                  │        ╰ V40Score : 8.2 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 8.2 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:100679 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-118370 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2556110 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2562538 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2562544 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2556110 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2559312 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2562538 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2562544 
│                       │      │                  ├ [9] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-113351 
│                       │      │                  ├ [11]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-115506 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-117610 
│                       │      │                  ├ [13]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-118370 
│                       │      │                  ├ [14]: https://errata.almalinux.org/9/ALSA-2026-100679.html 
│                       │      │                  ├ [15]: https://errata.rockylinux.org/RLSA-2026:100679 
│                       │      │                  ├ [16]: https://github.com/libexpat/libexpat 
│                       │      │                  ├ [17]: https://github.com/libexpat/libexpat/blob/a76b1174c1e
│                       │      │                  │       a52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#L4
│                       │      │                  │       138-L4140 
│                       │      │                  ├ [18]: https://github.com/libexpat/libexpat/commit/1bac53c4f
│                       │      │                  │       c460a03cd9860f39501c7979f6750ae 
│                       │      │                  ├ [19]: https://github.com/libexpat/libexpat/commit/621cb2c78
│                       │      │                  │       b253ee023a86bc91d6ddb048481c04c 
│                       │      │                  ├ [20]: https://github.com/libexpat/libexpat/pull/1450 
│                       │      │                  ├ [21]: https://linux.oracle.com/cve/CVE-2026-118370.html 
│                       │      │                  ├ [22]: https://linux.oracle.com/errata/ELSA-2026-102193.html 
│                       │      │                  ├ [23]: https://nvd.nist.gov/vuln/detail/CVE-2026-118370 
│                       │      │                  ├ [24]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │      │                  ├ [25]: https://www.cve.org/CVERecord?id=CVE-2026-118370 
│                       │      │                  ╰ [26]: https://www.vulncheck.com/advisories/libexpat-through
│                       │      │                          -2.9.0-integer-overflow-in-storeatts-via-attindex-and
│                       │      │                          -nprefixes 
│                       │      ├ PublishedDate   : 2026-10-28T03:17:13.293Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T20:17:37.377Z 
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-124317 
│                       │      ├ PkgID           : libexpat@2.9.0-r0 
│                       │      ├ PkgName         : libexpat 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : f82f4662e57daf87 
│                       │      ├ InstalledVersion: 2.9.0-r0 
│                       │      ├ FixedVersion    : 2.11.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124317 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:de081f685f5ddf9d4a6cb860fdbab5d41d43f449a213de103142d
│                       │      │                   39be1e43af4 
│                       │      ├ Title           : libexpat through 2.10.0 contains an out-of-bounds read
│                       │      │                   vulnerability i ... 
│                       │      ├ Description     : libexpat through 2.10.0 contains an out-of-bounds read
│                       │      │                   vulnerability in unknown_toUtf8() and unknown_toUtf16() in
│                       │      │                   xmltok.c when handling application-registered unknown
│                       │      │                   encodings. Attackers can supply a document ending in a
│                       │      │                   truncated multibyte sequence so the convert callback reads
│                       │      │                   past the parse buffer, leaking adjacent memory or crashing
│                       │      │                   applications. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-126 
│                       │      ├ VendorSeverity   ─ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://github.com/libexpat/libexpat 
│                       │      │                  ├ [1]: https://github.com/libexpat/libexpat/blob/a70841d9ffa6
│                       │      │                  │      4ddde29ab824ed6305035ebe4c47/expat/lib/xmltok.c#L1274-
│                       │      │                  │      L1322 
│                       │      │                  ├ [2]: https://github.com/libexpat/libexpat/pull/1492 
│                       │      │                  ├ [3]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │      │                  ├ [4]: https://www.cve.org/CVERecord?id=CVE-2026-124317 
│                       │      │                  ╰ [5]: https://www.vulncheck.com/advisories/libexpat-through-
│                       │      │                         2.10.0-out-of-bounds-read-via-unknown-toutf8-and-unkno
│                       │      │                         wn-toutf16 
│                       │      ├ PublishedDate   : 2026-11-07T15:17:16.08Z 
│                       │      ╰ LastModifiedDate: 2026-11-11T05:19:36.56Z 
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-128241 
│                       │      ├ PkgID           : libexpat@2.9.0-r0 
│                       │      ├ PkgName         : libexpat 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : f82f4662e57daf87 
│                       │      ├ InstalledVersion: 2.9.0-r0 
│                       │      ├ FixedVersion    : 2.11.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128241 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:61ce9ea0accb343be5186f6ea5c68a52e7894c3d784293be2a23f
│                       │      │                   ad7c9338985 
│                       │      ├ Title           : The xmlwf tool in libexpat through 2.10.0 contains a symlink
│                       │      │                    following ... 
│                       │      ├ Description     : The xmlwf tool in libexpat through 2.10.0 contains a symlink
│                       │      │                    following vulnerability because -d output mode opens files
│                       │      │                   with fopen("wb"), which follows symbolic links. Local
│                       │      │                   attackers with write access to the output directory can
│                       │      │                   plant a symlink at the expected output name to truncate or
│                       │      │                   overwrite files writable by the xmlwf user. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ─ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://github.com/libexpat/libexpat 
│                       │      │                  ├ [1]: https://github.com/libexpat/libexpat/blob/R_2_10_0/exp
│                       │      │                  │      at/xmlwf/xmlwf.c#L1272-L1275 
│                       │      │                  ├ [2]: https://github.com/libexpat/libexpat/blob/R_2_10_0/exp
│                       │      │                  │      at/xmlwf/xmlwf.c#L1338-L1347 
│                       │      │                  ├ [3]: https://github.com/libexpat/libexpat/pull/1502 
│                       │      │                  ├ [4]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │      │                  ├ [5]: https://www.cve.org/CVERecord?id=CVE-2026-128241 
│                       │      │                  ╰ [6]: https://www.vulncheck.com/advisories/libexpat-xmlwf-th
│                       │      │                         rough-2.10.0-symlink-following-via-d-output-directory
│                       │      │                         [m 
│                       │      ├ PublishedDate   : 2026-11-13T10:18:12.01Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T14:17:38.427Z 
│                       ├ [35] ╭ VulnerabilityID : CVE-2026-134703 
│                       │      ├ PkgID           : libexpat@2.9.0-r0 
│                       │      ├ PkgName         : libexpat 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : f82f4662e57daf87 
│                       │      ├ InstalledVersion: 2.9.0-r0 
│                       │      ├ FixedVersion    : 2.11.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-134703 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f6aa6416be17006776ef757efed27ccff10d1a3ea9604bebe6a0c
│                       │      │                   6d301c7247a 
│                       │      ├ Title           : libexpat through 2.10.0 contains an improper Unicode
│                       │      │                   handling vulnerab ... 
│                       │      ├ Description     : libexpat through 2.10.0 contains an improper Unicode
│                       │      │                   handling vulnerability in DEFINE_UTF16_TO_UTF16 conversion
│                       │      │                   functions in xmltok.c that can split valid surrogate pairs
│                       │      │                   when output space is limited. In XML_UNICODE builds parsing
│                       │      │                   non-native byte order UTF-16 input, attackers can supply
│                       │      │                   crafted documents that deliver lone high surrogates to
│                       │      │                   character data and default handlers. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-176 
│                       │      ├ VendorSeverity   ─ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://github.com/libexpat/libexpat/blob/R_2_10_0/exp
│                       │      │                  │      at/lib/xmltok.c 
│                       │      │                  ├ [1]: https://github.com/libexpat/libexpat/commit/702389c818
│                       │      │                  │      cb402f2423fa998fa11907d621959f 
│                       │      │                  ├ [2]: https://github.com/libexpat/libexpat/pull/1519 
│                       │      │                  ├ [3]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │      │                  ├ [4]: https://www.cve.org/CVERecord?id=CVE-2026-134703 
│                       │      │                  ╰ [5]: https://www.vulncheck.com/advisories/libexpat-through-
│                       │      │                         2.10.0-isolated-high-surrogate-via-utf-16-conversion[
│                       │      │                         m 
│                       │      ├ PublishedDate   : 2026-11-22T02:17:09.447Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T21:17:01.093Z 
│                       ├ [36] ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 52d21906cb1f954c 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ffaef93a0eaa1465b98a155fac7818af2df51c752debc6d64d56b
│                       │      │                   5f6db8e81c4 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │      │                   certificate in CMS encryption 
│                       │      ├ Description     : Issue summary: Encrypting a CMS message to an EC certificate
│                       │      │                    whose group order
│                       │      │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │      │                   indefinitely.
│                       │      │                   
│                       │      │                   Impact summary: An attacker able to supply the recipient
│                       │      │                   certificate to an
│                       │      │                   application performing CMS encryption can cause that
│                       │      │                   application to loop
│                       │      │                   indefinitely, consuming CPU and resulting in Denial of
│                       │      │                   Service.
│                       │      │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │      │                   ('Infinite Loop')
│                       │      │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │      │                   message to one or
│                       │      │                   more recipient certificates and, for an EC recipient,
│                       │      │                   generate an ephemeral
│                       │      │                   key in the recipient's group. If the certificate declares a
│                       │      │                   group order of 1,
│                       │      │                   random scalar generation can only produce zero. The key
│                       │      │                   generation routine
│                       │      │                   then retries without limit while waiting for a nonzero
│                       │      │                   private scalar, so the
│                       │      │                   call never returns.
│                       │      │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │      │                   path. An application
│                       │      │                   is exposed only if it calls CMS_encrypt() or
│                       │      │                   CMS_encrypt_ex() with a recipient
│                       │      │                   certificate whose EC parameters are attacker-controlled.
│                       │      │                   Certificates with
│                       │      │                   normal EC group orders do not trigger the loop.
│                       │      │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │      │                   default builds.
│                       │      │                   These versions are affected only when configured with the
│                       │      │                   enable-ec_explicit_curves option.
│                       │      │                   The result is a hang that consumes a CPU core until the
│                       │      │                   process is
│                       │      │                   interrupted, a Denial of Service. The severity is Low
│                       │      │                   because the attacker
│                       │      │                   must supply the recipient certificate and the application
│                       │      │                   must choose to
│                       │      │                   encrypt to it; ordinary CMS encryption to trusted recipients
│                       │      │                    is unaffected.
│                       │      │                   The fix makes EC key generation fail when the group has no
│                       │      │                   valid nonzero
│                       │      │                   private scalar, instead of retrying indefinitely.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │      │                   The FIPS provider
│                       │      │                   does not support arbitrary explicit EC domain parameters, so
│                       │      │                    an order-1 group
│                       │      │                   is rejected during key import before the vulnerable key
│                       │      │                   generation path is
│                       │      │                   reached. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-835 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/36e15b618dec
│                       │      │                  │      dff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/a0051cfe699b
│                       │      │                  │      f5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a8531368ddb1
│                       │      │                  │      f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [37] ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 52d21906cb1f954c 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b4cb7ad6dcfcf564084fea8b8fd883f14e978efd7038a1590f3db
│                       │      │                   b731d988ce2 
│                       │      ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │      │                   CRYPTO frame processing 
│                       │      ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can release
│                       │      │                    packet storage
│                       │      │                   while the TLS record layer retains a direct pointer into
│                       │      │                   that storage causing
│                       │      │                   use after free.
│                       │      │                   
│                       │      │                   Impact summary: A malicious QUIC server can cause a
│                       │      │                   heap-use-after-free read
│                       │      │                   in the OpenSSL QUIC client. The server can also identify one
│                       │      │                    allocator-adjacent
│                       │      │                   byte through the client's protected Handshake response.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: During CRYPTO stream processing, a pointer into
│                       │      │                    the first frame's
│                       │      │                   memory on the stream is lent to the TLS handshake
│                       │      │                   processing. The memory
│                       │      │                   must remain stable until it is processed and released.
│                       │      │                   However the processing
│                       │      │                   of retransmitted CRYPTO frames could release the memory if
│                       │      │                   the retransmitted
│                       │      │                   frame fully overlapped the existing frame. This then causes
│                       │      │                   use-after-free read
│                       │      │                   when the TLS handshake processing continues.
│                       │      │                   The use-after-free read can lead to a Denial-of-Service of
│                       │      │                   the client
│                       │      │                   application or a minor leak of information about the heap
│                       │      │                   memory contents
│                       │      │                   that might be overwritten with other data, subsequently
│                       │      │                   allocated by
│                       │      │                   the application, to the peer.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside of
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/dd90ceb99a3c
│                       │      │                  │      2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ec9d4de9d039
│                       │      │                  │      89b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f6244675833e
│                       │      │                  │      097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [38] ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 52d21906cb1f954c 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:076dda46b48db10624e4ff1f7dfbc2914c1bd04bcdfc8ed0cdc7b
│                       │      │                   2f8d6e3c081 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │      │                   in AES-GCM-SIV 
│                       │      ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │      │                   expected nonce
│                       │      │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │      │                   out-of-bounds read.
│                       │      │                   Supplying a longer IV is silently truncated instead of
│                       │      │                   rejected.
│                       │      │                   
│                       │      │                   Impact summary: An application passing a caller-supplied IV
│                       │      │                   of the wrong
│                       │      │                   length may crash or read beyond its buffer. Because trailing
│                       │      │                    IV bytes are
│                       │      │                   ignored, an attacker who knows one message and tag may forge
│                       │      │                    messages under a
│                       │      │                   different IV.
│                       │      │                   CWE: CWE-125: Out-of-bounds Read
│                       │      │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │      │                   nonce into its
│                       │      │                   internal state using a copy whose length is taken from the
│                       │      │                   expected nonce size
│                       │      │                   rather than from the length the caller actually provided.
│                       │      │                   When the caller
│                       │      │                   passes a shorter IV, the copy reads past the end of the
│                       │      │                   caller's buffer;
│                       │      │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │      │                   through
│                       │      │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │      │                   caller passes a
│                       │      │                   longer IV, the implementation silently discards the trailing
│                       │      │                    bytes instead of
│                       │      │                   rejecting the length.
│                       │      │                   The truncation breaks the binding between the IV and the
│                       │      │                   computed
│                       │      │                   authentication tag. An attacker who has observed a message
│                       │      │                   and its tag under
│                       │      │                   one IV can produce a message and tag that verify under a
│                       │      │                   different IV whose
│                       │      │                   first bytes match, since the surplus bytes never influence
│                       │      │                   the computation.
│                       │      │                   The message itself is unchanged, so this is a failure of IV
│                       │      │                   commitment rather
│                       │      │                   than a classic existential forgery.
│                       │      │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │      │                   equivalent provider
│                       │      │                   cipher initialization) with an IV length other than the
│                       │      │                   standard 12 bytes for
│                       │      │                   AES-GCM-SIV are affected. The severity is limited because
│                       │      │                   the out-of-bounds
│                       │      │                   read is small and attacker-controlled only in length, and
│                       │      │                   the forgery requires
│                       │      │                   an unusual IV length choice by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected by this issue, as
│                       │      │                   AES-GCM-SIV is not an
│                       │      │                   approved algorithm. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/257a3427aa0e
│                       │      │                  │      f8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/510872388f5d
│                       │      │                  │      145cf870868b3d288a23822cb776 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/70a47ac78b6f
│                       │      │                  │      3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [39] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 52d21906cb1f954c 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a4925b4a4cbb317fa30701d9e8eae791e8201aac829ee1d1de928
│                       │      │                   c72f39742f2 
│                       │      ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │      │                   memory in QUIC peer detection 
│                       │      ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │      │                   detection, may allow
│                       │      │                   uninitialized stack data to leak into the received address
│                       │      │                   which is then used
│                       │      │                   as the destination for outgoing packets.
│                       │      │                   
│                       │      │                   Impact summary: Applications using QUIC's automated peer
│                       │      │                   detection mechanism
│                       │      │                   may receive an invalid address, leading to connection loss
│                       │      │                   and disclosure of
│                       │      │                   uninitialized stack data to an attacker observing the
│                       │      │                   outgoing network traffic.
│                       │      │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │      │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │      │                   which, when using an
│                       │      │                   already connected socket, it will auto-detect the peer
│                       │      │                   address during the SSL
│                       │      │                   handshake.  This feature uses the getpeername() function,
│                       │      │                   passing a buffer of
│                       │      │                   sufficient length to hold any supported address family, but
│                       │      │                   passes a buffer
│                       │      │                   length that is only sized such that larger addresses, such
│                       │      │                   as IPv6, cannot be
│                       │      │                   retrieved. The getpeername() function however, still returns
│                       │      │                    the full address
│                       │      │                   length, which is accepted as the valid input buffer length,
│                       │      │                   leading to the
│                       │      │                   address buffer containing uninitialized stack data instead
│                       │      │                   of the actual peer
│                       │      │                   address. The invalid peer address is then used as
│                       │      │                   destination for the outgoing
│                       │      │                   packets which leads to a connectivity breakage and a leakage
│                       │      │                    of the
│                       │      │                   uninitialized stack data to passive network observers.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │      │                   affected by this CVE as
│                       │      │                   the affected protocol is not implemented in the FIPS
│                       │      │                   module. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-457 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/1a73dc590cba
│                       │      │                  │      d62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/7b4f5344aa04
│                       │      │                  │      01e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/911eee8eb755
│                       │      │                  │      0b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [40] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 52d21906cb1f954c 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2cf81d3daf6a41e9f4408499a8d3e363b5987c48cf31b16debaed
│                       │      │                   a0dffd2e1ba 
│                       │      ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │      │                   zero-length AAD update 
│                       │      ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │      │                   zero-length Additional
│                       │      │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │      │                   supplied so far,
│                       │      │                   instead of leaving the AAD unchanged. An application that
│                       │      │                   supplies its AAD in
│                       │      │                   several fragments, one of which is empty, therefore produces
│                       │      │                    or verifies
│                       │      │                   messages whose authentication tag does not cover the AAD
│                       │      │                   supplied before
│                       │      │                   the empty fragment.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    alongside a
│                       │      │                   message is silently left unauthenticated. An attacker can
│                       │      │                   forge the AAD of such
│                       │      │                   a message.
│                       │      │                   CWE: CWE-325: Missing Cryptographic Step
│                       │      │                   Description: An application passing AAD in multiple chunks
│                       │      │                   of which some have
│                       │      │                   zero length will have the previous AAD chunks effectively
│                       │      │                   unauthenticated. Also,
│                       │      │                   on context re-initialisation, the AAD was not reset, which
│                       │      │                   meant that any AAD
│                       │      │                   accumulated from the previous context usage were also
│                       │      │                   included in the AAD of the
│                       │      │                   new message.
│                       │      │                   The fix makes a zero-length AAD update a no-op and clears
│                       │      │                   any accumulated AAD
│                       │      │                   whenever the context is re-initialised with a key or a
│                       │      │                   nonce.
│                       │      │                   A re-initialisation that only changes parameters keeps the
│                       │      │                   AAD.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │      │                   FIPS approved
│                       │      │                   algorithm and is implemented only in the default provider,
│                       │      │                   outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-325 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/159e1de0c448
│                       │      │                  │      d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/2f5fc833ff9b
│                       │      │                  │      5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/6747b1a27881
│                       │      │                  │      6dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [41] ╭ VulnerabilityID : CVE-2026-11979 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r5 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-11979 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b184740260d9de63c6893aee65bc21ed08b828f5134ec61ed11a7
│                       │      │                   5c4d7b6ce0e 
│                       │      ├ Title           : libxml2: libxml2: Arbitrary code execution in xmlcatalog
│                       │      │                   utility via buffer overflow 
│                       │      ├ Description     : libxml2 is vulnerable to multiple stack-based buffer
│                       │      │                   overflows in the xmlcatalog utility when running in --shell
│                       │      │                   mode. The usershell() function processes user input using
│                       │      │                   fixed-size stack buffers without proper bounds checking.
│                       │      │                   By supplying an overly long input line, an attacker can
│                       │      │                   overflow internal buffers (command, arg, and argv) during
│                       │      │                   input parsing. This results in memory corruption within the
│                       │      │                   stack frame.
│                       │      │                   Successful exploitation may cause a crash or potentially
│                       │      │                   allow arbitrary code execution in the context of the
│                       │      │                   xmlcatalog process.
│                       │      │                   
│                       │      │                   This issue has been fixed in the commit c2e233fc.
│                       │      │                   NOTE:
│                       │      │                   The maintainers of this project did not agree that this
│                       │      │                   issue is a vulnerability and considered it a bug. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-121 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 3 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-11979 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2491354 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2494191 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2528986 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2528987 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2528989 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2528990 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2528992 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2529697 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2491354 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528986 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │      │                  ├ [18]: https://cert.pl/en/posts/2026/06/CVE-2026-11979 
│                       │      │                  ├ [19]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-11979 
│                       │      │                  ├ [21]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-6653 
│                       │      │                  ├ [22]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-74860 
│                       │      │                  ├ [23]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86138 
│                       │      │                  ├ [24]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86140 
│                       │      │                  ├ [25]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86142 
│                       │      │                  ├ [26]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86143 
│                       │      │                  ├ [27]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86144 
│                       │      │                  ├ [28]: https://errata.almalinux.org/9/ALSA-2026-98468.html 
│                       │      │                  ├ [29]: https://errata.rockylinux.org/RLSA-2026:98468 
│                       │      │                  ├ [30]: https://gitlab.gnome.org/GNOME/libxml2/-/commit/c2e23
│                       │      │                  │       3fc1b341685fc99621b2768b503f777a72e 
│                       │      │                  ├ [31]: https://linux.oracle.com/cve/CVE-2026-11979.html 
│                       │      │                  ├ [32]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │      │                  ├ [33]: https://nvd.nist.gov/vuln/detail/CVE-2026-11979 
│                       │      │                  ╰ [34]: https://www.cve.org/CVERecord?id=CVE-2026-11979 
│                       │      ├ PublishedDate   : 2026-06-29T14:16:40.593Z 
│                       │      ╰ LastModifiedDate: 2026-10-25T21:10:00.77Z 
│                       ├ [42] ╭ VulnerabilityID : CVE-2026-86138 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86138 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:aa35fa23a95da92f359e274e12523bbe612fda70051e299179452
│                       │      │                   eb6ad0744be 
│                       │      ├ Title           : libxml2: libxml2: Arbitrary code execution via heap-based
│                       │      │                   buffer overflow 
│                       │      ├ Description     : In libxml2 before 2.15.4, xmlDictAddQString in dict.c has an
│                       │      │                    integer overflow and resultant heap-based buffer
│                       │      │                   overflow. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-190 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 6.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86138 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2491354 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2494191 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2528986 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2528987 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2528989 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2528990 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2528992 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2529697 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2491354 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528986 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │      │                  ├ [18]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-11979 
│                       │      │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-6653 
│                       │      │                  ├ [21]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-74860 
│                       │      │                  ├ [22]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86138 
│                       │      │                  ├ [23]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86140 
│                       │      │                  ├ [24]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86142 
│                       │      │                  ├ [25]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86143 
│                       │      │                  ├ [26]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86144 
│                       │      │                  ├ [27]: https://errata.almalinux.org/9/ALSA-2026-98468.html 
│                       │      │                  ├ [28]: https://errata.rockylinux.org/RLSA-2026:98468 
│                       │      │                  ├ [29]: https://github.com/GNOME/libxml2/commit/a4cba4b5b5a8c
│                       │      │                  │       42e155ed42d2d2a44955465a2e4 
│                       │      │                  ├ [30]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2
│                       │      │                  │       .15.4 
│                       │      │                  ├ [31]: https://github.com/advisories/GHSA-v4gg-2cxp-fc23 
│                       │      │                  ├ [32]: https://linux.oracle.com/cve/CVE-2026-86138.html 
│                       │      │                  ├ [33]: https://linux.oracle.com/errata/ELSA-2026-98468.html 
│                       │      │                  ├ [34]: https://nvd.nist.gov/vuln/detail/CVE-2026-86138 
│                       │      │                  ├ [35]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │      │                  ╰ [36]: https://www.cve.org/CVERecord?id=CVE-2026-86138 
│                       │      ├ PublishedDate   : 2026-09-05T05:17:12.6Z 
│                       │      ╰ LastModifiedDate: 2026-09-15T19:40:47.56Z 
│                       ├ [43] ╭ VulnerabilityID : CVE-2026-86139 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86139 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e02caae72adf73c66c858531c0f9cc399c40506cef7bb0922d7cb
│                       │      │                   ad2e7f8bcf3 
│                       │      ├ Title           : libxml2: libxml2: Integer overflow in xmlURIEscapeStr may
│                       │      │                   lead to arbitrary code execution 
│                       │      ├ Description     : In libxml2 before 2.15.4, xmlURIEscapeStr in uri.c has an
│                       │      │                   integer overflow. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-190 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ nvd   : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 6.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86139 
│                       │      │                  ├ [1]: https://github.com/GNOME/libxml2/commit/8edbbdb09f24d2
│                       │      │                  │      6a2f900141fddc2b9d014f53b0 
│                       │      │                  ├ [2]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2.
│                       │      │                  │      15.4 
│                       │      │                  ├ [3]: https://github.com/advisories/GHSA-xvw4-gjw8-rw38 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-86139 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-86139 
│                       │      ├ PublishedDate   : 2026-09-05T05:17:12.73Z 
│                       │      ╰ LastModifiedDate: 2026-09-15T19:39:45.267Z 
│                       ├ [44] ╭ VulnerabilityID : CVE-2026-86140 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86140 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b0f129ba22f909e74dd87feebf3c8234744ab4cc8658f6df11797
│                       │      │                   ba2c3c9242b 
│                       │      ├ Title           : libxml2: libxml2: Arbitrary code execution via stack-based
│                       │      │                   buffer overflow in xmlSnprintfElements 
│                       │      ├ Description     : In libxml2 before 2.15.4, xmlSnprintfElements in valid.c has
│                       │      │                    a strcat stack-based buffer overflow. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-121 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86140 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2491354 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2494191 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2528986 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2528987 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2528989 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2528990 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2528992 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2529697 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2491354 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528986 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │      │                  ├ [18]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-11979 
│                       │      │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-6653 
│                       │      │                  ├ [21]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-74860 
│                       │      │                  ├ [22]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86138 
│                       │      │                  ├ [23]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86140 
│                       │      │                  ├ [24]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86142 
│                       │      │                  ├ [25]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86143 
│                       │      │                  ├ [26]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86144 
│                       │      │                  ├ [27]: https://errata.almalinux.org/9/ALSA-2026-98468.html 
│                       │      │                  ├ [28]: https://errata.rockylinux.org/RLSA-2026:98468 
│                       │      │                  ├ [29]: https://github.com/GNOME/libxml2/commit/d1686f91dbda1
│                       │      │                  │       41a752200419d35639fd6b38340 
│                       │      │                  ├ [30]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2
│                       │      │                  │       .15.4 
│                       │      │                  ├ [31]: https://github.com/advisories/GHSA-6wmc-mmch-49h7 
│                       │      │                  ├ [32]: https://linux.oracle.com/cve/CVE-2026-86140.html 
│                       │      │                  ├ [33]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │      │                  ├ [34]: https://nvd.nist.gov/vuln/detail/CVE-2026-86140 
│                       │      │                  ├ [35]: https://ubuntu.com/security/notices/USN-8787-1 
│                       │      │                  ╰ [36]: https://www.cve.org/CVERecord?id=CVE-2026-86140 
│                       │      ├ PublishedDate   : 2026-09-05T05:17:12.877Z 
│                       │      ╰ LastModifiedDate: 2026-09-15T19:39:17.01Z 
│                       ├ [45] ╭ VulnerabilityID : CVE-2026-86142 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86142 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:709716af0535e9520f054508f243a88f21505399f81b53f1c9947
│                       │      │                   804b6e9ab8d 
│                       │      ├ Title           : libxml2: libxml2: Heap-based buffer overflow in xmlXPtrEval
│                       │      │                   due to xpointer length saturation 
│                       │      ├ Description     : In libxml2 before 2.15.4, there is a heap-based buffer
│                       │      │                   overflow in xmlXPtrEvalXPtrPart because of xmlXPtrEval
│                       │      │                   xpointer length saturation. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-122 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 6.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86142 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2491354 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2494191 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2528986 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2528987 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2528989 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2528990 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2528992 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2529697 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2491354 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528986 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │      │                  ├ [18]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-11979 
│                       │      │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-6653 
│                       │      │                  ├ [21]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-74860 
│                       │      │                  ├ [22]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86138 
│                       │      │                  ├ [23]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86140 
│                       │      │                  ├ [24]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86142 
│                       │      │                  ├ [25]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86143 
│                       │      │                  ├ [26]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86144 
│                       │      │                  ├ [27]: https://errata.almalinux.org/9/ALSA-2026-98468.html 
│                       │      │                  ├ [28]: https://errata.rockylinux.org/RLSA-2026:98468 
│                       │      │                  ├ [29]: https://github.com/GNOME/libxml2/commit/6b3a736c0edc7
│                       │      │                  │       4ceec3d82f5252499d7911b3a58 
│                       │      │                  ├ [30]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2
│                       │      │                  │       .15.4 
│                       │      │                  ├ [31]: https://github.com/advisories/GHSA-499q-6rmh-w6p7 
│                       │      │                  ├ [32]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1
│                       │      │                  │       113 
│                       │      │                  ├ [33]: https://linux.oracle.com/cve/CVE-2026-86142.html 
│                       │      │                  ├ [34]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │      │                  ├ [35]: https://nvd.nist.gov/vuln/detail/CVE-2026-86142 
│                       │      │                  ├ [36]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │      │                  ╰ [37]: https://www.cve.org/CVERecord?id=CVE-2026-86142 
│                       │      ├ PublishedDate   : 2026-09-05T05:17:13.133Z 
│                       │      ╰ LastModifiedDate: 2026-09-15T19:35:48.663Z 
│                       ├ [46] ╭ VulnerabilityID : CVE-2026-86143 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86143 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f3d7b4bf1f0f3cbb7bb7c97340074ddb356d600735d2162580431
│                       │      │                   154c93cdfe0 
│                       │      ├ Title           : libxml2: libxml2: Data integrity issues due to integer
│                       │      │                   overflow in write callbacks 
│                       │      ├ Description     : In xmlIO in libxml2 before 2.15.4, an inconsistency in
│                       │      │                   xmlOutputWriteCallback and xmlBufUse causes negative lengths
│                       │      │                    to reach write callbacks, aka a lack of a check for integer
│                       │      │                    overflow before calling writecallback. This has security
│                       │      │                   relevance for many types of uses of that length value within
│                       │      │                    a callback. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-192 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 7.3 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 7.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 6.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86143 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2491354 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2494191 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2528986 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2528987 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2528989 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2528990 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2528992 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2529697 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2491354 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528986 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │      │                  ├ [18]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-11979 
│                       │      │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-6653 
│                       │      │                  ├ [21]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-74860 
│                       │      │                  ├ [22]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86138 
│                       │      │                  ├ [23]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86140 
│                       │      │                  ├ [24]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86142 
│                       │      │                  ├ [25]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86143 
│                       │      │                  ├ [26]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86144 
│                       │      │                  ├ [27]: https://errata.almalinux.org/9/ALSA-2026-98468.html 
│                       │      │                  ├ [28]: https://errata.rockylinux.org/RLSA-2026:98468 
│                       │      │                  ├ [29]: https://github.com/GNOME/libxml2/commit/90f293ba74d28
│                       │      │                  │       b1d570920382e707586f68ebf35 
│                       │      │                  ├ [30]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2
│                       │      │                  │       .15.4 
│                       │      │                  ├ [31]: https://github.com/advisories/GHSA-r2q6-6v35-773j 
│                       │      │                  ├ [32]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1
│                       │      │                  │       111 
│                       │      │                  ├ [33]: https://linux.oracle.com/cve/CVE-2026-86143.html 
│                       │      │                  ├ [34]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │      │                  ├ [35]: https://nvd.nist.gov/vuln/detail/CVE-2026-86143 
│                       │      │                  ├ [36]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │      │                  ╰ [37]: https://www.cve.org/CVERecord?id=CVE-2026-86143 
│                       │      ├ PublishedDate   : 2026-09-05T05:17:13.27Z 
│                       │      ╰ LastModifiedDate: 2026-09-15T19:31:15.857Z 
│                       ├ [47] ╭ VulnerabilityID : CVE-2026-86144 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r3 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86144 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c75850bb9b7e3daa2065c66d4edfdd5f02893ef8e580cf6cbbe22
│                       │      │                   7b5bcfc14e2 
│                       │      ├ Title           : libxml2: libxml2: Information disclosure, SSRF, or denial of
│                       │      │                    service due to improper parseFlags propagation. 
│                       │      ├ Description     : In xinclude in libxml2 before 2.15.4, xmlXIncludeProcess and
│                       │      │                    xmlXIncludeProcessTree do not propagate parseFlags. This
│                       │      │                   has security relevance for, for example, the XML_PARSE_NONET
│                       │      │                    flag, if (without it) a custom resource loader accesses the
│                       │      │                    internet and triggers XML external entity injection, SSRF,
│                       │      │                   or a denial of service (e.g., for an attacker-controlled
│                       │      │                   internet resource that is intentionally slow). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.8 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:C/C:L/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.6 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86144 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2491354 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2494191 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2528986 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2528987 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2528989 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2528990 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2528992 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2529697 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2491354 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528986 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │      │                  ├ [18]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-11979 
│                       │      │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-6653 
│                       │      │                  ├ [21]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-74860 
│                       │      │                  ├ [22]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86138 
│                       │      │                  ├ [23]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86140 
│                       │      │                  ├ [24]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86142 
│                       │      │                  ├ [25]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86143 
│                       │      │                  ├ [26]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-86144 
│                       │      │                  ├ [27]: https://errata.almalinux.org/9/ALSA-2026-98468.html 
│                       │      │                  ├ [28]: https://errata.rockylinux.org/RLSA-2026:98468 
│                       │      │                  ├ [29]: https://github.com/GNOME/libxml2/commit/b63cd517afecb
│                       │      │                  │       76582dd9488c55e54ceaf50de61 
│                       │      │                  ├ [30]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2
│                       │      │                  │       .15.4 
│                       │      │                  ├ [31]: https://github.com/advisories/GHSA-h6w8-m27h-f268 
│                       │      │                  ├ [32]: https://linux.oracle.com/cve/CVE-2026-86144.html 
│                       │      │                  ├ [33]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │      │                  ├ [34]: https://nvd.nist.gov/vuln/detail/CVE-2026-86144 
│                       │      │                  ├ [35]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │      │                  ╰ [36]: https://www.cve.org/CVERecord?id=CVE-2026-86144 
│                       │      ├ PublishedDate   : 2026-09-05T05:17:13.407Z 
│                       │      ╰ LastModifiedDate: 2026-09-15T19:20:15.06Z 
│                       ├ [48] ╭ VulnerabilityID : CVE-2026-0990 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-0990 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fb8972fa6ae46330b4c46282b23465e8de7859d3cb472d1d5bdbe
│                       │      │                   843b3be3760 
│                       │      ├ Title           : libxml2: libxml2: Denial of Service via uncontrolled
│                       │      │                   recursion in XML catalog processing 
│                       │      ├ Description     : A flaw was found in libxml2, an XML parsing library. This
│                       │      │                   uncontrolled recursion vulnerability occurs in the
│                       │      │                   xmlCatalogXMLResolveURI function when an XML catalog
│                       │      │                   contains a delegate URI entry that references itself. A
│                       │      │                   remote attacker could exploit this configuration-dependent
│                       │      │                   issue by providing a specially crafted XML catalog, leading
│                       │      │                   to infinite recursion and call stack exhaustion. This
│                       │      │                   ultimately results in a segmentation fault, causing a Denial
│                       │      │                    of Service (DoS) by crashing affected applications. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-674 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ cbl-mariner: 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.9 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:7519 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-0990 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2429959 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1018 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-0990 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-7974-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-0990 
│                       │      ├ PublishedDate   : 2026-01-15T15:15:52.503Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T10:17:36.157Z 
│                       ├ [49] ╭ VulnerabilityID : CVE-2026-1757 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r5 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-1757 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b84d8b9b92570e0a417934b24bdebb505519d09b19038db1639db
│                       │      │                   5dea0ba4e17 
│                       │      ├ Title           : libxml2: Memory Leak Leading to Local Denial of Service in
│                       │      │                   xmllint Interactive Shell 
│                       │      ├ Description     : A flaw was identified in the interactive shell of the
│                       │      │                   xmllint utility, part of the libxml2 project, where memory
│                       │      │                   allocated for user input is not properly released under
│                       │      │                   certain conditions. When a user submits input consisting
│                       │      │                   only of whitespace, the program skips command execution but
│                       │      │                   fails to free the allocated buffer. Repeating this action
│                       │      │                   causes memory to continuously accumulate. Over time, this
│                       │      │                   can exhaust system memory and terminate the xmllint process,
│                       │      │                    creating a denial-of-service condition on the local
│                       │      │                   system. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-401 
│                       │      ├ VendorSeverity   ╭ amazon: 1 
│                       │      │                  ├ photon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:7519 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-1757 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2435940 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1009 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-1757 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-8460-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-1757 
│                       │      ├ PublishedDate   : 2026-02-02T13:15:58.58Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T11:17:19.123Z 
│                       ├ [50] ╭ VulnerabilityID : CVE-2026-86137 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86137 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6a5143e9248af718e2e4813be162d8fe58ad9cf7632af4c9230b3
│                       │      │                   0af1e3175cd 
│                       │      ├ Title           : libxml2: libxml2: Denial of Service via out-of-bounds read
│                       │      │                   in xmlFAParsePosCharGroup 
│                       │      ├ Description     : In libxml2 before 2.15.4, xmlFAParsePosCharGroup has an
│                       │      │                   out-of-bounds read, aka an out-of-bounds read in the NXT
│                       │      │                   macro in xmlregexp. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ azure : 1 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ nvd   : 2 
│                       │      │                  ├ photon: 2 
│                       │      │                  ╰ redhat: 1 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 6.1 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 6.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86137 
│                       │      │                  ├ [1]: https://github.com/GNOME/libxml2/commit/76fe08d97de88b
│                       │      │                  │      faef2f7d5cd27f11954cc5bee2 
│                       │      │                  ├ [2]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2.
│                       │      │                  │      15.4 
│                       │      │                  ├ [3]: https://github.com/advisories/GHSA-cq7w-3xjv-g47g 
│                       │      │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1099 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-86137 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-86137 
│                       │      ├ PublishedDate   : 2026-09-05T05:17:11.49Z 
│                       │      ╰ LastModifiedDate: 2026-09-15T19:46:11.827Z 
│                       ├ [51] ╭ VulnerabilityID : CVE-2026-0989 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r5 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-0989 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:dd689ebba27aa0105786bd4323778fb044eab0925e13f580c48cd
│                       │      │                   aa5ac5d1516 
│                       │      ├ Title           : libxml2: Unbounded RelaxNG Include Recursion Leading to
│                       │      │                   Stack Overflow 
│                       │      ├ Description     : A flaw was identified in the RelaxNG parser of libxml2
│                       │      │                   related to how external schema inclusions are handled. The
│                       │      │                   parser does not enforce a limit on inclusion depth when
│                       │      │                   resolving nested <include> directives. Specially crafted or
│                       │      │                   overly complex schemas can cause excessive recursion during
│                       │      │                   parsing. This may lead to stack exhaustion and application
│                       │      │                   crashes, creating a denial-of-service risk. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-674 
│                       │      ├ VendorSeverity   ╭ amazon: 1 
│                       │      │                  ├ azure : 1 
│                       │      │                  ├ julia : 1 
│                       │      │                  ├ photon: 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 3.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:7519 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-0989 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2429933 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/998 
│                       │      │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/merge_request
│                       │      │                  │      s/374 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-0989 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-7974-1 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-0989 
│                       │      ├ PublishedDate   : 2026-01-15T15:15:52.35Z 
│                       │      ╰ LastModifiedDate: 2026-11-25T16:17:32.657Z 
│                       ├ [52] ╭ VulnerabilityID : CVE-2026-0992 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-0992 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7846ae8b3ee7703f433915e6df1ecf0a7b7fe25d6db38e1221f15
│                       │      │                   171c5b21e56 
│                       │      ├ Title           : libxml2: libxml2: Denial of Service via crafted XML catalogs 
│                       │      ├ Description     : A flaw was found in the libxml2 library. This uncontrolled
│                       │      │                   resource consumption vulnerability occurs when processing
│                       │      │                   XML catalogs that contain repeated <nextCatalog> elements
│                       │      │                   pointing to the same downstream catalog. A remote attacker
│                       │      │                   can exploit this by supplying crafted catalogs, causing the
│                       │      │                   parser to redundantly traverse catalog chains. This leads to
│                       │      │                    excessive CPU consumption and degrades application
│                       │      │                   availability, resulting in a denial-of-service condition. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-400 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ cbl-mariner: 1 
│                       │      │                  ├ julia      : 1 
│                       │      │                  ├ photon     : 1 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 2.9 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:7519 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-0992 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2429975 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1019 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-0992 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-7974-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-0992 
│                       │      ├ PublishedDate   : 2026-01-15T15:15:52.657Z 
│                       │      ╰ LastModifiedDate: 2026-11-25T16:17:32.9Z 
│                       ├ [53] ╭ VulnerabilityID : CVE-2026-86141 
│                       │      ├ PkgID           : libxml2@2.13.9-r2 
│                       │      ├ PkgName         : libxml2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 9f178a80be2c8448 
│                       │      ├ InstalledVersion: 2.13.9-r2 
│                       │      ├ FixedVersion    : 2.13.9-r4 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ SeveritySource  : nvd 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86141 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c83cf28ea4f20246b07ba88b28fd6eba14602ad31da3dd14e9ae4
│                       │      │                   7f9e0ad1738 
│                       │      ├ Title           : libxml2: libxml2: Denial of Service due to NULL pointer
│                       │      │                   dereference in xmlRegNewParserCtxt 
│                       │      ├ Description     : xmlregexp in libxml2 before 2.15.4 has a NULL pointer
│                       │      │                   dereference in xmlRegNewParserCtxt after a strdup failure,
│                       │      │                   i.e., it does not calculate a string length after NULL
│                       │      │                   checking. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-252 
│                       │      ├ VendorSeverity   ╭ julia : 1 
│                       │      │                  ├ nvd   : 1 
│                       │      │                  ├ photon: 1 
│                       │      │                  ╰ redhat: 1 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86141 
│                       │      │                  ├ [1]: https://github.com/GNOME/libxml2/commit/e89a8aae4c9b40
│                       │      │                  │      cdafcf66b3f9e57c62db37bb55 
│                       │      │                  ├ [2]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2.
│                       │      │                  │      15.4 
│                       │      │                  ├ [3]: https://github.com/advisories/GHSA-7g6w-jj32-qj92 
│                       │      │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1107 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-86141 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-86141 
│                       │      ├ PublishedDate   : 2026-09-05T05:17:13.007Z 
│                       │      ╰ LastModifiedDate: 2026-09-15T19:37:41.44Z 
│                       ├ [54] ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : bcd4238492a782c8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9c18cd13d503954195611362604183ca7183fe79b690b8a272049
│                       │      │                   e725a1fa16c 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │      │                   certificate in CMS encryption 
│                       │      ├ Description     : Issue summary: Encrypting a CMS message to an EC certificate
│                       │      │                    whose group order
│                       │      │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │      │                   indefinitely.
│                       │      │                   
│                       │      │                   Impact summary: An attacker able to supply the recipient
│                       │      │                   certificate to an
│                       │      │                   application performing CMS encryption can cause that
│                       │      │                   application to loop
│                       │      │                   indefinitely, consuming CPU and resulting in Denial of
│                       │      │                   Service.
│                       │      │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │      │                   ('Infinite Loop')
│                       │      │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │      │                   message to one or
│                       │      │                   more recipient certificates and, for an EC recipient,
│                       │      │                   generate an ephemeral
│                       │      │                   key in the recipient's group. If the certificate declares a
│                       │      │                   group order of 1,
│                       │      │                   random scalar generation can only produce zero. The key
│                       │      │                   generation routine
│                       │      │                   then retries without limit while waiting for a nonzero
│                       │      │                   private scalar, so the
│                       │      │                   call never returns.
│                       │      │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │      │                   path. An application
│                       │      │                   is exposed only if it calls CMS_encrypt() or
│                       │      │                   CMS_encrypt_ex() with a recipient
│                       │      │                   certificate whose EC parameters are attacker-controlled.
│                       │      │                   Certificates with
│                       │      │                   normal EC group orders do not trigger the loop.
│                       │      │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │      │                   default builds.
│                       │      │                   These versions are affected only when configured with the
│                       │      │                   enable-ec_explicit_curves option.
│                       │      │                   The result is a hang that consumes a CPU core until the
│                       │      │                   process is
│                       │      │                   interrupted, a Denial of Service. The severity is Low
│                       │      │                   because the attacker
│                       │      │                   must supply the recipient certificate and the application
│                       │      │                   must choose to
│                       │      │                   encrypt to it; ordinary CMS encryption to trusted recipients
│                       │      │                    is unaffected.
│                       │      │                   The fix makes EC key generation fail when the group has no
│                       │      │                   valid nonzero
│                       │      │                   private scalar, instead of retrying indefinitely.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │      │                   The FIPS provider
│                       │      │                   does not support arbitrary explicit EC domain parameters, so
│                       │      │                    an order-1 group
│                       │      │                   is rejected during key import before the vulnerable key
│                       │      │                   generation path is
│                       │      │                   reached. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-835 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/36e15b618dec
│                       │      │                  │      dff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/a0051cfe699b
│                       │      │                  │      f5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a8531368ddb1
│                       │      │                  │      f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [55] ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : bcd4238492a782c8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:befecc26a03802c90c7618fcc53bc85d57db79e9723834bb4feb4
│                       │      │                   67a348f2c5c 
│                       │      ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │      │                   CRYPTO frame processing 
│                       │      ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can release
│                       │      │                    packet storage
│                       │      │                   while the TLS record layer retains a direct pointer into
│                       │      │                   that storage causing
│                       │      │                   use after free.
│                       │      │                   
│                       │      │                   Impact summary: A malicious QUIC server can cause a
│                       │      │                   heap-use-after-free read
│                       │      │                   in the OpenSSL QUIC client. The server can also identify one
│                       │      │                    allocator-adjacent
│                       │      │                   byte through the client's protected Handshake response.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: During CRYPTO stream processing, a pointer into
│                       │      │                    the first frame's
│                       │      │                   memory on the stream is lent to the TLS handshake
│                       │      │                   processing. The memory
│                       │      │                   must remain stable until it is processed and released.
│                       │      │                   However the processing
│                       │      │                   of retransmitted CRYPTO frames could release the memory if
│                       │      │                   the retransmitted
│                       │      │                   frame fully overlapped the existing frame. This then causes
│                       │      │                   use-after-free read
│                       │      │                   when the TLS handshake processing continues.
│                       │      │                   The use-after-free read can lead to a Denial-of-Service of
│                       │      │                   the client
│                       │      │                   application or a minor leak of information about the heap
│                       │      │                   memory contents
│                       │      │                   that might be overwritten with other data, subsequently
│                       │      │                   allocated by
│                       │      │                   the application, to the peer.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside of
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/dd90ceb99a3c
│                       │      │                  │      2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ec9d4de9d039
│                       │      │                  │      89b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f6244675833e
│                       │      │                  │      097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [56] ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : bcd4238492a782c8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e2ade7eb5b7d77843bb0027c8a8a0a283fc1ecf8bcd3acbabe78f
│                       │      │                   99a350b8569 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │      │                   in AES-GCM-SIV 
│                       │      ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │      │                   expected nonce
│                       │      │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │      │                   out-of-bounds read.
│                       │      │                   Supplying a longer IV is silently truncated instead of
│                       │      │                   rejected.
│                       │      │                   
│                       │      │                   Impact summary: An application passing a caller-supplied IV
│                       │      │                   of the wrong
│                       │      │                   length may crash or read beyond its buffer. Because trailing
│                       │      │                    IV bytes are
│                       │      │                   ignored, an attacker who knows one message and tag may forge
│                       │      │                    messages under a
│                       │      │                   different IV.
│                       │      │                   CWE: CWE-125: Out-of-bounds Read
│                       │      │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │      │                   nonce into its
│                       │      │                   internal state using a copy whose length is taken from the
│                       │      │                   expected nonce size
│                       │      │                   rather than from the length the caller actually provided.
│                       │      │                   When the caller
│                       │      │                   passes a shorter IV, the copy reads past the end of the
│                       │      │                   caller's buffer;
│                       │      │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │      │                   through
│                       │      │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │      │                   caller passes a
│                       │      │                   longer IV, the implementation silently discards the trailing
│                       │      │                    bytes instead of
│                       │      │                   rejecting the length.
│                       │      │                   The truncation breaks the binding between the IV and the
│                       │      │                   computed
│                       │      │                   authentication tag. An attacker who has observed a message
│                       │      │                   and its tag under
│                       │      │                   one IV can produce a message and tag that verify under a
│                       │      │                   different IV whose
│                       │      │                   first bytes match, since the surplus bytes never influence
│                       │      │                   the computation.
│                       │      │                   The message itself is unchanged, so this is a failure of IV
│                       │      │                   commitment rather
│                       │      │                   than a classic existential forgery.
│                       │      │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │      │                   equivalent provider
│                       │      │                   cipher initialization) with an IV length other than the
│                       │      │                   standard 12 bytes for
│                       │      │                   AES-GCM-SIV are affected. The severity is limited because
│                       │      │                   the out-of-bounds
│                       │      │                   read is small and attacker-controlled only in length, and
│                       │      │                   the forgery requires
│                       │      │                   an unusual IV length choice by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected by this issue, as
│                       │      │                   AES-GCM-SIV is not an
│                       │      │                   approved algorithm. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/257a3427aa0e
│                       │      │                  │      f8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/510872388f5d
│                       │      │                  │      145cf870868b3d288a23822cb776 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/70a47ac78b6f
│                       │      │                  │      3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [57] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : bcd4238492a782c8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b98a1a0ca939235f3951ff83e4983fbd6d8205130b8513c3d7460
│                       │      │                   2c73c8b963d 
│                       │      ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │      │                   memory in QUIC peer detection 
│                       │      ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │      │                   detection, may allow
│                       │      │                   uninitialized stack data to leak into the received address
│                       │      │                   which is then used
│                       │      │                   as the destination for outgoing packets.
│                       │      │                   
│                       │      │                   Impact summary: Applications using QUIC's automated peer
│                       │      │                   detection mechanism
│                       │      │                   may receive an invalid address, leading to connection loss
│                       │      │                   and disclosure of
│                       │      │                   uninitialized stack data to an attacker observing the
│                       │      │                   outgoing network traffic.
│                       │      │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │      │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │      │                   which, when using an
│                       │      │                   already connected socket, it will auto-detect the peer
│                       │      │                   address during the SSL
│                       │      │                   handshake.  This feature uses the getpeername() function,
│                       │      │                   passing a buffer of
│                       │      │                   sufficient length to hold any supported address family, but
│                       │      │                   passes a buffer
│                       │      │                   length that is only sized such that larger addresses, such
│                       │      │                   as IPv6, cannot be
│                       │      │                   retrieved. The getpeername() function however, still returns
│                       │      │                    the full address
│                       │      │                   length, which is accepted as the valid input buffer length,
│                       │      │                   leading to the
│                       │      │                   address buffer containing uninitialized stack data instead
│                       │      │                   of the actual peer
│                       │      │                   address. The invalid peer address is then used as
│                       │      │                   destination for the outgoing
│                       │      │                   packets which leads to a connectivity breakage and a leakage
│                       │      │                    of the
│                       │      │                   uninitialized stack data to passive network observers.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │      │                   affected by this CVE as
│                       │      │                   the affected protocol is not implemented in the FIPS
│                       │      │                   module. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-457 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/1a73dc590cba
│                       │      │                  │      d62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/7b4f5344aa04
│                       │      │                  │      01e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/911eee8eb755
│                       │      │                  │      0b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [58] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : bcd4238492a782c8 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9f0591eeccb83b942d7cc00ec36bf719d2a53ac1e0c2347009003
│                       │      │                   a5b2e227540 
│                       │      ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │      │                   zero-length AAD update 
│                       │      ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │      │                   zero-length Additional
│                       │      │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │      │                   supplied so far,
│                       │      │                   instead of leaving the AAD unchanged. An application that
│                       │      │                   supplies its AAD in
│                       │      │                   several fragments, one of which is empty, therefore produces
│                       │      │                    or verifies
│                       │      │                   messages whose authentication tag does not cover the AAD
│                       │      │                   supplied before
│                       │      │                   the empty fragment.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    alongside a
│                       │      │                   message is silently left unauthenticated. An attacker can
│                       │      │                   forge the AAD of such
│                       │      │                   a message.
│                       │      │                   CWE: CWE-325: Missing Cryptographic Step
│                       │      │                   Description: An application passing AAD in multiple chunks
│                       │      │                   of which some have
│                       │      │                   zero length will have the previous AAD chunks effectively
│                       │      │                   unauthenticated. Also,
│                       │      │                   on context re-initialisation, the AAD was not reset, which
│                       │      │                   meant that any AAD
│                       │      │                   accumulated from the previous context usage were also
│                       │      │                   included in the AAD of the
│                       │      │                   new message.
│                       │      │                   The fix makes a zero-length AAD update a no-op and clears
│                       │      │                   any accumulated AAD
│                       │      │                   whenever the context is re-initialised with a key or a
│                       │      │                   nonce.
│                       │      │                   A re-initialisation that only changes parameters keeps the
│                       │      │                   AAD.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │      │                   FIPS approved
│                       │      │                   algorithm and is implemented only in the default provider,
│                       │      │                   outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-325 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/159e1de0c448
│                       │      │                  │      d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/2f5fc833ff9b
│                       │      │                  │      5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/6747b1a27881
│                       │      │                  │      6dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [59] ╭ VulnerabilityID : CVE-2026-114583 
│                       │      ├ PkgID           : pyc@3.14.8-r0 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25.
│                       │      │                  │       0_alpha20260805 
│                       │      │                  ╰ UID : 8165f8c9ea5cf734 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114583 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:96df405d66876065b3c5a865d80aca13aea402a9ce56a8aa7665a
│                       │      │                   4a005d7bd7a 
│                       │      ├ Title           : python: python: Arbitrary file write via tarfile extraction
│                       │      │                   filter bypass 
│                       │      ├ Description     : tarfile.tar_filter could be bypassed using crafted link
│                       │      │                   entries, including symlinks with empty or directory-like
│                       │      │                   names, to redirect later archive members outside the
│                       │      │                   intended extraction directory. This allowed a malicious tar
│                       │      │                   archive to cause tarfile.extractall() with filter="tar" to
│                       │      │                   write files outside the destination directory, subject to
│                       │      │                   the permissions of the extracting process.
│                       │      │                   
│                       │      │                   This is the tarfile.tar_filter counterpart of CVE-2026-7774,
│                       │      │                    which covered tarfile.data_filter. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-22 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.9 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 6.2 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99691 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-114583 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2559388 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2563615 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2559388 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2562522 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-103995 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-114583 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-116566 
│                       │      │                  ├ [11]: https://errata.almalinux.org/8/ALSA-2026-99691.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:99691 
│                       │      │                  ├ [13]: https://github.com/python/cpython/commit/04d8fca7da2c
│                       │      │                  │       f3ebc0881fec8a53a1330c3b665d 
│                       │      │                  ├ [14]: https://github.com/python/cpython/commit/0901ad4ffb22
│                       │      │                  │       605f12b705d1c1197f0a01f0ba0b 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/bc93f8ad4c4a
│                       │      │                  │       0f92d184ec8fccc8ff8a651dcec2 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/c6ada4017743
│                       │      │                  │       6e4e2533a7b252082b5f0c043477 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/e7e0b3523ad6
│                       │      │                  │       ba8472873dda594cf4021a16f8b5 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/f4401da82e2b
│                       │      │                  │       aec5dab06cf070fbca77d53220f0 
│                       │      │                  ├ [19]: https://github.com/python/cpython/issues/160097 
│                       │      │                  ├ [20]: https://github.com/python/cpython/pull/160098 
│                       │      │                  ├ [21]: https://linux.oracle.com/cve/CVE-2026-114583.html 
│                       │      │                  ├ [22]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │      │                  ├ [23]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/43JOWPRAV5DI3VZ4FUEUAZOHCATXXOCK
│                       │      │                  │       / 
│                       │      │                  ├ [24]: https://nvd.nist.gov/vuln/detail/CVE-2026-114583 
│                       │      │                  ╰ [25]: https://www.cve.org/CVERecord?id=CVE-2026-114583 
│                       │      ├ PublishedDate   : 2026-10-22T21:17:16.543Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T13:17:35.597Z 
│                       ├ [60] ╭ VulnerabilityID : CVE-2026-115557 
│                       │      ├ PkgID           : pyc@3.14.8-r0 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25.
│                       │      │                  │       0_alpha20260805 
│                       │      │                  ╰ UID : 8165f8c9ea5cf734 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115557 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c39a9610f6711443f5861b59644b175bd2b184436d1f5a9db5667
│                       │      │                   70c757e7bcd 
│                       │      ├ Title           : python: Distrust compromised eMudhra intermediate
│                       │      │                   certificates in Python ssl module 
│                       │      ├ Description     : Python has added a denylist for known compromised
│                       │      │                   certificates to the "ssl" module to ensure user safety even
│                       │      │                   without certificate revocation configured. Known compromised
│                       │      │                    certificates will automatically be rejected regardless of
│                       │      │                   the SSLContext policy configuration. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-299 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 4 
│                       │      │                  ├ bitnami    : 4 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                       │      │                  │         │            /VI:H/VA:H/SC:H/SI:H/SA:H 
│                       │      │                  │         ╰ V40Score : 9.4 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 6.8 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/20
│                       │      │                  │       /29 
│                       │      │                  ├ [1] : http://www.openwall.com/lists/oss-security/2026/10/24/5 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:98533 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-115557 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2560301 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2560301 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2562522 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-103995 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-115557 
│                       │      │                  ├ [10]: https://emudhra.we-have-a-problem.com/ 
│                       │      │                  ├ [11]: https://errata.almalinux.org/9/ALSA-2026-98533.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:98533 
│                       │      │                  ├ [13]: https://github.com/python/cpython/commit/21a50891ab4b
│                       │      │                  │       e2e9955239e625ae2b40c6b1854d 
│                       │      │                  ├ [14]: https://github.com/python/cpython/commit/36cd295f32fc
│                       │      │                  │       9ba19399e01abee91231440a41dd 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/48d9b2712cd5
│                       │      │                  │       2206c7a5882d0fdca4863ed65e93 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/7dd8b4736a14
│                       │      │                  │       19750b94a388e6d158be15836fe6 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/98f0e4ed349f
│                       │      │                  │       370dc8a00366da1a9797e11c9ed5 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/a17d9ef54900
│                       │      │                  │       8133eadf20689b1f4787902efe5b 
│                       │      │                  ├ [19]: https://github.com/python/cpython/commit/af52b41afa43
│                       │      │                  │       30fb38583db553631baa2f122f90 
│                       │      │                  ├ [20]: https://github.com/python/cpython/commit/c7fd7edf7e0d
│                       │      │                  │       122a3973cf676fae21b6aaa650a8 
│                       │      │                  ├ [21]: https://github.com/python/cpython/commit/e2a9dd97ef95
│                       │      │                  │       71c710ac0afaa834c8879aebce78 
│                       │      │                  ├ [22]: https://github.com/python/cpython/commit/e4500d8a437e
│                       │      │                  │       e5b988a5410cb9b59d177aa01370 
│                       │      │                  ├ [23]: https://github.com/python/cpython/commit/e4f63e65a93c
│                       │      │                  │       f44c14274aa987e644b8c003625e 
│                       │      │                  ├ [24]: https://github.com/python/cpython/commit/e9bf2cf84eeb
│                       │      │                  │       f838a1edaa1c648c2b36345b99d3 
│                       │      │                  ├ [25]: https://github.com/python/cpython/issues/160040 
│                       │      │                  ├ [26]: https://github.com/python/cpython/pull/160042 
│                       │      │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-115557.html 
│                       │      │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98533.html 
│                       │      │                  ├ [29]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/FNAJMZV6XQYLVPABNINDMF3VF66AYLW4
│                       │      │                  │       / 
│                       │      │                  ├ [30]: https://nvd.nist.gov/vuln/detail/CVE-2026-115557 
│                       │      │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-115557 
│                       │      ├ PublishedDate   : 2026-10-24T15:17:33.6Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T15:17:15Z 
│                       ├ [61] ╭ VulnerabilityID : CVE-2026-12345 
│                       │      ├ PkgID           : pyc@3.14.8-r0 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25.
│                       │      │                  │       0_alpha20260805 
│                       │      │                  ╰ UID : 8165f8c9ea5cf734 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-12345 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e95ab9d0a0457c3fbc8cb1b0b85bb50ce71b1227dba23304c35b8
│                       │      │                   0941471e657 
│                       │      ├ Title           : python: python: Arbitrary file deletion via race condition
│                       │      │                   during temporary directory cleanup 
│                       │      ├ Description     : The cleanup of tempfile.TemporaryDirectory is vulnerable to
│                       │      │                   a race condition. An attacker who can modify the tree during
│                       │      │                    cleanup can replace a directory with a symbolic link,
│                       │      │                   causing files outside of the temporary directory to be
│                       │      │                   deleted or have their permissions and file flags reset, with
│                       │      │                    the privileges of the process performing the cleanup. Note
│                       │      │                   that platforms where shutil.rmtree.avoids_symlink_attacks is
│                       │      │                    false, remain affected, and file flags may still be reset
│                       │      │                   outside of the tree on all platforms. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 5.9 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:H 
│                       │      │                            ╰ V3Score : 6.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/09/29
│                       │      │                  │       /40 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:89742 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-12345 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2544127 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2544138 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2544127 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2544138 
│                       │      │                  ├ [9] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-12345 
│                       │      │                  ├ [11]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-19445 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-19553 
│                       │      │                  ├ [13]: https://errata.almalinux.org/9/ALSA-2026-89742.html 
│                       │      │                  ├ [14]: https://errata.rockylinux.org/RLSA-2026:89742 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/0478b5278811
│                       │      │                  │       7db4b831b3efd648f56b777628aa 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/06ef3d43fdaf
│                       │      │                  │       4da97af12fa694b4886092c4b970 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/458e7134a5af
│                       │      │                  │       7f86aee9d21b51cf499b41aa4420 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/58ed0259cae5
│                       │      │                  │       09a19138795df302fe60b544dc74 
│                       │      │                  ├ [19]: https://github.com/python/cpython/commit/5c20517a4fc5
│                       │      │                  │       6683efe63a7751020db9573f538d 
│                       │      │                  ├ [20]: https://github.com/python/cpython/commit/aa17c688d2c1
│                       │      │                  │       60969f2c8963f4454cdd139808e7 
│                       │      │                  ├ [21]: https://github.com/python/cpython/commit/c39b52d00b42
│                       │      │                  │       200aaadff679e2fe3f1006d57c58 
│                       │      │                  ├ [22]: https://github.com/python/cpython/commit/e1f3590f155c
│                       │      │                  │       6d66007e958c98c9d69316551993 
│                       │      │                  ├ [23]: https://github.com/python/cpython/issues/157579 
│                       │      │                  ├ [24]: https://github.com/python/cpython/pull/157580 
│                       │      │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-12345.html 
│                       │      │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98615.html 
│                       │      │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-12345 
│                       │      │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-12345 
│                       │      ├ PublishedDate   : 2026-09-29T18:17:14.707Z 
│                       │      ╰ LastModifiedDate: 2026-11-19T01:16:48.603Z 
│                       ├ [62] ╭ VulnerabilityID : CVE-2026-114583 
│                       │      ├ PkgID           : python3@3.14.8-r0 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : aedecb761ac500db 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114583 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e582948bef7c8833ac2fcf41b58f03596006201ce516f364f6655
│                       │      │                   e864f140840 
│                       │      ├ Title           : python: python: Arbitrary file write via tarfile extraction
│                       │      │                   filter bypass 
│                       │      ├ Description     : tarfile.tar_filter could be bypassed using crafted link
│                       │      │                   entries, including symlinks with empty or directory-like
│                       │      │                   names, to redirect later archive members outside the
│                       │      │                   intended extraction directory. This allowed a malicious tar
│                       │      │                   archive to cause tarfile.extractall() with filter="tar" to
│                       │      │                   write files outside the destination directory, subject to
│                       │      │                   the permissions of the extracting process.
│                       │      │                   
│                       │      │                   This is the tarfile.tar_filter counterpart of CVE-2026-7774,
│                       │      │                    which covered tarfile.data_filter. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-22 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.9 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 6.2 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99691 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-114583 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2559388 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2563615 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2559388 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2562522 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-103995 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-114583 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-116566 
│                       │      │                  ├ [11]: https://errata.almalinux.org/8/ALSA-2026-99691.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:99691 
│                       │      │                  ├ [13]: https://github.com/python/cpython/commit/04d8fca7da2c
│                       │      │                  │       f3ebc0881fec8a53a1330c3b665d 
│                       │      │                  ├ [14]: https://github.com/python/cpython/commit/0901ad4ffb22
│                       │      │                  │       605f12b705d1c1197f0a01f0ba0b 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/bc93f8ad4c4a
│                       │      │                  │       0f92d184ec8fccc8ff8a651dcec2 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/c6ada4017743
│                       │      │                  │       6e4e2533a7b252082b5f0c043477 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/e7e0b3523ad6
│                       │      │                  │       ba8472873dda594cf4021a16f8b5 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/f4401da82e2b
│                       │      │                  │       aec5dab06cf070fbca77d53220f0 
│                       │      │                  ├ [19]: https://github.com/python/cpython/issues/160097 
│                       │      │                  ├ [20]: https://github.com/python/cpython/pull/160098 
│                       │      │                  ├ [21]: https://linux.oracle.com/cve/CVE-2026-114583.html 
│                       │      │                  ├ [22]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │      │                  ├ [23]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/43JOWPRAV5DI3VZ4FUEUAZOHCATXXOCK
│                       │      │                  │       / 
│                       │      │                  ├ [24]: https://nvd.nist.gov/vuln/detail/CVE-2026-114583 
│                       │      │                  ╰ [25]: https://www.cve.org/CVERecord?id=CVE-2026-114583 
│                       │      ├ PublishedDate   : 2026-10-22T21:17:16.543Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T13:17:35.597Z 
│                       ├ [63] ╭ VulnerabilityID : CVE-2026-115557 
│                       │      ├ PkgID           : python3@3.14.8-r0 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : aedecb761ac500db 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115557 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:eec9311133ffe1c0d418586845d434ccc2b88e48b7d8c38b71445
│                       │      │                   5aeb54e313e 
│                       │      ├ Title           : python: Distrust compromised eMudhra intermediate
│                       │      │                   certificates in Python ssl module 
│                       │      ├ Description     : Python has added a denylist for known compromised
│                       │      │                   certificates to the "ssl" module to ensure user safety even
│                       │      │                   without certificate revocation configured. Known compromised
│                       │      │                    certificates will automatically be rejected regardless of
│                       │      │                   the SSLContext policy configuration. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-299 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 4 
│                       │      │                  ├ bitnami    : 4 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                       │      │                  │         │            /VI:H/VA:H/SC:H/SI:H/SA:H 
│                       │      │                  │         ╰ V40Score : 9.4 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 6.8 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/20
│                       │      │                  │       /29 
│                       │      │                  ├ [1] : http://www.openwall.com/lists/oss-security/2026/10/24/5 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:98533 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-115557 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2560301 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2560301 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2562522 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-103995 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-115557 
│                       │      │                  ├ [10]: https://emudhra.we-have-a-problem.com/ 
│                       │      │                  ├ [11]: https://errata.almalinux.org/9/ALSA-2026-98533.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:98533 
│                       │      │                  ├ [13]: https://github.com/python/cpython/commit/21a50891ab4b
│                       │      │                  │       e2e9955239e625ae2b40c6b1854d 
│                       │      │                  ├ [14]: https://github.com/python/cpython/commit/36cd295f32fc
│                       │      │                  │       9ba19399e01abee91231440a41dd 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/48d9b2712cd5
│                       │      │                  │       2206c7a5882d0fdca4863ed65e93 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/7dd8b4736a14
│                       │      │                  │       19750b94a388e6d158be15836fe6 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/98f0e4ed349f
│                       │      │                  │       370dc8a00366da1a9797e11c9ed5 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/a17d9ef54900
│                       │      │                  │       8133eadf20689b1f4787902efe5b 
│                       │      │                  ├ [19]: https://github.com/python/cpython/commit/af52b41afa43
│                       │      │                  │       30fb38583db553631baa2f122f90 
│                       │      │                  ├ [20]: https://github.com/python/cpython/commit/c7fd7edf7e0d
│                       │      │                  │       122a3973cf676fae21b6aaa650a8 
│                       │      │                  ├ [21]: https://github.com/python/cpython/commit/e2a9dd97ef95
│                       │      │                  │       71c710ac0afaa834c8879aebce78 
│                       │      │                  ├ [22]: https://github.com/python/cpython/commit/e4500d8a437e
│                       │      │                  │       e5b988a5410cb9b59d177aa01370 
│                       │      │                  ├ [23]: https://github.com/python/cpython/commit/e4f63e65a93c
│                       │      │                  │       f44c14274aa987e644b8c003625e 
│                       │      │                  ├ [24]: https://github.com/python/cpython/commit/e9bf2cf84eeb
│                       │      │                  │       f838a1edaa1c648c2b36345b99d3 
│                       │      │                  ├ [25]: https://github.com/python/cpython/issues/160040 
│                       │      │                  ├ [26]: https://github.com/python/cpython/pull/160042 
│                       │      │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-115557.html 
│                       │      │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98533.html 
│                       │      │                  ├ [29]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/FNAJMZV6XQYLVPABNINDMF3VF66AYLW4
│                       │      │                  │       / 
│                       │      │                  ├ [30]: https://nvd.nist.gov/vuln/detail/CVE-2026-115557 
│                       │      │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-115557 
│                       │      ├ PublishedDate   : 2026-10-24T15:17:33.6Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T15:17:15Z 
│                       ├ [64] ╭ VulnerabilityID : CVE-2026-12345 
│                       │      ├ PkgID           : python3@3.14.8-r0 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : aedecb761ac500db 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-12345 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ff13ea185b5817fcc8396bf471a329be7d91e19fb43760cc805c8
│                       │      │                   2c898904d41 
│                       │      ├ Title           : python: python: Arbitrary file deletion via race condition
│                       │      │                   during temporary directory cleanup 
│                       │      ├ Description     : The cleanup of tempfile.TemporaryDirectory is vulnerable to
│                       │      │                   a race condition. An attacker who can modify the tree during
│                       │      │                    cleanup can replace a directory with a symbolic link,
│                       │      │                   causing files outside of the temporary directory to be
│                       │      │                   deleted or have their permissions and file flags reset, with
│                       │      │                    the privileges of the process performing the cleanup. Note
│                       │      │                   that platforms where shutil.rmtree.avoids_symlink_attacks is
│                       │      │                    false, remain affected, and file flags may still be reset
│                       │      │                   outside of the tree on all platforms. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 5.9 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:H 
│                       │      │                            ╰ V3Score : 6.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/09/29
│                       │      │                  │       /40 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:89742 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-12345 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2544127 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2544138 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2544127 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2544138 
│                       │      │                  ├ [9] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-12345 
│                       │      │                  ├ [11]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-19445 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-19553 
│                       │      │                  ├ [13]: https://errata.almalinux.org/9/ALSA-2026-89742.html 
│                       │      │                  ├ [14]: https://errata.rockylinux.org/RLSA-2026:89742 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/0478b5278811
│                       │      │                  │       7db4b831b3efd648f56b777628aa 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/06ef3d43fdaf
│                       │      │                  │       4da97af12fa694b4886092c4b970 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/458e7134a5af
│                       │      │                  │       7f86aee9d21b51cf499b41aa4420 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/58ed0259cae5
│                       │      │                  │       09a19138795df302fe60b544dc74 
│                       │      │                  ├ [19]: https://github.com/python/cpython/commit/5c20517a4fc5
│                       │      │                  │       6683efe63a7751020db9573f538d 
│                       │      │                  ├ [20]: https://github.com/python/cpython/commit/aa17c688d2c1
│                       │      │                  │       60969f2c8963f4454cdd139808e7 
│                       │      │                  ├ [21]: https://github.com/python/cpython/commit/c39b52d00b42
│                       │      │                  │       200aaadff679e2fe3f1006d57c58 
│                       │      │                  ├ [22]: https://github.com/python/cpython/commit/e1f3590f155c
│                       │      │                  │       6d66007e958c98c9d69316551993 
│                       │      │                  ├ [23]: https://github.com/python/cpython/issues/157579 
│                       │      │                  ├ [24]: https://github.com/python/cpython/pull/157580 
│                       │      │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-12345.html 
│                       │      │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98615.html 
│                       │      │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-12345 
│                       │      │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-12345 
│                       │      ├ PublishedDate   : 2026-09-29T18:17:14.707Z 
│                       │      ╰ LastModifiedDate: 2026-11-19T01:16:48.603Z 
│                       ├ [65] ╭ VulnerabilityID : CVE-2026-114583 
│                       │      ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dist
│                       │      │                  │       ro=3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 264f009a68490993 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114583 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:d4fcf9d5386707a6b392db7539080e5ef61b01685ae9ddf5536ed
│                       │      │                   886219393c8 
│                       │      ├ Title           : python: python: Arbitrary file write via tarfile extraction
│                       │      │                   filter bypass 
│                       │      ├ Description     : tarfile.tar_filter could be bypassed using crafted link
│                       │      │                   entries, including symlinks with empty or directory-like
│                       │      │                   names, to redirect later archive members outside the
│                       │      │                   intended extraction directory. This allowed a malicious tar
│                       │      │                   archive to cause tarfile.extractall() with filter="tar" to
│                       │      │                   write files outside the destination directory, subject to
│                       │      │                   the permissions of the extracting process.
│                       │      │                   
│                       │      │                   This is the tarfile.tar_filter counterpart of CVE-2026-7774,
│                       │      │                    which covered tarfile.data_filter. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-22 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.9 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 6.2 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99691 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-114583 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2559388 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2563615 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2559388 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2562522 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-103995 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-114583 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-116566 
│                       │      │                  ├ [11]: https://errata.almalinux.org/8/ALSA-2026-99691.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:99691 
│                       │      │                  ├ [13]: https://github.com/python/cpython/commit/04d8fca7da2c
│                       │      │                  │       f3ebc0881fec8a53a1330c3b665d 
│                       │      │                  ├ [14]: https://github.com/python/cpython/commit/0901ad4ffb22
│                       │      │                  │       605f12b705d1c1197f0a01f0ba0b 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/bc93f8ad4c4a
│                       │      │                  │       0f92d184ec8fccc8ff8a651dcec2 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/c6ada4017743
│                       │      │                  │       6e4e2533a7b252082b5f0c043477 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/e7e0b3523ad6
│                       │      │                  │       ba8472873dda594cf4021a16f8b5 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/f4401da82e2b
│                       │      │                  │       aec5dab06cf070fbca77d53220f0 
│                       │      │                  ├ [19]: https://github.com/python/cpython/issues/160097 
│                       │      │                  ├ [20]: https://github.com/python/cpython/pull/160098 
│                       │      │                  ├ [21]: https://linux.oracle.com/cve/CVE-2026-114583.html 
│                       │      │                  ├ [22]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │      │                  ├ [23]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/43JOWPRAV5DI3VZ4FUEUAZOHCATXXOCK
│                       │      │                  │       / 
│                       │      │                  ├ [24]: https://nvd.nist.gov/vuln/detail/CVE-2026-114583 
│                       │      │                  ╰ [25]: https://www.cve.org/CVERecord?id=CVE-2026-114583 
│                       │      ├ PublishedDate   : 2026-10-22T21:17:16.543Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T13:17:35.597Z 
│                       ├ [66] ╭ VulnerabilityID : CVE-2026-115557 
│                       │      ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dist
│                       │      │                  │       ro=3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 264f009a68490993 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115557 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:24cf48239c46841ff4d2f98ba1450da94cbb71e17aef054b54f12
│                       │      │                   80c8af312bc 
│                       │      ├ Title           : python: Distrust compromised eMudhra intermediate
│                       │      │                   certificates in Python ssl module 
│                       │      ├ Description     : Python has added a denylist for known compromised
│                       │      │                   certificates to the "ssl" module to ensure user safety even
│                       │      │                   without certificate revocation configured. Known compromised
│                       │      │                    certificates will automatically be rejected regardless of
│                       │      │                   the SSLContext policy configuration. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-299 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 4 
│                       │      │                  ├ bitnami    : 4 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                       │      │                  │         │            /VI:H/VA:H/SC:H/SI:H/SA:H 
│                       │      │                  │         ╰ V40Score : 9.4 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 6.8 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/20
│                       │      │                  │       /29 
│                       │      │                  ├ [1] : http://www.openwall.com/lists/oss-security/2026/10/24/5 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:98533 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-115557 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2560301 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2560301 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2562522 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-103995 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-115557 
│                       │      │                  ├ [10]: https://emudhra.we-have-a-problem.com/ 
│                       │      │                  ├ [11]: https://errata.almalinux.org/9/ALSA-2026-98533.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:98533 
│                       │      │                  ├ [13]: https://github.com/python/cpython/commit/21a50891ab4b
│                       │      │                  │       e2e9955239e625ae2b40c6b1854d 
│                       │      │                  ├ [14]: https://github.com/python/cpython/commit/36cd295f32fc
│                       │      │                  │       9ba19399e01abee91231440a41dd 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/48d9b2712cd5
│                       │      │                  │       2206c7a5882d0fdca4863ed65e93 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/7dd8b4736a14
│                       │      │                  │       19750b94a388e6d158be15836fe6 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/98f0e4ed349f
│                       │      │                  │       370dc8a00366da1a9797e11c9ed5 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/a17d9ef54900
│                       │      │                  │       8133eadf20689b1f4787902efe5b 
│                       │      │                  ├ [19]: https://github.com/python/cpython/commit/af52b41afa43
│                       │      │                  │       30fb38583db553631baa2f122f90 
│                       │      │                  ├ [20]: https://github.com/python/cpython/commit/c7fd7edf7e0d
│                       │      │                  │       122a3973cf676fae21b6aaa650a8 
│                       │      │                  ├ [21]: https://github.com/python/cpython/commit/e2a9dd97ef95
│                       │      │                  │       71c710ac0afaa834c8879aebce78 
│                       │      │                  ├ [22]: https://github.com/python/cpython/commit/e4500d8a437e
│                       │      │                  │       e5b988a5410cb9b59d177aa01370 
│                       │      │                  ├ [23]: https://github.com/python/cpython/commit/e4f63e65a93c
│                       │      │                  │       f44c14274aa987e644b8c003625e 
│                       │      │                  ├ [24]: https://github.com/python/cpython/commit/e9bf2cf84eeb
│                       │      │                  │       f838a1edaa1c648c2b36345b99d3 
│                       │      │                  ├ [25]: https://github.com/python/cpython/issues/160040 
│                       │      │                  ├ [26]: https://github.com/python/cpython/pull/160042 
│                       │      │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-115557.html 
│                       │      │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98533.html 
│                       │      │                  ├ [29]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/FNAJMZV6XQYLVPABNINDMF3VF66AYLW4
│                       │      │                  │       / 
│                       │      │                  ├ [30]: https://nvd.nist.gov/vuln/detail/CVE-2026-115557 
│                       │      │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-115557 
│                       │      ├ PublishedDate   : 2026-10-24T15:17:33.6Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T15:17:15Z 
│                       ├ [67] ╭ VulnerabilityID : CVE-2026-12345 
│                       │      ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dist
│                       │      │                  │       ro=3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 264f009a68490993 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-12345 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a330dd41001ec75ea6e2feefb7fae78a598859870526d75c062ad
│                       │      │                   1d8e4187c4d 
│                       │      ├ Title           : python: python: Arbitrary file deletion via race condition
│                       │      │                   during temporary directory cleanup 
│                       │      ├ Description     : The cleanup of tempfile.TemporaryDirectory is vulnerable to
│                       │      │                   a race condition. An attacker who can modify the tree during
│                       │      │                    cleanup can replace a directory with a symbolic link,
│                       │      │                   causing files outside of the temporary directory to be
│                       │      │                   deleted or have their permissions and file flags reset, with
│                       │      │                    the privileges of the process performing the cleanup. Note
│                       │      │                   that platforms where shutil.rmtree.avoids_symlink_attacks is
│                       │      │                    false, remain affected, and file flags may still be reset
│                       │      │                   outside of the tree on all platforms. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 5.9 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:H 
│                       │      │                            ╰ V3Score : 6.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/09/29
│                       │      │                  │       /40 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:89742 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-12345 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2544127 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2544138 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2544127 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2544138 
│                       │      │                  ├ [9] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-12345 
│                       │      │                  ├ [11]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-19445 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-19553 
│                       │      │                  ├ [13]: https://errata.almalinux.org/9/ALSA-2026-89742.html 
│                       │      │                  ├ [14]: https://errata.rockylinux.org/RLSA-2026:89742 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/0478b5278811
│                       │      │                  │       7db4b831b3efd648f56b777628aa 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/06ef3d43fdaf
│                       │      │                  │       4da97af12fa694b4886092c4b970 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/458e7134a5af
│                       │      │                  │       7f86aee9d21b51cf499b41aa4420 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/58ed0259cae5
│                       │      │                  │       09a19138795df302fe60b544dc74 
│                       │      │                  ├ [19]: https://github.com/python/cpython/commit/5c20517a4fc5
│                       │      │                  │       6683efe63a7751020db9573f538d 
│                       │      │                  ├ [20]: https://github.com/python/cpython/commit/aa17c688d2c1
│                       │      │                  │       60969f2c8963f4454cdd139808e7 
│                       │      │                  ├ [21]: https://github.com/python/cpython/commit/c39b52d00b42
│                       │      │                  │       200aaadff679e2fe3f1006d57c58 
│                       │      │                  ├ [22]: https://github.com/python/cpython/commit/e1f3590f155c
│                       │      │                  │       6d66007e958c98c9d69316551993 
│                       │      │                  ├ [23]: https://github.com/python/cpython/issues/157579 
│                       │      │                  ├ [24]: https://github.com/python/cpython/pull/157580 
│                       │      │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-12345.html 
│                       │      │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98615.html 
│                       │      │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-12345 
│                       │      │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-12345 
│                       │      ├ PublishedDate   : 2026-09-29T18:17:14.707Z 
│                       │      ╰ LastModifiedDate: 2026-11-19T01:16:48.603Z 
│                       ├ [68] ╭ VulnerabilityID : CVE-2026-114583 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x8
│                       │      │                  │       6_64&distro=3.25.0_alpha20260805 
│                       │      │                  ╰ UID : ee5752011416038f 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114583 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:32fc6f25c9f7d95d6b388a0135ce6b96797fb1b8cf86c227ee1fd
│                       │      │                   3175aeb7d02 
│                       │      ├ Title           : python: python: Arbitrary file write via tarfile extraction
│                       │      │                   filter bypass 
│                       │      ├ Description     : tarfile.tar_filter could be bypassed using crafted link
│                       │      │                   entries, including symlinks with empty or directory-like
│                       │      │                   names, to redirect later archive members outside the
│                       │      │                   intended extraction directory. This allowed a malicious tar
│                       │      │                   archive to cause tarfile.extractall() with filter="tar" to
│                       │      │                   write files outside the destination directory, subject to
│                       │      │                   the permissions of the extracting process.
│                       │      │                   
│                       │      │                   This is the tarfile.tar_filter counterpart of CVE-2026-7774,
│                       │      │                    which covered tarfile.data_filter. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-22 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.9 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 6.2 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99691 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-114583 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2559388 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2563615 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2559388 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2562522 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-103995 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-114583 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-116566 
│                       │      │                  ├ [11]: https://errata.almalinux.org/8/ALSA-2026-99691.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:99691 
│                       │      │                  ├ [13]: https://github.com/python/cpython/commit/04d8fca7da2c
│                       │      │                  │       f3ebc0881fec8a53a1330c3b665d 
│                       │      │                  ├ [14]: https://github.com/python/cpython/commit/0901ad4ffb22
│                       │      │                  │       605f12b705d1c1197f0a01f0ba0b 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/bc93f8ad4c4a
│                       │      │                  │       0f92d184ec8fccc8ff8a651dcec2 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/c6ada4017743
│                       │      │                  │       6e4e2533a7b252082b5f0c043477 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/e7e0b3523ad6
│                       │      │                  │       ba8472873dda594cf4021a16f8b5 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/f4401da82e2b
│                       │      │                  │       aec5dab06cf070fbca77d53220f0 
│                       │      │                  ├ [19]: https://github.com/python/cpython/issues/160097 
│                       │      │                  ├ [20]: https://github.com/python/cpython/pull/160098 
│                       │      │                  ├ [21]: https://linux.oracle.com/cve/CVE-2026-114583.html 
│                       │      │                  ├ [22]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │      │                  ├ [23]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/43JOWPRAV5DI3VZ4FUEUAZOHCATXXOCK
│                       │      │                  │       / 
│                       │      │                  ├ [24]: https://nvd.nist.gov/vuln/detail/CVE-2026-114583 
│                       │      │                  ╰ [25]: https://www.cve.org/CVERecord?id=CVE-2026-114583 
│                       │      ├ PublishedDate   : 2026-10-22T21:17:16.543Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T13:17:35.597Z 
│                       ├ [69] ╭ VulnerabilityID : CVE-2026-115557 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x8
│                       │      │                  │       6_64&distro=3.25.0_alpha20260805 
│                       │      │                  ╰ UID : ee5752011416038f 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115557 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:43f15b5687d54ed1b3c0e9a3635372c816b949835bfeb20ccf1cb
│                       │      │                   babffab51c2 
│                       │      ├ Title           : python: Distrust compromised eMudhra intermediate
│                       │      │                   certificates in Python ssl module 
│                       │      ├ Description     : Python has added a denylist for known compromised
│                       │      │                   certificates to the "ssl" module to ensure user safety even
│                       │      │                   without certificate revocation configured. Known compromised
│                       │      │                    certificates will automatically be rejected regardless of
│                       │      │                   the SSLContext policy configuration. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-299 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 4 
│                       │      │                  ├ bitnami    : 4 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                       │      │                  │         │            /VI:H/VA:H/SC:H/SI:H/SA:H 
│                       │      │                  │         ╰ V40Score : 9.4 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 6.8 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/20
│                       │      │                  │       /29 
│                       │      │                  ├ [1] : http://www.openwall.com/lists/oss-security/2026/10/24/5 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:98533 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-115557 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2560301 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2560301 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2562522 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-103995 
│                       │      │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-115557 
│                       │      │                  ├ [10]: https://emudhra.we-have-a-problem.com/ 
│                       │      │                  ├ [11]: https://errata.almalinux.org/9/ALSA-2026-98533.html 
│                       │      │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:98533 
│                       │      │                  ├ [13]: https://github.com/python/cpython/commit/21a50891ab4b
│                       │      │                  │       e2e9955239e625ae2b40c6b1854d 
│                       │      │                  ├ [14]: https://github.com/python/cpython/commit/36cd295f32fc
│                       │      │                  │       9ba19399e01abee91231440a41dd 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/48d9b2712cd5
│                       │      │                  │       2206c7a5882d0fdca4863ed65e93 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/7dd8b4736a14
│                       │      │                  │       19750b94a388e6d158be15836fe6 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/98f0e4ed349f
│                       │      │                  │       370dc8a00366da1a9797e11c9ed5 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/a17d9ef54900
│                       │      │                  │       8133eadf20689b1f4787902efe5b 
│                       │      │                  ├ [19]: https://github.com/python/cpython/commit/af52b41afa43
│                       │      │                  │       30fb38583db553631baa2f122f90 
│                       │      │                  ├ [20]: https://github.com/python/cpython/commit/c7fd7edf7e0d
│                       │      │                  │       122a3973cf676fae21b6aaa650a8 
│                       │      │                  ├ [21]: https://github.com/python/cpython/commit/e2a9dd97ef95
│                       │      │                  │       71c710ac0afaa834c8879aebce78 
│                       │      │                  ├ [22]: https://github.com/python/cpython/commit/e4500d8a437e
│                       │      │                  │       e5b988a5410cb9b59d177aa01370 
│                       │      │                  ├ [23]: https://github.com/python/cpython/commit/e4f63e65a93c
│                       │      │                  │       f44c14274aa987e644b8c003625e 
│                       │      │                  ├ [24]: https://github.com/python/cpython/commit/e9bf2cf84eeb
│                       │      │                  │       f838a1edaa1c648c2b36345b99d3 
│                       │      │                  ├ [25]: https://github.com/python/cpython/issues/160040 
│                       │      │                  ├ [26]: https://github.com/python/cpython/pull/160042 
│                       │      │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-115557.html 
│                       │      │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98533.html 
│                       │      │                  ├ [29]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/FNAJMZV6XQYLVPABNINDMF3VF66AYLW4
│                       │      │                  │       / 
│                       │      │                  ├ [30]: https://nvd.nist.gov/vuln/detail/CVE-2026-115557 
│                       │      │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-115557 
│                       │      ├ PublishedDate   : 2026-10-24T15:17:33.6Z 
│                       │      ╰ LastModifiedDate: 2026-11-02T15:17:15Z 
│                       ├ [70] ╭ VulnerabilityID : CVE-2026-12345 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x8
│                       │      │                  │       6_64&distro=3.25.0_alpha20260805 
│                       │      │                  ╰ UID : ee5752011416038f 
│                       │      ├ InstalledVersion: 3.14.8-r0 
│                       │      ├ FixedVersion    : 3.14.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                       │      │                  │         89095da1010f5b0ac28f 
│                       │      │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                       │      │                            7d178d228448d8a4bb0a 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-12345 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f2ec7f9f27a6f65c3608130f441559acbf439aba426ccb9c5a756
│                       │      │                   cc0d41b1880 
│                       │      ├ Title           : python: python: Arbitrary file deletion via race condition
│                       │      │                   during temporary directory cleanup 
│                       │      ├ Description     : The cleanup of tempfile.TemporaryDirectory is vulnerable to
│                       │      │                   a race condition. An attacker who can modify the tree during
│                       │      │                    cleanup can replace a directory with a symbolic link,
│                       │      │                   causing files outside of the temporary directory to be
│                       │      │                   deleted or have their permissions and file flags reset, with
│                       │      │                    the privileges of the process performing the cleanup. Note
│                       │      │                   that platforms where shutil.rmtree.avoids_symlink_attacks is
│                       │      │                    false, remain affected, and file flags may still be reset
│                       │      │                   outside of the tree on all platforms. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 5.9 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:H 
│                       │      │                            ╰ V3Score : 6.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/09/29
│                       │      │                  │       /40 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:89742 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-12345 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2544127 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2544138 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2544127 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2544138 
│                       │      │                  ├ [9] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [10]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-12345 
│                       │      │                  ├ [11]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-19445 
│                       │      │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-19553 
│                       │      │                  ├ [13]: https://errata.almalinux.org/9/ALSA-2026-89742.html 
│                       │      │                  ├ [14]: https://errata.rockylinux.org/RLSA-2026:89742 
│                       │      │                  ├ [15]: https://github.com/python/cpython/commit/0478b5278811
│                       │      │                  │       7db4b831b3efd648f56b777628aa 
│                       │      │                  ├ [16]: https://github.com/python/cpython/commit/06ef3d43fdaf
│                       │      │                  │       4da97af12fa694b4886092c4b970 
│                       │      │                  ├ [17]: https://github.com/python/cpython/commit/458e7134a5af
│                       │      │                  │       7f86aee9d21b51cf499b41aa4420 
│                       │      │                  ├ [18]: https://github.com/python/cpython/commit/58ed0259cae5
│                       │      │                  │       09a19138795df302fe60b544dc74 
│                       │      │                  ├ [19]: https://github.com/python/cpython/commit/5c20517a4fc5
│                       │      │                  │       6683efe63a7751020db9573f538d 
│                       │      │                  ├ [20]: https://github.com/python/cpython/commit/aa17c688d2c1
│                       │      │                  │       60969f2c8963f4454cdd139808e7 
│                       │      │                  ├ [21]: https://github.com/python/cpython/commit/c39b52d00b42
│                       │      │                  │       200aaadff679e2fe3f1006d57c58 
│                       │      │                  ├ [22]: https://github.com/python/cpython/commit/e1f3590f155c
│                       │      │                  │       6d66007e958c98c9d69316551993 
│                       │      │                  ├ [23]: https://github.com/python/cpython/issues/157579 
│                       │      │                  ├ [24]: https://github.com/python/cpython/pull/157580 
│                       │      │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-12345.html 
│                       │      │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98615.html 
│                       │      │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-12345 
│                       │      │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-12345 
│                       │      ├ PublishedDate   : 2026-09-29T18:17:14.707Z 
│                       │      ╰ LastModifiedDate: 2026-11-19T01:16:48.603Z 
│                       ╰ [71] ╭ VulnerabilityID : CVE-2026-4738 
│                              ├ PkgID           : zlib@1.3.2-r1 
│                              ├ PkgName         : zlib 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.25.
│                              │                  │       0_alpha20260805 
│                              │                  ╰ UID : 4d4212c9cc5778eb 
│                              ├ InstalledVersion: 1.3.2-r1 
│                              ├ FixedVersion    : 1.4-r0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a44
│                              │                  │         89095da1010f5b0ac28f 
│                              │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791ec
│                              │                            7d178d228448d8a4bb0a 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:a30e2b4a8c13ebe82ca6f2f0c08c75c39634de121ee44eff0ed22
│                              │                   ddc59286e6f 
│                              ├ Title           : Improper Restriction of Operations within the Bounds of a
│                              │                   Memory Buffe ... 
│                              ├ Description     : Improper Restriction of Operations within the Bounds of a
│                              │                   Memory Buffer vulnerability in OSGeo gdal
│                              │                   (frmts/zlib/contrib/infback9 modules). This vulnerability is
│                              │                    associated with program files inftree9.C‎.
│                              │                   
│                              │                   This issue affects gdal: before 3.11.0. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs           ─ [0]: CWE-119 
│                              ├ VendorSeverity   ╭ bitnami: 4 
│                              │                  ├ julia  : 4 
│                              │                  ╰ ubuntu : 2 
│                              ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                              │                  │         │            /VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y
│                              │                  │         │            /R:U/V:C/RE:L/U:Amber 
│                              │                  │         ╰ V40Score : 9.4 
│                              │                  ╰ julia   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                              │                            │            /VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y
│                              │                            │            /R:U/V:C/RE:L/U:Amber 
│                              │                            ╰ V40Score : 9.4 
│                              ├ References       ╭ [0]: https://github.com/OSGeo/gdal/pull/12244 
│                              │                  ├ [1]: https://github.com/advisories/GHSA-hp6p-5qh5-w9fj 
│                              │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-4738 
│                              │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-4738 
│                              ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                              ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
