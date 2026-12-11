```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:lite (alpine 3.25.0_alpha20260805) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]   ╭ VulnerabilityID : CVE-2026-140044 
│                       │       ├ PkgID           : busybox@1.38.0-r7 
│                       │       ├ PkgName         : busybox 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r7?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 6c987f4901e10dd2 
│                       │       ├ InstalledVersion: 1.38.0-r7 
│                       │       ├ FixedVersion    : 1.38.0-r9 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:dfc8d40044fad920ef6756fb46af972e115817e7e3e7b406a4e4
│                       │       │                   3be38dc2f459 
│                       │       ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │       │                   HTTP daemon document root 
│                       │       ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │       │                    httpd without an explicit document root or
│                       │       │                   reduced-privilege user when HTTPD_OPTS is unset. In the
│                       │       │                   validated standard OpenRC boot path, the service runs as
│                       │       │                   UID/GID 0 with / as its working directory and listens on
│                       │       │                   port 80. Because BusyBox uses its current directory as the
│                       │       │                   default HTTP home, an unauthenticated network client can
│                       │       │                   retrieve URL-addressable files and special filesystem
│                       │       │                   objects that the root process can open. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-552 
│                       │       ├ VendorSeverity   ─ redhat: 3 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           N/A:N 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │       │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │       │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/0
│                       │       │                  │      6463674236653aa3ba0795479b04675c29e668c/main/busybox/
│                       │       │                  │      httpd.initd 
│                       │       │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit
│                       │       │                  │      /670c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │       │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64
│                       │       │                  │      /busybox-extras-openrc 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │       ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │       ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [1]   ╭ VulnerabilityID : CVE-2026-140044 
│                       │       ├ PkgID           : busybox-binsh@1.38.0-r7 
│                       │       ├ PkgName         : busybox-binsh 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r7?arch=x86_64&d
│                       │       │                  │       istro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 945c83a95371d39c 
│                       │       ├ InstalledVersion: 1.38.0-r7 
│                       │       ├ FixedVersion    : 1.38.0-r9 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:2b3568a066e5646a56f30a126e726a82d1f216bb9add79eec423
│                       │       │                   e41ed66ca25d 
│                       │       ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │       │                   HTTP daemon document root 
│                       │       ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │       │                    httpd without an explicit document root or
│                       │       │                   reduced-privilege user when HTTPD_OPTS is unset. In the
│                       │       │                   validated standard OpenRC boot path, the service runs as
│                       │       │                   UID/GID 0 with / as its working directory and listens on
│                       │       │                   port 80. Because BusyBox uses its current directory as the
│                       │       │                   default HTTP home, an unauthenticated network client can
│                       │       │                   retrieve URL-addressable files and special filesystem
│                       │       │                   objects that the root process can open. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-552 
│                       │       ├ VendorSeverity   ─ redhat: 3 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           N/A:N 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │       │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │       │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/0
│                       │       │                  │      6463674236653aa3ba0795479b04675c29e668c/main/busybox/
│                       │       │                  │      httpd.initd 
│                       │       │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit
│                       │       │                  │      /670c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │       │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64
│                       │       │                  │      /busybox-extras-openrc 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │       ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │       ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [2]   ╭ VulnerabilityID : CVE-2026-127039 
│                       │       ├ PkgID           : gnutls@3.8.13-r0 
│                       │       ├ PkgName         : gnutls 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/gnutls@3.8.13-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : 929851cbe1119fc9 
│                       │       ├ InstalledVersion: 3.8.13-r0 
│                       │       ├ FixedVersion    : 3.8.14-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-127039 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:00d9da027d142e6e0a9f1e9c1e8466688eb07ff3751f9872bd84
│                       │       │                   d64a50ffa3b4 
│                       │       ├ Title           : The certificate authentication info handling in gnutls from
│                       │       │                    2.5.9 up t ... 
│                       │       ├ Description     : The certificate authentication info handling in gnutls from
│                       │       │                    2.5.9 up to 3.8.13 does not reset the certificate count
│                       │       │                   and list pointer when re-allocation of raw_certificate_list
│                       │       │                    fails, which allows remote attackers to cause a denial of
│                       │       │                   service for a peer under heap pressure. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ azure : 2 
│                       │       │                  ├ photon: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ References       ╭ [0]: https://gitlab.com/gnutls/gnutls/-/work_items/1863 
│                       │       │                  ├ [1]: https://gnutls.org/security-new.html 
│                       │       │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-127039 
│                       │       │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-127039 
│                       │       │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/11/1
│                       │       │                         9/3 
│                       │       ├ PublishedDate   : 2026-11-19T00:17:41.443Z 
│                       │       ╰ LastModifiedDate: 2026-11-23T16:06:05.54Z 
│                       ├ [3]   ╭ VulnerabilityID : CVE-2026-127040 
│                       │       ├ PkgID           : gnutls@3.8.13-r0 
│                       │       ├ PkgName         : gnutls 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/gnutls@3.8.13-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : 929851cbe1119fc9 
│                       │       ├ InstalledVersion: 3.8.13-r0 
│                       │       ├ FixedVersion    : 3.8.14-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-127040 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:33741667e46a3d107ee012b5e55bb1dff3840730d3d031291ca8
│                       │       │                   365dad18253c 
│                       │       ├ Title           : The RSA-PSK ClientKeyExchange handler in gnutls before
│                       │       │                   3.8.14 does not ... 
│                       │       ├ Description     : The RSA-PSK ClientKeyExchange handler in gnutls before
│                       │       │                   3.8.14 does not return after detecting a memory allocation
│                       │       │                   failure when copying the PSK username, which allows remote
│                       │       │                   attackers to cause a denial of service for a peer under
│                       │       │                   heap pressure. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ azure : 2 
│                       │       │                  ├ photon: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ References       ╭ [0]: https://gitlab.com/gnutls/gnutls/-/work_items/1868 
│                       │       │                  ├ [1]: https://gnutls.org/security-new.html 
│                       │       │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-127040 
│                       │       │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-127040 
│                       │       │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/11/1
│                       │       │                         9/3 
│                       │       ├ PublishedDate   : 2026-11-19T00:17:41.597Z 
│                       │       ╰ LastModifiedDate: 2026-11-23T16:06:05.54Z 
│                       ├ [4]   ╭ VulnerabilityID : CVE-2026-127231 
│                       │       ├ PkgID           : gnutls@3.8.13-r0 
│                       │       ├ PkgName         : gnutls 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/gnutls@3.8.13-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : 929851cbe1119fc9 
│                       │       ├ InstalledVersion: 3.8.13-r0 
│                       │       ├ FixedVersion    : 3.8.14-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-127231 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:f274c23c3ffb58031fa3843d01c16e1d0ca8dac483c662dbf8f9
│                       │       │                   5de1a5a656f7 
│                       │       ├ Title           : A double free in the X.509 name constraints enforcement of
│                       │       │                   GnuTLS 3.8. ... 
│                       │       ├ Description     : A double free in the X.509 name constraints enforcement of
│                       │       │                   GnuTLS 3.8.13 on all platforms allows a remote attacker to
│                       │       │                   cause a denial of service (application crash) via a
│                       │       │                   certificate chain containing a NameConstraints extension
│                       │       │                   processed while the application is under memory pressure.
│                       │       │                   When an already populated name constraints object is
│                       │       │                   reinitialized, previously freed list pointers are not
│                       │       │                   cleared, so a memory allocation failure precisely at
│                       │       │                   reinitialization leaves a dangling pointer that is freed
│                       │       │                   again during a later cleanup. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-415 
│                       │       ├ VendorSeverity   ╭ azure : 2 
│                       │       │                  ╰ photon: 2 
│                       │       ├ References       ╭ [0]: https://gitlab.com/gnutls/gnutls/-/work_items/1906 
│                       │       │                  ├ [1]: https://gnutls.org/security-new.html 
│                       │       │                  ╰ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-127231 
│                       │       ├ PublishedDate   : 2026-11-19T00:17:41.717Z 
│                       │       ╰ LastModifiedDate: 2026-11-23T16:06:05.54Z 
│                       ├ [5]   ╭ VulnerabilityID : CVE-2026-107364 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107364 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:8936fd4b9a3d567a5d430c624903091550eb75d1d3eb9b05d4dd
│                       │       │                   09494d944c3b 
│                       │       ├ Title           : krb5: Unauthenticated KDC DoS based on ASN.1 decoder read
│                       │       │                   overrun 
│                       │       ├ Description     : In all released versions of MIT krb5, an unauthenticated
│                       │       │                   attacker can cause a KDC process to perform a large read
│                       │       │                   overrun, likely causing the process to terminate. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │                          ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107364 
│                       │                          ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                          ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                          ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                          ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                          ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                          ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                          ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                          ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                          ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                          ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                          ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                          ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                          ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                          ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                          ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                          ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                          ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                          ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                          ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                          ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                          ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                          ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                          ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                          ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                          ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                          ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                          ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                          ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                          ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                          ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                          ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                          ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                          ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                          ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                          ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                          ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                          ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                          ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                          ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                          ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107364 
│                       │                          ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107708 
│                       │                          ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107778 
│                       │                          ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107884 
│                       │                          ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-111423 
│                       │                          ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112314 
│                       │                          ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112315 
│                       │                          ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112316 
│                       │                          ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112317 
│                       │                          ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112318 
│                       │                          ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112319 
│                       │                          ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112320 
│                       │                          ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112321 
│                       │                          ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112322 
│                       │                          ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112323 
│                       │                          ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-118380 
│                       │                          ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-119079 
│                       │                          ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71199 
│                       │                          ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71200 
│                       │                          ├ [60]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │                          ├ [61]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │                          ├ [62]: https://linux.oracle.com/cve/CVE-2026-107364.html 
│                       │                          ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                          ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/
│                       │                          │       2026q4/000212.html 
│                       │                          ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-107364 
│                       │                          ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                          ├ [67]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │                          ╰ [68]: https://www.cve.org/CVERecord?id=CVE-2026-107364 
│                       ├ [6]   ╭ VulnerabilityID : CVE-2026-112315 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112315 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:8e213581317ec9b9e9a2d903562a21c033101d9c7cbc86bdc25e
│                       │       │                   285e6a3f385c 
│                       │       ├ Title           : krb5: MIT krb5 kadmind unauthenticated memory leak DoS in
│                       │       │                   RPCSEC_GSS buffer decode failure 
│                       │       ├ Description     : The RPCSEC_GSS authentication routines in
│                       │       │                   lib/rpc/authgss_prot.c in MIT Kerberos 5 (aka krb5) 1.4 and
│                       │       │                    later do not free partially decoded buffers on failure,
│                       │       │                   which allows remote attackers to cause a denial of service
│                       │       │                   (memory leak in kadmind) via crafted RPCSEC_GSS messages.[
│                       │       │                   m 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-772 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [21]: https://access.redhat.com/security/cve/CVE-2026-112315 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [60]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [80]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [81]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [82]: https://linux.oracle.com/cve/CVE-2026-112315.html 
│                       │       │                  ├ [83]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [84]: https://nvd.nist.gov/vuln/detail/CVE-2026-112315 
│                       │       │                  ├ [85]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [86]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ╰ [87]: https://www.cve.org/CVERecord?id=CVE-2026-112315 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:40.077Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:22.247Z 
│                       ├ [7]   ╭ VulnerabilityID : CVE-2026-112316 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112316 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:b77dfcdaef4a4c836b89989414943166d744eecec179bbe6b469
│                       │       │                   d53b38acf428 
│                       │       ├ Title           : krb5: MIT krb5 kadmind authenticated memory leak DoS in
│                       │       │                   xdr_krb5_tl_data() decode failure 
│                       │       ├ Description     : xdr_krb5_tl_data() in lib/kadm5/kadm_rpc_xdr.c in MIT
│                       │       │                   Kerberos 5 (aka krb5) does not free partially decoded data
│                       │       │                   on failure, which allows remote authenticated users to
│                       │       │                   cause a denial of service (memory leak in kadmind) via
│                       │       │                   crafted RPC requests that trigger a decode failure. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-772 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 6.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [21]: https://access.redhat.com/security/cve/CVE-2026-112316 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [60]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [80]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [81]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [82]: https://linux.oracle.com/cve/CVE-2026-112316.html 
│                       │       │                  ├ [83]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [84]: https://nvd.nist.gov/vuln/detail/CVE-2026-112316 
│                       │       │                  ├ [85]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [86]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ╰ [87]: https://www.cve.org/CVERecord?id=CVE-2026-112316 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:40.243Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:22.773Z 
│                       ├ [8]   ╭ VulnerabilityID : CVE-2026-112317 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112317 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:8db23cd86aff5715b5cbadcbe427e83a5cb4c5064bc5a46c348b
│                       │       │                   c297b76436a4 
│                       │       ├ Title           : krb5: MIT krb5 KDC unauthenticated memory leak DoS in KDB
│                       │       │                   keytab key decryption error path 
│                       │       ├ Description     : krb5_ktkdb_get_entry() in lib/kdb/keytab.c in MIT Kerberos
│                       │       │                   5 (aka krb5) 1.2.8 and later does not free decrypted key
│                       │       │                   material when a post-decryption check fails, which allows
│                       │       │                   remote attackers to cause a denial of service (memory leak
│                       │       │                   in the KDC or kadmind) via requests that repeatedly trigger
│                       │       │                    key decryption failures. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-772 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [21]: https://access.redhat.com/security/cve/CVE-2026-112317 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [60]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [80]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [81]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [82]: https://linux.oracle.com/cve/CVE-2026-112317.html 
│                       │       │                  ├ [83]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [84]: https://nvd.nist.gov/vuln/detail/CVE-2026-112317 
│                       │       │                  ├ [85]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [86]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ╰ [87]: https://www.cve.org/CVERecord?id=CVE-2026-112317 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:40.407Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:23.12Z 
│                       ├ [9]   ╭ VulnerabilityID : CVE-2026-112318 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112318 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:d0ae206509caf939cc876f682a451158828665068e6a6f1868ab
│                       │       │                   c863828f55de 
│                       │       ├ Title           : krb5: MIT krb5 kadmind authenticated DoS exploiting
│                       │       │                   dereference of null policy name pointers 
│                       │       ├ Description     : The policy RPC stubs in kadmin/server/server_stubs.c in MIT
│                       │       │                    Kerberos 5 (aka krb5) 1.5.3 and later do not reject a NULL
│                       │       │                    policy name decoded by xdr_nullstring(), which allows
│                       │       │                   remote authenticated users to cause a denial of service
│                       │       │                   (kadmind crash via NULL pointer dereference) by sending a
│                       │       │                   policy request with an empty policy name that reaches
│                       │       │                   authorization checks or logging code. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 6.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [21]: https://access.redhat.com/security/cve/CVE-2026-112318 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [60]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [80]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [81]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [82]: https://linux.oracle.com/cve/CVE-2026-112318.html 
│                       │       │                  ├ [83]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [84]: https://nvd.nist.gov/vuln/detail/CVE-2026-112318 
│                       │       │                  ├ [85]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [86]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ╰ [87]: https://www.cve.org/CVERecord?id=CVE-2026-112318 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:40.56Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:23.473Z 
│                       ├ [10]  ╭ VulnerabilityID : CVE-2026-112319 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112319 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:18e13f3be2de6aed1a911f7524ca8e3163950b99bed9463e5c56
│                       │       │                   587afc05bb60 
│                       │       ├ Title           : krb5: MIT krb5 kadmind authenticated memory exhaustion DoS
│                       │       │                   via unbounded RPC XDR allocation 
│                       │       ├ Description     : The GSS-RPC layer in MIT Kerberos 5 (aka krb5) does not
│                       │       │                   enforce size limits on XDR-decoded data, which allows
│                       │       │                   remote authenticated users to cause a denial of service
│                       │       │                   (memory exhaustion or excessive CPU consumption in kadmind)
│                       │       │                    via crafted RPC requests that trigger unbounded memory
│                       │       │                   allocations during XDR decoding. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-770 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 6.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [21]: https://access.redhat.com/security/cve/CVE-2026-112319 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [60]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [80]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [81]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [82]: https://linux.oracle.com/cve/CVE-2026-112319.html 
│                       │       │                  ├ [83]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [84]: https://nvd.nist.gov/vuln/detail/CVE-2026-112319 
│                       │       │                  ├ [85]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [86]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ╰ [87]: https://www.cve.org/CVERecord?id=CVE-2026-112319 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:40.727Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:24.773Z 
│                       ├ [11]  ╭ VulnerabilityID : CVE-2026-112320 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112320 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:08e466cdaf9f532293b640d9b6367f4f0b77beae8ae48afa1dd3
│                       │       │                   4eeaca9b13b2 
│                       │       ├ Title           : krb5: MIT krb5 kadmind unauthenticated memory leak DoS via
│                       │       │                   GSS-RPC auth flavor switching 
│                       │       ├ Description     : The GSS-RPC transport layer in MIT Kerberos 5 (aka krb5)
│                       │       │                   1.4 and later does not release the previous authentication
│                       │       │                   context when a client switches from an RPCSEC_GSS or
│                       │       │                   AUTH_GSSAPI flavor to a non-GSS flavor on the same TCP
│                       │       │                   connection. This allows remote attackers to cause a denial
│                       │       │                   of service (memory exhaustion in kadmind) by repeatedly
│                       │       │                   establishing and abandoning GSS authentication contexts. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-772 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [21]: https://access.redhat.com/security/cve/CVE-2026-112320 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [60]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [80]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [81]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [82]: https://linux.oracle.com/cve/CVE-2026-112320.html 
│                       │       │                  ├ [83]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [84]: https://nvd.nist.gov/vuln/detail/CVE-2026-112320 
│                       │       │                  ├ [85]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [86]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ╰ [87]: https://www.cve.org/CVERecord?id=CVE-2026-112320 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:40.887Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:25.45Z 
│                       ├ [12]  ╭ VulnerabilityID : CVE-2026-112321 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112321 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:aff6224c0437e51cde0de2d0ddf294025be95be3547b34a2fefb
│                       │       │                   aedc9a07e366 
│                       │       ├ Title           : krb5: MIT krb5 kadmind unauthenticated memory leak DoS via
│                       │       │                   AUTH_GSSAPI_INIT error paths 
│                       │       ├ Description     : The AUTH_GSSAPI handler in lib/rpc/svc_auth_gssapi.c in MIT
│                       │       │                    Kerberos 5 (aka krb5) does not free decoded arguments on
│                       │       │                   certain error paths, which allows remote attackers to cause
│                       │       │                    a denial of service (memory exhaustion in kadmind) via
│                       │       │                   crafted AUTH_GSSAPI_INIT requests that trigger
│                       │       │                   authentication failures. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-772 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : github.com/krb5/krb5/commit/89ea06778fe893a8fdad483f
│                       │       │                  │       7716fe8309521603 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [21]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [22]: https://access.redhat.com/security/cve/CVE-2026-112321 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [60]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [61]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [80]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [81]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [82]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [83]: https://linux.oracle.com/cve/CVE-2026-112321.html 
│                       │       │                  ├ [84]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [85]: https://nvd.nist.gov/vuln/detail/CVE-2026-112321 
│                       │       │                  ├ [86]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [87]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ├ [88]: https://www.cve.org/CVERecord?id=CVE-2026-112321 
│                       │       │                  ╰ [89]: security-tracker.debian.org/tracker/cve-2026-112321 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:41.05Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:25.773Z 
│                       ├ [13]  ╭ VulnerabilityID : CVE-2026-112322 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112322 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:a901d7f3b6f725c62687459e2d9a8b03c4e1ef9b9e8e1da31584
│                       │       │                   348042c2aa6b 
│                       │       ├ Title           : krb5: MIT krb5 kadmind unauthenticated CPU DoS via
│                       │       │                   AUTH_GSSAPI client states cleanup 
│                       │       ├ Description     : clean_client() in lib/rpc/svc_auth_gssapi.c in MIT Kerberos
│                       │       │                    5 (aka krb5) restarts its scan from the head of the client
│                       │       │                    list after each removal, resulting in quadratic CPU cost.
│                       │       │                   Remote attackers can cause a denial of service (CPU
│                       │       │                   consumption in kadmind) by accumulating a large number of
│                       │       │                   AUTH_GSSAPI client entries. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-770 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [2] : github.com/krb5/krb5/commit/8aab893c6eb17125e1518f99
│                       │       │                  │       26bc3593cf19303c 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [21]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [22]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [23]: https://access.redhat.com/security/cve/CVE-2026-112322 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [60]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [61]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [62]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [80]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [81]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [82]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [83]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [84]: https://linux.oracle.com/cve/CVE-2026-112322.html 
│                       │       │                  ├ [85]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [86]: https://nvd.nist.gov/vuln/detail/CVE-2026-112322 
│                       │       │                  ├ [87]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [88]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ├ [89]: https://www.cve.org/CVERecord?id=CVE-2026-112322 
│                       │       │                  ╰ [90]: security-tracker.debian.org/tracker/cve-2026-112322 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:41.207Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:26.87Z 
│                       ├ [14]  ╭ VulnerabilityID : CVE-2026-112323 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112323 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:af84a74ca7a89ce83b4e963590335e5d4ff539c7e9450d712ce1
│                       │       │                   2ff9f1497ca7 
│                       │       ├ Title           : krb5: MIT krb5 kadmind unauthenticated memory exhaustion
│                       │       │                   via failed AUTH_GSSAPI_INIT requests 
│                       │       ├ Description     : The AUTH_GSSAPI handler in lib/rpc/svc_auth_gssapi.c in MIT
│                       │       │                    Kerberos 5 (aka krb5) 1.5.2 and later allows remote
│                       │       │                   attackers to cause a denial of service (memory exhaustion
│                       │       │                   in kadmind) by sending repeated failed AUTH_GSSAPI_INIT
│                       │       │                   requests. Each failed request allocates client state that
│                       │       │                   is only freed after a 15-minute expiration timeout,
│                       │       │                   allowing an attacker to accumulate memory faster than it is
│                       │       │                    reclaimed. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-772 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [2] : github.com/krb5/krb5/commit/8aab893c6eb17125e1518f99
│                       │       │                  │       26bc3593cf19303c 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [21]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [22]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [23]: https://access.redhat.com/security/cve/CVE-2026-112323 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [60]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [61]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [62]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [80]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [81]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [82]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [83]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [84]: https://linux.oracle.com/cve/CVE-2026-112323.html 
│                       │       │                  ├ [85]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [86]: https://nvd.nist.gov/vuln/detail/CVE-2026-112323 
│                       │       │                  ├ [87]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [88]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ├ [89]: https://www.cve.org/CVERecord?id=CVE-2026-112323 
│                       │       │                  ╰ [90]: security-tracker.debian.org/tracker/cve-2026-112323 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:41.36Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:27.483Z 
│                       ├ [15]  ╭ VulnerabilityID : CVE-2026-118380 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-118380 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:4266389ea61c147475d605a7738924251b339013674c01557260
│                       │       │                   989defc5244a 
│                       │       ├ Title           : krb5: kadmind: request alteration and protected information
│                       │       │                    disclosure 
│                       │       ├ Description     : In MIT krb5 release 1.4 and later, an active network
│                       │       │                   attacker can alter the arguments sent by a legitimate
│                       │       │                   client to RPC services protected by RPCSEC_GSS, or cause
│                       │       │                   return values to be sent in plain text. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           H/A:N 
│                       │       │                           ╰ V3Score : 7.4 
│                       │       ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │                          ├ [1] : https://access.redhat.com/security/cve/CVE-2026-118380 
│                       │                          ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                          ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                          ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                          ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                          ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                          ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                          ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                          ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                          ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                          ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                          ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                          ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                          ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                          ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                          ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                          ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                          ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                          ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                          ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                          ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                          ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                          ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                          ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                          ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                          ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                          ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                          ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                          ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                          ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                          ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                          ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                          ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                          ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                          ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                          ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                          ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                          ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                          ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                          ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                          ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107364 
│                       │                          ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107708 
│                       │                          ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107778 
│                       │                          ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107884 
│                       │                          ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-111423 
│                       │                          ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112314 
│                       │                          ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112315 
│                       │                          ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112316 
│                       │                          ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112317 
│                       │                          ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112318 
│                       │                          ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112319 
│                       │                          ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112320 
│                       │                          ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112321 
│                       │                          ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112322 
│                       │                          ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112323 
│                       │                          ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-118380 
│                       │                          ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-119079 
│                       │                          ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71199 
│                       │                          ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71200 
│                       │                          ├ [60]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │                          ├ [61]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │                          ├ [62]: https://linux.oracle.com/cve/CVE-2026-118380.html 
│                       │                          ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                          ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/
│                       │                          │       2026q4/000212.html 
│                       │                          ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-118380 
│                       │                          ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                          ├ [67]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │                          ╰ [68]: https://www.cve.org/CVERecord?id=CVE-2026-118380 
│                       ├ [16]  ╭ VulnerabilityID : CVE-2026-119079 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119079 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:7569daaefa20cf51d7581f51e010a574fc95e874b1c369abdc01
│                       │       │                   3ddf92167c0b 
│                       │       ├ Title           : krb5: MIT krb5 KDC unauthenticated CPU DoS via quadratic
│                       │       │                   ASN.1 SEQUENCE OF decoding 
│                       │       ├ Description     : decode_sequence_of() in lib/krb5/asn.1/asn1_encode.c in MIT
│                       │       │                    Kerberos 5 (aka krb5) 1.11 and later grows the decoded
│                       │       │                   element array one entry at a time, which allows remote
│                       │       │                   attackers to cause a denial of service (CPU consumption in
│                       │       │                   the KDC) by sending an unauthenticated AS-REQ or TGS-REQ
│                       │       │                   with a large number of elements in a SEQUENCE OF field over
│                       │       │                    TCP. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-408 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [2] : github.com/krb5/krb5/commit/782e5ac4fb1496a79de0b87e
│                       │       │                  │       1fc485f897e97d6d 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [21]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [22]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [23]: https://access.redhat.com/security/cve/CVE-2026-119079 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [60]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [61]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [62]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [80]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [81]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [82]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [83]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [84]: https://linux.oracle.com/cve/CVE-2026-119079.html 
│                       │       │                  ├ [85]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [86]: https://nvd.nist.gov/vuln/detail/CVE-2026-119079 
│                       │       │                  ├ [87]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [88]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ├ [89]: https://www.cve.org/CVERecord?id=CVE-2026-119079 
│                       │       │                  ╰ [90]: security-tracker.debian.org/tracker/cve-2026-119079 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:43.023Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T05:19:28.183Z 
│                       ├ [17]  ╭ VulnerabilityID : CVE-2026-40355 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40355 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:de7268ebee453223cd9dfbdf24dd7b84dae31598bef741be06b6
│                       │       │                   9d3df45d8010 
│                       │       ├ Title           : krb5: MIT Kerberos 5: Denial of Service via NULL pointer
│                       │       │                   dereference in NegoEx mechanism 
│                       │       ├ Description     : In MIT Kerberos 5 (aka krb5) before 1.22.3, there is a NULL
│                       │       │                    pointer dereference if an application calls
│                       │       │                   gss_accept_sec_context() on a system with a NegoEx
│                       │       │                   mechanism registered in /etc/gss/mech. An unauthenticated
│                       │       │                   remote attacker can trigger this, causing the process to
│                       │       │                   terminate in parse_nego_message. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:19145 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-40355 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2463368 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2463370 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2463368 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2463370 
│                       │       │                  ├ [6] : https://cems.fun/2026/04/27/krb5-two-unauthenticated
│                       │       │                  │       -network-vulnerabilities.html 
│                       │       │                  ├ [7] : https://cert-portal.siemens.com/productcert/html/ssa
│                       │       │                  │       -019113.html 
│                       │       │                  ├ [8] : https://cert-portal.siemens.com/productcert/html/ssa
│                       │       │                  │       -082556.html 
│                       │       │                  ├ [9] : https://cert-portal.siemens.com/productcert/html/ssa
│                       │       │                  │       -457936.html 
│                       │       │                  ├ [10]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [11]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-40355 
│                       │       │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-40356 
│                       │       │                  ├ [13]: https://errata.almalinux.org/10/ALSA-2026-19145.html 
│                       │       │                  ├ [14]: https://errata.rockylinux.org/RLSA-2026:19145 
│                       │       │                  ├ [15]: https://github.com/advisories/GHSA-8qgv-wm66-hrmc 
│                       │       │                  ├ [16]: https://github.com/krb5/krb5/commit/2e75f0d9362fb979
│                       │       │                  │       f5fc92829431a590a130929f 
│                       │       │                  ├ [17]: https://linux.oracle.com/cve/CVE-2026-40355.html 
│                       │       │                  ├ [18]: https://linux.oracle.com/errata/ELSA-2026-97456.html 
│                       │       │                  ├ [19]: https://nvd.nist.gov/vuln/detail/CVE-2026-40355 
│                       │       │                  ├ [20]: https://ubuntu.com/security/notices/USN-8585-1 
│                       │       │                  ├ [21]: https://web.mit.edu/kerberos/advisories 
│                       │       │                  ├ [22]: https://web.mit.edu/kerberos/advisories/ 
│                       │       │                  ╰ [23]: https://www.cve.org/CVERecord?id=CVE-2026-40355 
│                       │       ├ PublishedDate   : 2026-04-28T06:16:03.663Z 
│                       │       ╰ LastModifiedDate: 2026-11-10T13:19:06.667Z 
│                       ├ [18]  ╭ VulnerabilityID : CVE-2026-40356 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40356 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:c046ddceabbd31fa8825910395ed3a7017734abfcb409cc4530b
│                       │       │                   c6adb6565755 
│                       │       ├ Title           : krb5: MIT Kerberos 5 (krb5): Denial of Service via integer
│                       │       │                   underflow and out-of-bounds read 
│                       │       ├ Description     : In MIT Kerberos 5 (aka krb5) before 1.22.3, there is an
│                       │       │                   integer underflow and resultant out-of-bounds read if an
│                       │       │                   application calls gss_accept_sec_context() on a system with
│                       │       │                    a NegoEx mechanism registered in /etc/gss/mech. An
│                       │       │                   unauthenticated remote attacker can trigger this, possibly
│                       │       │                   causing the process to terminate in parse_message. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-191 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:19145 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-40356 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2463368 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2463370 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2463368 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2463370 
│                       │       │                  ├ [6] : https://cems.fun/2026/04/27/krb5-two-unauthenticated
│                       │       │                  │       -network-vulnerabilities.html 
│                       │       │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-40355 
│                       │       │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-40356 
│                       │       │                  ├ [10]: https://errata.almalinux.org/10/ALSA-2026-19145.html 
│                       │       │                  ├ [11]: https://errata.rockylinux.org/RLSA-2026:19145 
│                       │       │                  ├ [12]: https://github.com/advisories/GHSA-f7p3-6rhj-p7jv 
│                       │       │                  ├ [13]: https://github.com/krb5/krb5/commit/2e75f0d9362fb979
│                       │       │                  │       f5fc92829431a590a130929f 
│                       │       │                  ├ [14]: https://linux.oracle.com/cve/CVE-2026-40356.html 
│                       │       │                  ├ [15]: https://linux.oracle.com/errata/ELSA-2026-97456.html 
│                       │       │                  ├ [16]: https://nvd.nist.gov/vuln/detail/CVE-2026-40356 
│                       │       │                  ├ [17]: https://ubuntu.com/security/notices/USN-8585-1 
│                       │       │                  ├ [18]: https://web.mit.edu/kerberos/advisories 
│                       │       │                  ├ [19]: https://web.mit.edu/kerberos/advisories/ 
│                       │       │                  ╰ [20]: https://www.cve.org/CVERecord?id=CVE-2026-40356 
│                       │       ├ PublishedDate   : 2026-04-28T07:16:03.197Z 
│                       │       ╰ LastModifiedDate: 2026-10-26T22:10:00.163Z 
│                       ├ [19]  ╭ VulnerabilityID : CVE-2026-71199 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-71199 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:9b28d69be1dbda7fa4f8326379c2fb79584d115528968da130a8
│                       │       │                   1255a6743d62 
│                       │       ├ Title           : krb5: Alteration of authentication indicators in CAMMAC
│                       │       │                   container 
│                       │       ├ Description     : In MIT krb5 release 1.14 and later (since authentication
│                       │       │                   indicator support was added), an authenticated attacker can
│                       │       │                    bypass authentication indicator requirements using an
│                       │       │                   unkeyed checksum in the CAMMAC authdata container. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                           │           H/A:N 
│                       │       │                           ╰ V3Score : 8.1 
│                       │       ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │                          ├ [1] : https://access.redhat.com/security/cve/CVE-2026-71199 
│                       │                          ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                          ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                          ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                          ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                          ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                          ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                          ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                          ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                          ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                          ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                          ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                          ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                          ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                          ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                          ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                          ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                          ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                          ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                          ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                          ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                          ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                          ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                          ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                          ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                          ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                          ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                          ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                          ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                          ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                          ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                          ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                          ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                          ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                          ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                          ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                          ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                          ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                          ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                          ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                          ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107364 
│                       │                          ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107708 
│                       │                          ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107778 
│                       │                          ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107884 
│                       │                          ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-111423 
│                       │                          ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112314 
│                       │                          ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112315 
│                       │                          ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112316 
│                       │                          ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112317 
│                       │                          ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112318 
│                       │                          ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112319 
│                       │                          ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112320 
│                       │                          ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112321 
│                       │                          ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112322 
│                       │                          ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112323 
│                       │                          ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-118380 
│                       │                          ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-119079 
│                       │                          ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71199 
│                       │                          ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71200 
│                       │                          ├ [60]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │                          ├ [61]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │                          ├ [62]: https://linux.oracle.com/cve/CVE-2026-71199.html 
│                       │                          ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                          ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/
│                       │                          │       2026q4/000212.html 
│                       │                          ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-71199 
│                       │                          ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                          ├ [67]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │                          ╰ [68]: https://www.cve.org/CVERecord?id=CVE-2026-71199 
│                       ├ [20]  ╭ VulnerabilityID : CVE-2026-71200 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-71200 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:14f8dd4d8bd91873e12f17db394971775e979fe896162da5e695
│                       │       │                   38320ae98fba 
│                       │       ├ Title           : krb5: Unauthenticated KDC NULL pointer dereference KDC DoS
│                       │       │                   via crafted PKINIT pre-auth request 
│                       │       ├ Description     : If a KDC is configured to allow PKINIT authentication, an
│                       │       │                   unauthenticated attacker can trigger a null pointer
│                       │       │                   dereference, causing the process to terminate. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │                          ├ [1] : https://access.redhat.com/security/cve/CVE-2026-71200 
│                       │                          ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                          ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                          ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                          ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                          ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                          ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                          ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                          ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                          ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                          ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                          ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                          ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                          ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                          ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                          ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                          ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                          ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                          ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                          ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                          ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                          ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                          ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                          ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                          ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                          ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                          ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                          ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                          ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                          ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                          ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                          ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                          ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                          ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                          ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                          ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                          ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                          ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                          ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                          ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                          ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107364 
│                       │                          ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107708 
│                       │                          ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107778 
│                       │                          ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107884 
│                       │                          ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-111423 
│                       │                          ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112314 
│                       │                          ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112315 
│                       │                          ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112316 
│                       │                          ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112317 
│                       │                          ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112318 
│                       │                          ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112319 
│                       │                          ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112320 
│                       │                          ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112321 
│                       │                          ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112322 
│                       │                          ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112323 
│                       │                          ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-118380 
│                       │                          ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-119079 
│                       │                          ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71199 
│                       │                          ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71200 
│                       │                          ├ [60]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │                          ├ [61]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │                          ├ [62]: https://linux.oracle.com/cve/CVE-2026-71200.html 
│                       │                          ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                          ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/
│                       │                          │       2026q4/000212.html 
│                       │                          ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-71200 
│                       │                          ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                          ├ [67]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │                          ╰ [68]: https://www.cve.org/CVERecord?id=CVE-2026-71200 
│                       ├ [21]  ╭ VulnerabilityID : CVE-2026-107708 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107708 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:5bbdc7a2e8d2792ec5387e301c71ae3e6d430eb6285ca9420a3f
│                       │       │                   6c713eb263b7 
│                       │       ├ Title           : krb5: krb5: Denial of Service via malformed PAC in
│                       │       │                   S4U2Proxy requests 
│                       │       ├ Description     : MIT krb5 through 1.22.2 contains a NULL pointer dereference
│                       │       │                    vulnerability in the KDC's get_pac_princ_with_realm() that
│                       │       │                    returns success while leaving the client principal NULL on
│                       │       │                    malformed names. A malicious or compromised cross-realm
│                       │       │                   trusted KDC can send an S4U2Proxy request with a PAC
│                       │       │                   carrying a malformed client name to crash krb5kdc and deny
│                       │       │                   authentication. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 4.9 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107708 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [60]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [61]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [62]: https://github.com/krb5/krb5 
│                       │       │                  ├ [63]: https://github.com/krb5/krb5/blob/krb5-1.22.2-final/
│                       │       │                  │       src/kdc/kdc_util.c#L639-L676 
│                       │       │                  ├ [64]: https://github.com/krb5/krb5/commit/a88a18cafa1040a0
│                       │       │                  │       c4f9c8d08288fc98831ec86d 
│                       │       │                  ├ [65]: https://github.com/krb5/krb5/commit/f6e2c397ceda6467
│                       │       │                  │       ebbaab8ed66d4895c9f1d6a7 
│                       │       │                  ├ [66]: https://github.com/krb5/krb5/pull/1510 
│                       │       │                  ├ [67]: https://linux.oracle.com/cve/CVE-2026-107708.html 
│                       │       │                  ├ [68]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [69]: https://nvd.nist.gov/vuln/detail/CVE-2026-107708 
│                       │       │                  ├ [70]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [71]: https://www.cve.org/CVERecord?id=CVE-2026-107708 
│                       │       │                  ╰ [72]: https://www.vulncheck.com/advisories/mit-krb5-throug
│                       │       │                          h-1.22.2-kdc-null-pointer-dereference-via-s4u2proxy-
│                       │       │                          pac 
│                       │       ├ PublishedDate   : 2026-10-08T21:17:52.223Z 
│                       │       ╰ LastModifiedDate: 2026-10-14T02:16:57.58Z 
│                       ├ [22]  ╭ VulnerabilityID : CVE-2026-107778 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107778 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:6dd5cc1e9db291cd2231a7c39a54f418d4a3691048f3dc3feb60
│                       │       │                   a0a8dbf897c7 
│                       │       ├ Title           : krb5: krb5: Denial of Service via crafted forwarded
│                       │       │                   credentials 
│                       │       ├ Description     : MIT Kerberos 5 (krb5) through 1.22.2 contains a NULL
│                       │       │                   pointer dereference in make_cred_list() in rd_cred.c that
│                       │       │                   allows authenticated Kerberos clients to crash services by
│                       │       │                   sending mismatched KRB-CRED arrays. Attackers can send
│                       │       │                   forwarded credentials with more tickets than ticket_info
│                       │       │                   entries through gss_accept_sec_context() to crash GSS-API
│                       │       │                   acceptor services, causing denial of service. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 6.5 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107778 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [60]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [61]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [62]: https://github.com/krb5/krb5 
│                       │       │                  ├ [63]: https://github.com/krb5/krb5/blob/krb5-1.22.2-final/
│                       │       │                  │       src/lib/krb5/krb/rd_cred.c#L77-L112 
│                       │       │                  ├ [64]: https://github.com/krb5/krb5/commit/48afa9abb89ab217
│                       │       │                  │       6bb20624d87d010b9984fc08 
│                       │       │                  ├ [65]: https://github.com/krb5/krb5/commit/62196e2b269159a5
│                       │       │                  │       465f5b8d0ed7cf6f29c3282a 
│                       │       │                  ├ [66]: https://github.com/krb5/krb5/pull/1511 
│                       │       │                  ├ [67]: https://linux.oracle.com/cve/CVE-2026-107778.html 
│                       │       │                  ├ [68]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [69]: https://nvd.nist.gov/vuln/detail/CVE-2026-107778 
│                       │       │                  ├ [70]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [71]: https://www.cve.org/CVERecord?id=CVE-2026-107778 
│                       │       │                  ╰ [72]: https://www.vulncheck.com/advisories/mit-krb5-throug
│                       │       │                          h-1.22.2-null-pointer-dereference-via-krb5-rd-cred[
│                       │       │                          m 
│                       │       ├ PublishedDate   : 2026-10-08T21:17:52.63Z 
│                       │       ╰ LastModifiedDate: 2026-10-09T12:17:09.41Z 
│                       ├ [23]  ╭ VulnerabilityID : CVE-2026-107884 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107884 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:5782a012177a61add1e9962c7d0b9c2bb5433f7143b8872d331b
│                       │       │                   215ce7cfacd3 
│                       │       ├ Title           : krb5: Unauthorized key reset of protected principal via
│                       │       │                   kpasswd 
│                       │       ├ Description     : In MIT krb5 release 1.15 and later, a client with kadmin
│                       │       │                   administrative privileges can bypass the lockdown_keys
│                       │       │                   attribute by using the password change protocol instead of
│                       │       │                   the kadmin protocol. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:
│                       │       │                           │           H/A:L 
│                       │       │                           ╰ V3Score : 6.7 
│                       │       ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │                          ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107884 
│                       │                          ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                          ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                          ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                          ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                          ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                          ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                          ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                          ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                          ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                          ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                          ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                          ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                          ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                          ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                          ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                          ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                          ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                          ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                          ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                          ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                          ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                          ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                          ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                          ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                          ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                          ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                          ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                          ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                          ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                          ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                          ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                          ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                          ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                          ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                          ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                          ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                          ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                          ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                          ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                          ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107364 
│                       │                          ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107708 
│                       │                          ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107778 
│                       │                          ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107884 
│                       │                          ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-111423 
│                       │                          ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112314 
│                       │                          ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112315 
│                       │                          ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112316 
│                       │                          ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112317 
│                       │                          ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112318 
│                       │                          ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112319 
│                       │                          ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112320 
│                       │                          ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112321 
│                       │                          ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112322 
│                       │                          ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112323 
│                       │                          ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-118380 
│                       │                          ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-119079 
│                       │                          ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71199 
│                       │                          ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71200 
│                       │                          ├ [60]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │                          ├ [61]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │                          ├ [62]: https://linux.oracle.com/cve/CVE-2026-107884.html 
│                       │                          ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                          ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/
│                       │                          │       2026q4/000212.html 
│                       │                          ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-107884 
│                       │                          ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                          ├ [67]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │                          ╰ [68]: https://www.cve.org/CVERecord?id=CVE-2026-107884 
│                       ├ [24]  ╭ VulnerabilityID : CVE-2026-111423 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111423 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:7458c453b1c9479fb441d46c69e57e9935066784aa142f9f3118
│                       │       │                   b8d0b54acc5d 
│                       │       ├ Title           : krb5: Improper authorization via flawed PAC checksum
│                       │       │                   verification 
│                       │       ├ Description     : In MIT krb5 release 1.21 and later, server applications
│                       │       │                   will erroneously treat the PAC within a ticket as verified
│                       │       │                   when the server checksum is invalid. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:L/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 4.2 
│                       │       ╰ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:99624 
│                       │                          ├ [1] : https://access.redhat.com/security/cve/CVE-2026-111423 
│                       │                          ├ [2] : https://bugzilla.redhat.com/2478440 
│                       │                          ├ [3] : https://bugzilla.redhat.com/2478445 
│                       │                          ├ [4] : https://bugzilla.redhat.com/2478446 
│                       │                          ├ [5] : https://bugzilla.redhat.com/2478447 
│                       │                          ├ [6] : https://bugzilla.redhat.com/2478448 
│                       │                          ├ [7] : https://bugzilla.redhat.com/2478449 
│                       │                          ├ [8] : https://bugzilla.redhat.com/2478672 
│                       │                          ├ [9] : https://bugzilla.redhat.com/2478684 
│                       │                          ├ [10]: https://bugzilla.redhat.com/2478792 
│                       │                          ├ [11]: https://bugzilla.redhat.com/2479209 
│                       │                          ├ [12]: https://bugzilla.redhat.com/2479231 
│                       │                          ├ [13]: https://bugzilla.redhat.com/2479331 
│                       │                          ├ [14]: https://bugzilla.redhat.com/2479394 
│                       │                          ├ [15]: https://bugzilla.redhat.com/2479403 
│                       │                          ├ [16]: https://bugzilla.redhat.com/2548262 
│                       │                          ├ [17]: https://bugzilla.redhat.com/2548269 
│                       │                          ├ [18]: https://bugzilla.redhat.com/2563453 
│                       │                          ├ [19]: https://bugzilla.redhat.com/2563461 
│                       │                          ├ [20]: https://bugzilla.redhat.com/2569161 
│                       │                          ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │                          ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │                          ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │                          ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │                          ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │                          ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │                          ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │                          ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │                          ├ [29]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │                          ├ [30]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │                          ├ [31]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │                          ├ [32]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │                          ├ [33]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │                          ├ [34]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │                          ├ [35]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │                          ├ [36]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │                          ├ [37]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │                          ├ [38]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │                          ├ [39]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │                          ├ [40]: https://creativecommons.org/licenses/by/4.0/ 
│                       │                          ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107364 
│                       │                          ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107708 
│                       │                          ├ [43]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107778 
│                       │                          ├ [44]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-107884 
│                       │                          ├ [45]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-111423 
│                       │                          ├ [46]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112314 
│                       │                          ├ [47]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112315 
│                       │                          ├ [48]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112316 
│                       │                          ├ [49]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112317 
│                       │                          ├ [50]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112318 
│                       │                          ├ [51]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112319 
│                       │                          ├ [52]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112320 
│                       │                          ├ [53]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112321 
│                       │                          ├ [54]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112322 
│                       │                          ├ [55]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-112323 
│                       │                          ├ [56]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-118380 
│                       │                          ├ [57]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-119079 
│                       │                          ├ [58]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71199 
│                       │                          ├ [59]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │                          │       026-71200 
│                       │                          ├ [60]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │                          ├ [61]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │                          ├ [62]: https://linux.oracle.com/cve/CVE-2026-111423.html 
│                       │                          ├ [63]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │                          ├ [64]: https://mailman.mit.edu/pipermail/kerberos-announce/
│                       │                          │       2026q4/000212.html 
│                       │                          ├ [65]: https://nvd.nist.gov/vuln/detail/CVE-2026-111423 
│                       │                          ├ [66]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │                          ├ [67]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │                          ╰ [68]: https://www.cve.org/CVERecord?id=CVE-2026-111423 
│                       ├ [25]  ╭ VulnerabilityID : CVE-2026-112314 
│                       │       ├ PkgID           : krb5-libs@1.22.2-r1 
│                       │       ├ PkgName         : krb5-libs 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.2-r1?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : f11022d517ac3ea9 
│                       │       ├ InstalledVersion: 1.22.2-r1 
│                       │       ├ FixedVersion    : 1.22.3-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-112314 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:8425b25e8f47135aa393ea7a13d1fbf94c926bdb458d898dea83
│                       │       │                   9e8e44a75b86 
│                       │       ├ Title           : krb5: MIT krb5 GSS-RPC client memory leak on XID mismatch
│                       │       │                   retries 
│                       │       ├ Description     : clnttcp_call() in lib/rpc/clnt_tcp.c in MIT Kerberos 5 (aka
│                       │       │                    krb5) does not free the RPC reply verifier between
│                       │       │                   retries, which allows remote attackers to cause a denial of
│                       │       │                    service (memory leak in GSS-RPC client programs) by
│                       │       │                   injecting RPC replies with mismatched XIDs or by triggering
│                       │       │                    authentication retries. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-772 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0] : access.redhat.com/downloads/content/package-browser 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102947 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:104755 
│                       │       │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:104803 
│                       │       │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:109200 
│                       │       │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:109209 
│                       │       │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:109219 
│                       │       │                  ├ [7] : https://access.redhat.com/errata/RHSA-2026:109226 
│                       │       │                  ├ [8] : https://access.redhat.com/errata/RHSA-2026:109227 
│                       │       │                  ├ [9] : https://access.redhat.com/errata/RHSA-2026:109232 
│                       │       │                  ├ [10]: https://access.redhat.com/errata/RHSA-2026:109363 
│                       │       │                  ├ [11]: https://access.redhat.com/errata/RHSA-2026:109501 
│                       │       │                  ├ [12]: https://access.redhat.com/errata/RHSA-2026:109647 
│                       │       │                  ├ [13]: https://access.redhat.com/errata/RHSA-2026:110509 
│                       │       │                  ├ [14]: https://access.redhat.com/errata/RHSA-2026:110511 
│                       │       │                  ├ [15]: https://access.redhat.com/errata/RHSA-2026:111862 
│                       │       │                  ├ [16]: https://access.redhat.com/errata/RHSA-2026:97811 
│                       │       │                  ├ [17]: https://access.redhat.com/errata/RHSA-2026:99624 
│                       │       │                  ├ [18]: https://access.redhat.com/errata/RHSA-2026:99625 
│                       │       │                  ├ [19]: https://access.redhat.com/errata/RHSA-2026:99715 
│                       │       │                  ├ [20]: https://access.redhat.com/errata/RHSA-2026:99716 
│                       │       │                  ├ [21]: https://access.redhat.com/security/cve/CVE-2026-112314 
│                       │       │                  ├ [22]: https://bugzilla.redhat.com/2478440 
│                       │       │                  ├ [23]: https://bugzilla.redhat.com/2478445 
│                       │       │                  ├ [24]: https://bugzilla.redhat.com/2478446 
│                       │       │                  ├ [25]: https://bugzilla.redhat.com/2478447 
│                       │       │                  ├ [26]: https://bugzilla.redhat.com/2478448 
│                       │       │                  ├ [27]: https://bugzilla.redhat.com/2478449 
│                       │       │                  ├ [28]: https://bugzilla.redhat.com/2478672 
│                       │       │                  ├ [29]: https://bugzilla.redhat.com/2478684 
│                       │       │                  ├ [30]: https://bugzilla.redhat.com/2478792 
│                       │       │                  ├ [31]: https://bugzilla.redhat.com/2479209 
│                       │       │                  ├ [32]: https://bugzilla.redhat.com/2479231 
│                       │       │                  ├ [33]: https://bugzilla.redhat.com/2479331 
│                       │       │                  ├ [34]: https://bugzilla.redhat.com/2479394 
│                       │       │                  ├ [35]: https://bugzilla.redhat.com/2479403 
│                       │       │                  ├ [36]: https://bugzilla.redhat.com/2548262 
│                       │       │                  ├ [37]: https://bugzilla.redhat.com/2548269 
│                       │       │                  ├ [38]: https://bugzilla.redhat.com/2563453 
│                       │       │                  ├ [39]: https://bugzilla.redhat.com/2563461 
│                       │       │                  ├ [40]: https://bugzilla.redhat.com/2569161 
│                       │       │                  ├ [41]: https://bugzilla.redhat.com/show_bug.cgi?id=2478440 
│                       │       │                  ├ [42]: https://bugzilla.redhat.com/show_bug.cgi?id=2478445 
│                       │       │                  ├ [43]: https://bugzilla.redhat.com/show_bug.cgi?id=2478446 
│                       │       │                  ├ [44]: https://bugzilla.redhat.com/show_bug.cgi?id=2478447 
│                       │       │                  ├ [45]: https://bugzilla.redhat.com/show_bug.cgi?id=2478448 
│                       │       │                  ├ [46]: https://bugzilla.redhat.com/show_bug.cgi?id=2478449 
│                       │       │                  ├ [47]: https://bugzilla.redhat.com/show_bug.cgi?id=2478672 
│                       │       │                  ├ [48]: https://bugzilla.redhat.com/show_bug.cgi?id=2478684 
│                       │       │                  ├ [49]: https://bugzilla.redhat.com/show_bug.cgi?id=2478792 
│                       │       │                  ├ [50]: https://bugzilla.redhat.com/show_bug.cgi?id=2479209 
│                       │       │                  ├ [51]: https://bugzilla.redhat.com/show_bug.cgi?id=2479231 
│                       │       │                  ├ [52]: https://bugzilla.redhat.com/show_bug.cgi?id=2479331 
│                       │       │                  ├ [53]: https://bugzilla.redhat.com/show_bug.cgi?id=2479394 
│                       │       │                  ├ [54]: https://bugzilla.redhat.com/show_bug.cgi?id=2479403 
│                       │       │                  ├ [55]: https://bugzilla.redhat.com/show_bug.cgi?id=2548262 
│                       │       │                  ├ [56]: https://bugzilla.redhat.com/show_bug.cgi?id=2548269 
│                       │       │                  ├ [57]: https://bugzilla.redhat.com/show_bug.cgi?id=2563453 
│                       │       │                  ├ [58]: https://bugzilla.redhat.com/show_bug.cgi?id=2563461 
│                       │       │                  ├ [59]: https://bugzilla.redhat.com/show_bug.cgi?id=2569161 
│                       │       │                  ├ [60]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [61]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107364 
│                       │       │                  ├ [62]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107708 
│                       │       │                  ├ [63]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107778 
│                       │       │                  ├ [64]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-107884 
│                       │       │                  ├ [65]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-111423 
│                       │       │                  ├ [66]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112314 
│                       │       │                  ├ [67]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112315 
│                       │       │                  ├ [68]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112316 
│                       │       │                  ├ [69]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112317 
│                       │       │                  ├ [70]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112318 
│                       │       │                  ├ [71]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112319 
│                       │       │                  ├ [72]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112320 
│                       │       │                  ├ [73]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112321 
│                       │       │                  ├ [74]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112322 
│                       │       │                  ├ [75]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-112323 
│                       │       │                  ├ [76]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118380 
│                       │       │                  ├ [77]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-119079 
│                       │       │                  ├ [78]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71199 
│                       │       │                  ├ [79]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-71200 
│                       │       │                  ├ [80]: https://errata.almalinux.org/10/ALSA-2026-99624.html 
│                       │       │                  ├ [81]: https://errata.rockylinux.org/RLSA-2026:99624 
│                       │       │                  ├ [82]: https://linux.oracle.com/cve/CVE-2026-112314.html 
│                       │       │                  ├ [83]: https://linux.oracle.com/errata/ELSA-2026-99715.html 
│                       │       │                  ├ [84]: https://nvd.nist.gov/vuln/detail/CVE-2026-112314 
│                       │       │                  ├ [85]: https://ubuntu.com/security/notices/USN-9202-1 
│                       │       │                  ├ [86]: https://ubuntu.com/security/notices/USN-9591-1 
│                       │       │                  ╰ [87]: https://www.cve.org/CVERecord?id=CVE-2026-112314 
│                       │       ├ PublishedDate   : 2026-11-09T19:16:39.867Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T07:17:57.72Z 
│                       ├ [26]  ╭ VulnerabilityID : CVE-2026-107494 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:5a5ca7f3299cc94e1a71831e2abc0cb3a932176f02934d878e55
│                       │       │                   248eae626ad3 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC
│                       │       │                   frame queueing 
│                       │       ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │       │                    frame also for
│                       │       │                   retransmitted NEW_CONNECTION_ID frames. This allows a
│                       │       │                   remote malicious
│                       │       │                   QUIC stack to queue an unlimited number of
│                       │       │                   RETIRE_CONNECTION_ID frames.
│                       │       │                   
│                       │       │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │       │                    out-of-memory
│                       │       │                   condition causing a Denial of Service.
│                       │       │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │       │                   Throttling
│                       │       │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │       │                   complete. It
│                       │       │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │       │                   frame. The QUIC
│                       │       │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │       │                   frame for every
│                       │       │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │       │                    was no limit
│                       │       │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │       │                   This issue allows a malicious remote QUIC stack to trigger
│                       │       │                   an unbounded
│                       │       │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │       │                   condition.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS module is not affected as the QUIC implementation
│                       │       │                   is outside the
│                       │       │                   OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-770 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 3 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │       │                  │      bdbf589bfec917e47598c1b21ddd3 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │       │                  │      73109ac86ad98ce42354c60499d1d 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │       │                  │      e8f81cef0e50cbbecdfad4d377849 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33544 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [27]  ╭ VulnerabilityID : CVE-2026-124709 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:b93d16bfe672de7d773c93cabdc57be1bac511dddff613dc266e
│                       │       │                   14332ec6774a 
│                       │       ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │       │                    stream handling 
│                       │       ├ Description     : Issue summary: A QUIC server that rejects a stream opened
│                       │       │                   by the peer may
│                       │       │                   retain that stream's state for the lifetime of the
│                       │       │                   connection if the peer
│                       │       │                   resets the stream before the rejection is signalled, even
│                       │       │                   though the peer's
│                       │       │                   stream credit is returned.
│                       │       │                   
│                       │       │                   Impact summary: A remote client that completes a QUIC
│                       │       │                   handshake can repeatedly
│                       │       │                   open and reset streams, causing server memory to grow
│                       │       │                   without bound until the
│                       │       │                   process runs out of memory and every connection on it is
│                       │       │                   lost. This is a
│                       │       │                   Denial of Service.
│                       │       │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │       │                   Lifetime
│                       │       │                   Description: QUIC servers track each stream the peer opens.
│                       │       │                    When the incoming
│                       │       │                   stream policy rejects a stream, OpenSSL schedules a
│                       │       │                   STOP_SENDING frame, marks
│                       │       │                   the stream deleted and returns the peer's stream credit. A
│                       │       │                   deleted stream is
│                       │       │                   collected only once its receive part is fully drained,
│                       │       │                   which for a rejected
│                       │       │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │       │                    peer sends
│                       │       │                   RESET_STREAM first, the reset cancels the pending
│                       │       │                   STOP_SENDING, so it is never
│                       │       │                   sent or acknowledged and the stream is never collected.
│                       │       │                   The default configuration reaches this path. Once a
│                       │       │                   connection has a default
│                       │       │                   stream, meaning the application has read from or written to
│                       │       │                    the connection as
│                       │       │                   the tutorial server does, the effective incoming stream
│                       │       │                   policy rejects streams
│                       │       │                   the application does not accept. Applications that set the
│                       │       │                   REJECT policy
│                       │       │                   explicitly are affected too.
│                       │       │                   Each retained stream costs about 300 bytes, and the peer's
│                       │       │                   stream credit
│                       │       │                   window paces how quickly they accumulate. A client that
│                       │       │                   keeps the connection
│                       │       │                   open and keeps opening and resetting streams grows server
│                       │       │                   memory without
│                       │       │                   bound. The severity is Low because growth is slow, needs a
│                       │       │                   long-lived
│                       │       │                   connection, and causes no memory corruption or disclosure.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-401 
│                       │       ├ VendorSeverity   ╭ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 3 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │       │                  │      f158fbb13bfbd572a33dbdbf290d2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/ead311df103
│                       │       │                  │      7e7994a6d86c7e862d71ad59c52c7 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │       │                  │      046741479482c51cec815839e1b05 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │       ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [28]  ╭ VulnerabilityID : CVE-2026-107496 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:804f35e8bd02c51df31609edb6b2d8112f13ca5fdee11a7c5e1d
│                       │       │                   7c7ee203d2df 
│                       │       ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │       │                   certificate in CMS encryption 
│                       │       ├ Description     : Issue summary: Encrypting a CMS message to an EC
│                       │       │                   certificate whose group order
│                       │       │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │       │                   indefinitely.
│                       │       │                   
│                       │       │                   Impact summary: An attacker able to supply the recipient
│                       │       │                   certificate to an
│                       │       │                   application performing CMS encryption can cause that
│                       │       │                   application to loop
│                       │       │                   indefinitely, consuming CPU and resulting in Denial of
│                       │       │                   Service.
│                       │       │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │       │                   ('Infinite Loop')
│                       │       │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │       │                   message to one or
│                       │       │                   more recipient certificates and, for an EC recipient,
│                       │       │                   generate an ephemeral
│                       │       │                   key in the recipient's group. If the certificate declares a
│                       │       │                    group order of 1,
│                       │       │                   random scalar generation can only produce zero. The key
│                       │       │                   generation routine
│                       │       │                   then retries without limit while waiting for a nonzero
│                       │       │                   private scalar, so the
│                       │       │                   call never returns.
│                       │       │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │       │                   path. An application
│                       │       │                   is exposed only if it calls CMS_encrypt() or
│                       │       │                   CMS_encrypt_ex() with a recipient
│                       │       │                   certificate whose EC parameters are attacker-controlled.
│                       │       │                   Certificates with
│                       │       │                   normal EC group orders do not trigger the loop.
│                       │       │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │       │                   default builds.
│                       │       │                   These versions are affected only when configured with the
│                       │       │                   enable-ec_explicit_curves option.
│                       │       │                   The result is a hang that consumes a CPU core until the
│                       │       │                   process is
│                       │       │                   interrupted, a Denial of Service. The severity is Low
│                       │       │                   because the attacker
│                       │       │                   must supply the recipient certificate and the application
│                       │       │                   must choose to
│                       │       │                   encrypt to it; ordinary CMS encryption to trusted
│                       │       │                   recipients is unaffected.
│                       │       │                   The fix makes EC key generation fail when the group has no
│                       │       │                   valid nonzero
│                       │       │                   private scalar, instead of retrying indefinitely.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │       │                    The FIPS provider
│                       │       │                   does not support arbitrary explicit EC domain parameters,
│                       │       │                   so an order-1 group
│                       │       │                   is rejected during key import before the vulnerable key
│                       │       │                   generation path is
│                       │       │                   reached. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-835 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │       │                  │      cdff1b116eead6747718e6e729ad2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │       │                  │      bf5a047bc1c4faef65f80f7987366 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │       │                  │      1f86d2a2782a8b693926bb67b59e7 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │       ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [29]  ╭ VulnerabilityID : CVE-2026-121482 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:01a912a0d25d1b76da5c792e949163e7020fd476d52890d55a06
│                       │       │                   e251d6c64ac8 
│                       │       ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │       │                   PKCS#7 SignedData message 
│                       │       ├ Description     : Issue summary: Verifying a maliciously crafted CMS or
│                       │       │                   PKCS#7 SignedData
│                       │       │                   message with CRL checking enabled may consume excessive CPU
│                       │       │                    time, growing with
│                       │       │                   the square of the message size.
│                       │       │                   
│                       │       │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │       │                   SignedData message
│                       │       │                   to an application that verifies it with CRL checking
│                       │       │                   enabled can occupy a CPU
│                       │       │                   core for seconds to minutes, causing Denial of Service.
│                       │       │                   Applications that
│                       │       │                   leave CRL checking disabled are not affected.
│                       │       │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │       │                   Description: With CRL checking enabled, OpenSSL compares
│                       │       │                   each CRL distribution
│                       │       │                   point of a certificate against the issuing distribution
│                       │       │                   point of every
│                       │       │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │       │                   point, the full name
│                       │       │                   is the CRL issuer name with the relative name appended.
│                       │       │                   Since the change that
│                       │       │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │       │                   full name for each
│                       │       │                   candidate CRL and frees it again.
│                       │       │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │       │                   points and the
│                       │       │                   candidate CRLs from the message, and this scoring runs
│                       │       │                   before any signature is
│                       │       │                   checked. An application is exposed only if it sets
│                       │       │                   X509_V_FLAG_CRL_CHECK on
│                       │       │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │       │                   checking is off by
│                       │       │                   default. In TLS the CRLs come from the local store, so a
│                       │       │                   peer controls only
│                       │       │                   the distribution point count.
│                       │       │                   The cost grows with the product of the distribution point
│                       │       │                   count, the CRL count
│                       │       │                   and the issuer name length, all chosen by the message
│                       │       │                   author; a few hundred
│                       │       │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │       │                   Verification still fails
│                       │       │                   as it should, with no crash, no incorrect result and no
│                       │       │                   memory growth.
│                       │       │                   Requiring CRL checking is what limits the severity.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ╭ [0]: CWE-407 
│                       │       │                  ╰ [1]: CWE-400 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │       │                  │      a17437fb75545f33e4fc56e9d41f6 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │       │                  │      1a834b370b69ab321b8ffdfac23aa 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │       │                  │      3e86f5ed94d02275f1c31cf68afb3 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33546 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [30]  ╭ VulnerabilityID : CVE-2026-84786 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:0168d0ece5af522aae18a0e4934db9161ffe7f429c2d7a47c50f
│                       │       │                   e48533e28f30 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │       │                   dereference during DANE TLSA record processing 
│                       │       ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │       │                   dereferencing a NULL
│                       │       │                   pointer when processing an unusual combination of
│                       │       │                   certificate and TLSA
│                       │       │                   records.
│                       │       │                   
│                       │       │                   Impact summary: The impact is limited to a client crash
│                       │       │                   (potential Denial
│                       │       │                   of Service).
│                       │       │                   CWE: CWE-476: NULL Pointer Dereference
│                       │       │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │       │                   records with at
│                       │       │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │       │                   the DANE-TA(2)
│                       │       │                   usage may crash by dereferencing a NULL pointer if the
│                       │       │                   server claims a trusted
│                       │       │                   CA's certificate to be its end-entity certificate and has
│                       │       │                   an unusual mix of
│                       │       │                   associated TLSA records.
│                       │       │                   DANE SMTP clients should not be affected since only the
│                       │       │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │       │                   applicable
│                       │       │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │       │                   while the Exim
│                       │       │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │       │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │       │                    is also
│                       │       │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │       │                   Only applications that support combining the DANE PKI with
│                       │       │                   a traditional PKI
│                       │       │                   are potentially affected.  A DANE-enabled browser or
│                       │       │                   similar, that uses
│                       │       │                   OpenSSL's DANE API could be affected.
│                       │       │                   FIPS impact: no
│                       │       │                   The DANE API is outside the FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │       │                  │      b8588b0d40edcc045fd633e93f0c2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │       │                  │      27330a42f5f116a4e125b13bdcfef 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │       │                  │      3be48afdaced3aeef243dc1566aab 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33634 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [31]  ╭ VulnerabilityID : CVE-2026-95691 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:7f9d17b9c090da7870610bf109f796080cbec3877f0ffc08be5c
│                       │       │                   12e22219a2cd 
│                       │       ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │       │                   CRYPTO frame processing 
│                       │       ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can
│                       │       │                   release packet storage
│                       │       │                   while the TLS record layer retains a direct pointer into
│                       │       │                   that storage causing
│                       │       │                   use after free.
│                       │       │                   
│                       │       │                   Impact summary: A malicious QUIC server can cause a
│                       │       │                   heap-use-after-free read
│                       │       │                   in the OpenSSL QUIC client. The server can also identify
│                       │       │                   one allocator-adjacent
│                       │       │                   byte through the client's protected Handshake response.
│                       │       │                   CWE: CWE-416: Use After Free
│                       │       │                   Description: During CRYPTO stream processing, a pointer
│                       │       │                   into the first frame's
│                       │       │                   memory on the stream is lent to the TLS handshake
│                       │       │                   processing. The memory
│                       │       │                   must remain stable until it is processed and released.
│                       │       │                   However the processing
│                       │       │                   of retransmitted CRYPTO frames could release the memory if
│                       │       │                   the retransmitted
│                       │       │                   frame fully overlapped the existing frame. This then causes
│                       │       │                    use-after-free read
│                       │       │                   when the TLS handshake processing continues.
│                       │       │                   The use-after-free read can lead to a Denial-of-Service of
│                       │       │                   the client
│                       │       │                   application or a minor leak of information about the heap
│                       │       │                   memory contents
│                       │       │                   that might be overwritten with other data, subsequently
│                       │       │                   allocated by
│                       │       │                   the application, to the peer.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS module is not affected as the QUIC implementation
│                       │       │                   is outside of
│                       │       │                   the OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-416 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 8.1 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 5.4 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │       │                  │      c2ddba336bb4a00be9ebabd84c2a1 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │       │                  │      989b29db5a3d7efdb4c285deaf386 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/f6244675833
│                       │       │                  │      e097c2429a40d1b206d95385bd42f 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [32]  ╭ VulnerabilityID : CVE-2026-95692 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:1eae8dc1e83366bf3d040993e89e16c3d62dbd76392159cf7cd8
│                       │       │                   0b4eafd70250 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │       │                   in AES-GCM-SIV 
│                       │       ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │       │                   expected nonce
│                       │       │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │       │                   out-of-bounds read.
│                       │       │                   Supplying a longer IV is silently truncated instead of
│                       │       │                   rejected.
│                       │       │                   
│                       │       │                   Impact summary: An application passing a caller-supplied IV
│                       │       │                    of the wrong
│                       │       │                   length may crash or read beyond its buffer. Because
│                       │       │                   trailing IV bytes are
│                       │       │                   ignored, an attacker who knows one message and tag may
│                       │       │                   forge messages under a
│                       │       │                   different IV.
│                       │       │                   CWE: CWE-125: Out-of-bounds Read
│                       │       │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │       │                   nonce into its
│                       │       │                   internal state using a copy whose length is taken from the
│                       │       │                   expected nonce size
│                       │       │                   rather than from the length the caller actually provided.
│                       │       │                   When the caller
│                       │       │                   passes a shorter IV, the copy reads past the end of the
│                       │       │                   caller's buffer;
│                       │       │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │       │                    through
│                       │       │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │       │                   caller passes a
│                       │       │                   longer IV, the implementation silently discards the
│                       │       │                   trailing bytes instead of
│                       │       │                   rejecting the length.
│                       │       │                   The truncation breaks the binding between the IV and the
│                       │       │                   computed
│                       │       │                   authentication tag. An attacker who has observed a message
│                       │       │                   and its tag under
│                       │       │                   one IV can produce a message and tag that verify under a
│                       │       │                   different IV whose
│                       │       │                   first bytes match, since the surplus bytes never influence
│                       │       │                   the computation.
│                       │       │                   The message itself is unchanged, so this is a failure of IV
│                       │       │                    commitment rather
│                       │       │                   than a classic existential forgery.
│                       │       │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │       │                   equivalent provider
│                       │       │                   cipher initialization) with an IV length other than the
│                       │       │                   standard 12 bytes for
│                       │       │                   AES-GCM-SIV are affected. The severity is limited because
│                       │       │                   the out-of-bounds
│                       │       │                   read is small and attacker-controlled only in length, and
│                       │       │                   the forgery requires
│                       │       │                   an unusual IV length choice by the application.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules are not affected by this issue, as
│                       │       │                   AES-GCM-SIV is not an
│                       │       │                   approved algorithm. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-125 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:N 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:L 
│                       │       │                           ╰ V3Score : 4.8 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │       │                  │      ef8d9dd2ef5b3e2d1c021a221b116 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/510872388f5
│                       │       │                  │      d145cf870868b3d288a23822cb776 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │       │                  │      f3be1b22fb1551bd0bfcff4f29613 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [33]  ╭ VulnerabilityID : CVE-2026-107493 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:4eca563711208c98760309318f020ed86cd105f8678f07d92856
│                       │       │                   8848855b4612 
│                       │       ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │       │                   in PEM_X509_INFO_read_bio_ex 
│                       │       ├ Description     : Issue summary: When an application passes a stack to
│                       │       │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │       │                   fails,
│                       │       │                   OpenSSL frees every entry in the stack, both the old ones
│                       │       │                   and any new
│                       │       │                   ones, but leaves them in the stack.
│                       │       │                   
│                       │       │                   Impact summary: An application that passes an existing
│                       │       │                   stack to
│                       │       │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │       │                   failed read may
│                       │       │                   use memory that was already freed. This can cause a crash
│                       │       │                   or, in
│                       │       │                   principle, memory corruption. Malformed PEM data can make
│                       │       │                   the read fail,
│                       │       │                   but only applications that pass an existing stack are
│                       │       │                   affected, and
│                       │       │                   OpenSSL itself does not do this.
│                       │       │                   CWE: CWE-416: Use After Free
│                       │       │                   Description: PEM_X509_INFO_read_bio_ex() reads
│                       │       │                   certificates, CRLs and
│                       │       │                   private keys from PEM data and adds them to a stack of
│                       │       │                   X509_INFO
│                       │       │                   structures. If the application passes a stack that is not
│                       │       │                   NULL, the
│                       │       │                   function adds the new entries to it and must leave the
│                       │       │                   entries that are
│                       │       │                   already there unchanged.
│                       │       │                   If reading fails, the function frees every entry in the
│                       │       │                   stack. This
│                       │       │                   includes the entries that were there before the call, and
│                       │       │                   the entries
│                       │       │                   added by the call. It does not remove these entries from
│                       │       │                   the stack, so
│                       │       │                   the stack keeps pointers to freed memory. The failure can
│                       │       │                   happen at any
│                       │       │                   point, even before any entry was added. A PEM item with
│                       │       │                   invalid content
│                       │       │                   is enough.  This also happens if the stack was empty:
│                       │       │                   entries added
│                       │       │                   before the failure are freed but stay in the stack.
│                       │       │                   An application that then reads or frees the stack will use
│                       │       │                   memory that
│                       │       │                   was already freed. This can crash the application or, in
│                       │       │                   principle,
│                       │       │                   corrupt memory.
│                       │       │                   Only applications that pass a stack that is not NULL are
│                       │       │                   affected.
│                       │       │                   OpenSSL itself never does this. Its own callers, including
│                       │       │                   the code that
│                       │       │                   TLS uses to load CA certificates, always pass NULL. When
│                       │       │                   the stack is
│                       │       │                   NULL, the function frees only the entries that it created
│                       │       │                   itself, which
│                       │       │                   is safe. We expect that very few applications pass an
│                       │       │                   existing stack. An
│                       │       │                   attacker can make the read fail with malformed PEM data,
│                       │       │                   but cannot make
│                       │       │                   an application pass an existing stack.
│                       │       │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │       │                   PEM_X509_INFO_read()
│                       │       │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │       │                   OpenSSL 1.1.1 and
│                       │       │                   1.0.2 have only the first two of these functions.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-416 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 3 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.7 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │       │                  │      558e1808f59d35a8d79e541c4e7d7 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │       │                  │      60755b5494a6870922b7c6cdd7dd8 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │       │                  │      d40b1bf83334e4a2ec9daf5943a3d 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │       ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [34]  ╭ VulnerabilityID : CVE-2026-120666 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:02b798cb55926688a059ffda9a70a32fdfecbc1e4a81ff786b69
│                       │       │                   69273c4470c5 
│                       │       ├ Title           : openssl: openssl: Message forgery via improper processing
│                       │       │                   of additional authenticated data in AES-SIV 
│                       │       ├ Description     : Issue summary: An application that passes additional
│                       │       │                   authenticated data to
│                       │       │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │       │                   plaintext when using
│                       │       │                   AES-SIV may have that data excluded from authentication,
│                       │       │                   while the call still
│                       │       │                   reports success.
│                       │       │                   
│                       │       │                   Impact summary: Data an application intended to
│                       │       │                   authenticate within a message
│                       │       │                   is silently left unauthenticated. An attacker can forge the
│                       │       │                    AAD in messages
│                       │       │                   sent or received by such an application.
│                       │       │                   CWE: CWE-345: Insufficient Verification of Data
│                       │       │                   Authenticity
│                       │       │                   Description: AES-SIV in the default provider is an AEAD
│                       │       │                   mode, and
│                       │       │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │       │                    fold every piece
│                       │       │                   of additional authenticated data (AAD) into the S2V state
│                       │       │                   before the tag is
│                       │       │                   computed. When an application supplies AAD after the
│                       │       │                   plaintext,
│                       │       │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │       │                   the tag has already
│                       │       │                   been computed and that state is never read again. The call
│                       │       │                   returns success and
│                       │       │                   leaves nothing on the error queue.
│                       │       │                   Only applications that use AES-SIV through the default
│                       │       │                   provider and pass AAD
│                       │       │                   in that order are exposed. The usual sequence, setting the
│                       │       │                   tag and supplying
│                       │       │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │       │                    TLS, QUIC and CMS
│                       │       │                   implementations do not use AES-SIV this way. Other AEAD
│                       │       │                   ciphers either reject
│                       │       │                   late AAD or authenticate it.
│                       │       │                   A signer that supplies AAD after the plaintext produces a
│                       │       │                   tag covering only
│                       │       │                   the AAD sent before it, so an attacker can drop the later
│                       │       │                   AAD and the message
│                       │       │                   still verifies. The severity is Low because the flaw
│                       │       │                   depends on an unusual
│                       │       │                   call order chosen by the application.
│                       │       │                   FIPS impact: no
│                       │       │                   The AES-SIV algorithms are not FIPS validated. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-345 
│                       │       ├ VendorSeverity   ╭ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed0
│                       │       │                  │      2e337ac260d45a583353edab40070 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625
│                       │       │                  │      b83643e4896115683cc12f39a8df6 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade
│                       │       │                  │      12430eb6ada25224ba04261310c41 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │       ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │       ╰ LastModifiedDate: 2026-12-07T19:17:30Z 
│                       ├ [35]  ╭ VulnerabilityID : CVE-2026-84785 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:5c3690f90f83b56fe67ec751d83913cd1984e451695454e5682e
│                       │       │                   3fdb7eb45ad1 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │       │                   out-of-order QUIC stream fragment buffering 
│                       │       ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │       │                   out-of-order STREAM fragments
│                       │       │                   while withholding the first byte of the stream may cause
│                       │       │                   OpenSSL to buffer
│                       │       │                   a large number of reassembly nodes occupying much larger
│                       │       │                   memory than
│                       │       │                   the actual data sent.
│                       │       │                   
│                       │       │                   Impact summary: A remote peer can pin large amounts of
│                       │       │                   memory on a server that
│                       │       │                   accepts incoming QUIC streams, potentially exhausting
│                       │       │                   memory and causing
│                       │       │                   Denial of Service.
│                       │       │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │       │                   Throttling
│                       │       │                   Description: QUIC receive flow control limits the highest
│                       │       │                   byte offset a peer
│                       │       │                   may reach on a stream. It does not limit how many
│                       │       │                   out-of-order fragments the
│                       │       │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │       │                   each non-adjacent
│                       │       │                   STREAM fragment and never caps the count. A peer that opens
│                       │       │                    a stream and sends
│                       │       │                   many one-byte fragments at increasing offsets, while
│                       │       │                   withholding the first
│                       │       │                   byte, makes the receiver retain one node per fragment
│                       │       │                   without delivering any
│                       │       │                   data.
│                       │       │                   Only applications that accept incoming streams are exposed.
│                       │       │                    With the default
│                       │       │                   policy, which rejects peer-initiated streams, the stream is
│                       │       │                    torn down before
│                       │       │                   state accumulates. Because the read side never advances
│                       │       │                   past the missing
│                       │       │                   prefix, the flow control window never slides and the nodes
│                       │       │                   stay pinned for the
│                       │       │                   life of the connection.
│                       │       │                   The per-stream window bounds the highest offset, so the
│                       │       │                   memory one stream can
│                       │       │                   pin is finite, but it can reach tens of megabytes and,
│                       │       │                   across many streams and
│                       │       │                   connections, drive memory pressure and Denial of Service.
│                       │       │                   The severity is
│                       │       │                   limited because the exhaustion is bounded by flow control
│                       │       │                   and requires a
│                       │       │                   non-default configuration.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-770 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 2 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 6.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │       │                  │      4665b989dc7001fc5f1f885f84194 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │       │                  │      881365881596231ea6f88e7d27c6e 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │       │                  │      6e5efffa62019ea451218c0aa79e9 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │       ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │       ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [36]  ╭ VulnerabilityID : CVE-2026-88822 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:c38f8ce9c44f942ff58e603bd874a96e23eaf378f20cab487c10
│                       │       │                   44257965ff9e 
│                       │       ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │       │                   memory in QUIC peer detection 
│                       │       ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │       │                   detection, may allow
│                       │       │                   uninitialized stack data to leak into the received address
│                       │       │                   which is then used
│                       │       │                   as the destination for outgoing packets.
│                       │       │                   
│                       │       │                   Impact summary: Applications using QUIC's automated peer
│                       │       │                   detection mechanism
│                       │       │                   may receive an invalid address, leading to connection loss
│                       │       │                   and disclosure of
│                       │       │                   uninitialized stack data to an attacker observing the
│                       │       │                   outgoing network traffic.
│                       │       │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │       │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │       │                   which, when using an
│                       │       │                   already connected socket, it will auto-detect the peer
│                       │       │                   address during the SSL
│                       │       │                   handshake.  This feature uses the getpeername() function,
│                       │       │                   passing a buffer of
│                       │       │                   sufficient length to hold any supported address family, but
│                       │       │                    passes a buffer
│                       │       │                   length that is only sized such that larger addresses, such
│                       │       │                   as IPv6, cannot be
│                       │       │                   retrieved. The getpeername() function however, still
│                       │       │                   returns the full address
│                       │       │                   length, which is accepted as the valid input buffer length,
│                       │       │                    leading to the
│                       │       │                   address buffer containing uninitialized stack data instead
│                       │       │                   of the actual peer
│                       │       │                   address. The invalid peer address is then used as
│                       │       │                   destination for the outgoing
│                       │       │                   packets which leads to a connectivity breakage and a
│                       │       │                   leakage of the
│                       │       │                   uninitialized stack data to passive network observers.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │       │                   affected by this CVE as
│                       │       │                   the affected protocol is not implemented in the FIPS
│                       │       │                   module. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-457 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 2 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:N 
│                       │       │                  │        ╰ V3Score : 6.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:
│                       │       │                           │           N/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │       │                  │      ad62d6f0329ea4779eadaa8d8fd75 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │       │                  │      401e7b777640050b5257ed2a70e88 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │       │                  │      50b95a206f1ad8cbdb986098982f3 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [37]  ╭ VulnerabilityID : CVE-2026-88823 
│                       │       ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │       ├ PkgName         : libcrypto3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distr
│                       │       │                  │       o=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 25d5de3c5beb142 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:a2c82ba6312500ea958b51ad6a95dfd323121cac6abb5c3cd0d6
│                       │       │                   7f798025e0f1 
│                       │       ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │       │                   zero-length AAD update 
│                       │       ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │       │                   zero-length Additional
│                       │       │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │       │                   supplied so far,
│                       │       │                   instead of leaving the AAD unchanged. An application that
│                       │       │                   supplies its AAD in
│                       │       │                   several fragments, one of which is empty, therefore
│                       │       │                   produces or verifies
│                       │       │                   messages whose authentication tag does not cover the AAD
│                       │       │                   supplied before
│                       │       │                   the empty fragment.
│                       │       │                   
│                       │       │                   Impact summary: Data an application intended to
│                       │       │                   authenticate alongside a
│                       │       │                   message is silently left unauthenticated. An attacker can
│                       │       │                   forge the AAD of such
│                       │       │                   a message.
│                       │       │                   CWE: CWE-325: Missing Cryptographic Step
│                       │       │                   Description: An application passing AAD in multiple chunks
│                       │       │                   of which some have
│                       │       │                   zero length will have the previous AAD chunks effectively
│                       │       │                   unauthenticated. Also,
│                       │       │                   on context re-initialisation, the AAD was not reset, which
│                       │       │                   meant that any AAD
│                       │       │                   accumulated from the previous context usage were also
│                       │       │                   included in the AAD of the
│                       │       │                   new message.
│                       │       │                   The fix makes a zero-length AAD update a no-op and clears
│                       │       │                   any accumulated AAD
│                       │       │                   whenever the context is re-initialised with a key or a
│                       │       │                   nonce.
│                       │       │                   A re-initialisation that only changes parameters keeps the
│                       │       │                   AAD.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │       │                   FIPS approved
│                       │       │                   algorithm and is implemented only in the default provider,
│                       │       │                   outside the
│                       │       │                   OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-325 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           H/A:N 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │       │                  │      8d7b9f09ad768c8e141def4aa1eb4 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │       │                  │      b5bfe00b32f8b5c74f73c5773c682 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │       │                  │      16dd7db46438040a70b0b5e5e0a90 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [38]  ╭ VulnerabilityID : CVE-2026-113351 
│                       │       ├ PkgID           : libexpat@2.9.0-r0 
│                       │       ├ PkgName         : libexpat 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : a69563bb6027d4dc 
│                       │       ├ InstalledVersion: 2.9.0-r0 
│                       │       ├ FixedVersion    : 2.10.0-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-113351 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:8dd66cc5230fd2ca2ece4b17966af2a2e30076f4c3735fd09771
│                       │       │                   48a046a15878 
│                       │       ├ Title           : expat: expat: Denial of Service via improper memory
│                       │       │                   tracking in XML_ParserReset 
│                       │       ├ Description     : libexpat 2.7.2 through 2.9.0 contains a denial of service
│                       │       │                   vulnerability because XML_ParserReset zeroes the direct
│                       │       │                   byte count but never offsets tracked heap allocations.
│                       │       │                   Attackers can submit a large XML document so later
│                       │       │                   documents on the same reset parser fail with
│                       │       │                   XML_ERROR_NO_MEMORY until it is recreated. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-909 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ azure      : 3 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector : CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                  │        │            :N/A:H 
│                       │       │                  │        ├ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │       │                  │        │            /VI:N/VA:H/SC:N/SI:N/SA:N 
│                       │       │                  │        ├ V3Score  : 7.5 
│                       │       │                  │        ╰ V40Score : 8.2 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:100681 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-113351 
│                       │       │                  ├ [2] : https://advisory.echohq.com/cve/cve-2026-113351 
│                       │       │                  ├ [3] : https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=11
│                       │       │                  │       51840 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2556110 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2562538 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2562544 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/show_bug.cgi?id=2556110 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2559312 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2562538 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2562544 
│                       │       │                  ├ [11]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-113351 
│                       │       │                  ├ [13]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115506 
│                       │       │                  ├ [14]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-117610 
│                       │       │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-118370 
│                       │       │                  ├ [16]: https://docs.bell-sw.com/security/cves/cve-2026-113351 
│                       │       │                  ├ [17]: https://errata.almalinux.org/10/ALSA-2026-100681.html 
│                       │       │                  ├ [18]: https://errata.rockylinux.org/RLSA-2026:100681 
│                       │       │                  ├ [19]: https://github.com/cveproject/cvelistv5/tree/main/cv
│                       │       │                  │       es/2026/113xxx/cve-2026-113351.json 
│                       │       │                  ├ [20]: https://github.com/libexpat/libexpat 
│                       │       │                  ├ [21]: https://github.com/libexpat/libexpat/blob/a76b1174c1
│                       │       │                  │       ea52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#
│                       │       │                  │       L1560 
│                       │       │                  ├ [22]: https://github.com/libexpat/libexpat/blob/a76b1174c1
│                       │       │                  │       ea52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#
│                       │       │                  │       L860-L884 
│                       │       │                  ├ [23]: https://github.com/libexpat/libexpat/blob/a76b1174c1
│                       │       │                  │       ea52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#
│                       │       │                  │       l1560 
│                       │       │                  ├ [24]: https://github.com/libexpat/libexpat/blob/a76b1174c1
│                       │       │                  │       ea52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.c#
│                       │       │                  │       l860-l884 
│                       │       │                  ├ [25]: https://github.com/libexpat/libexpat/pull/1431 
│                       │       │                  ├ [26]: https://linux.oracle.com/cve/CVE-2026-113351.html 
│                       │       │                  ├ [27]: https://linux.oracle.com/errata/ELSA-2026-100681.html 
│                       │       │                  ├ [28]: https://nvd.nist.gov/vuln/detail/CVE-2026-113351 
│                       │       │                  ├ [29]: https://nvd.nist.gov/vuln/detail/cve-2026-113351 
│                       │       │                  ├ [30]: https://security-tracker.debian.org/tracker/cve-2026
│                       │       │                  │       -113351 
│                       │       │                  ├ [31]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │       │                  ├ [32]: https://www.cve.org/CVERecord?id=CVE-2026-113351 
│                       │       │                  ╰ [33]: https://www.vulncheck.com/advisories/libexpat-2.7.2-
│                       │       │                          through-2.9.0-denial-of-service-via-xml-parserreset
│                       │       │                          [m 
│                       │       ├ PublishedDate   : 2026-10-20T11:17:19.363Z 
│                       │       ╰ LastModifiedDate: 2026-11-03T21:26:47.25Z 
│                       ├ [39]  ╭ VulnerabilityID : CVE-2026-115506 
│                       │       ├ PkgID           : libexpat@2.9.0-r0 
│                       │       ├ PkgName         : libexpat 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : a69563bb6027d4dc 
│                       │       ├ InstalledVersion: 2.9.0-r0 
│                       │       ├ FixedVersion    : 2.10.0-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115506 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:95c81d8fc8e07830fe7b41903ae6951ef922014663af25763eea
│                       │       │                   71a42a87359e 
│                       │       ├ Title           : expat: expat: Denial of Service via delayed entity
│                       │       │                   amplification detection 
│                       │       ├ Description     : libexpat through 2.9.0 contains a denial of service
│                       │       │                   vulnerability because billion laughs protection in
│                       │       │                   accountingDiffTolerated() in xmlparse.c detects entity
│                       │       │                   amplification too late. Attackers can supply a moderately
│                       │       │                   sized XML document with a large DTD and nested entity
│                       │       │                   expansions to consume tens of seconds of CPU per parse. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-776 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 3 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector : CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                  │        │            :N/A:H 
│                       │       │                  │        ├ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N
│                       │       │                  │        │            /VI:N/VA:H/SC:N/SI:N/SA:N 
│                       │       │                  │        ├ V3Score  : 7.5 
│                       │       │                  │        ╰ V40Score : 8.7 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:100681 
│                       │       │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:106862 
│                       │       │                  ├ [2]  : https://access.redhat.com/security/cve/CVE-2026-115
│                       │       │                  │        506 
│                       │       │                  ├ [3]  : https://bugzilla.redhat.com/2559312 
│                       │       │                  ├ [4]  : https://bugzilla.redhat.com/2562538 
│                       │       │                  ├ [5]  : https://bugzilla.redhat.com/2562544 
│                       │       │                  ├ [6]  : https://bugzilla.redhat.com/2583261 
│                       │       │                  ├ [7]  : https://bugzilla.redhat.com/2583262 
│                       │       │                  ├ [8]  : https://bugzilla.redhat.com/2583263 
│                       │       │                  ├ [9]  : https://bugzilla.redhat.com/2583264 
│                       │       │                  ├ [10] : https://bugzilla.redhat.com/2583265 
│                       │       │                  ├ [11] : https://bugzilla.redhat.com/2583268 
│                       │       │                  ├ [12] : https://bugzilla.redhat.com/2583269 
│                       │       │                  ├ [13] : https://bugzilla.redhat.com/2583272 
│                       │       │                  ├ [14] : https://bugzilla.redhat.com/2583276 
│                       │       │                  ├ [15] : https://bugzilla.redhat.com/2583278 
│                       │       │                  ├ [16] : https://bugzilla.redhat.com/2583280 
│                       │       │                  ├ [17] : https://bugzilla.redhat.com/2583281 
│                       │       │                  ├ [18] : https://bugzilla.redhat.com/2583283 
│                       │       │                  ├ [19] : https://bugzilla.redhat.com/2583284 
│                       │       │                  ├ [20] : https://bugzilla.redhat.com/2583286 
│                       │       │                  ├ [21] : https://bugzilla.redhat.com/2583287 
│                       │       │                  ├ [22] : https://bugzilla.redhat.com/2583289 
│                       │       │                  ├ [23] : https://bugzilla.redhat.com/2583290 
│                       │       │                  ├ [24] : https://bugzilla.redhat.com/2583291 
│                       │       │                  ├ [25] : https://bugzilla.redhat.com/2583292 
│                       │       │                  ├ [26] : https://bugzilla.redhat.com/2583293 
│                       │       │                  ├ [27] : https://bugzilla.redhat.com/2583294 
│                       │       │                  ├ [28] : https://bugzilla.redhat.com/2583295 
│                       │       │                  ├ [29] : https://bugzilla.redhat.com/2583297 
│                       │       │                  ├ [30] : https://bugzilla.redhat.com/2583299 
│                       │       │                  ├ [31] : https://bugzilla.redhat.com/2583301 
│                       │       │                  ├ [32] : https://bugzilla.redhat.com/2583302 
│                       │       │                  ├ [33] : https://bugzilla.redhat.com/2583304 
│                       │       │                  ├ [34] : https://bugzilla.redhat.com/2583307 
│                       │       │                  ├ [35] : https://bugzilla.redhat.com/2583309 
│                       │       │                  ├ [36] : https://bugzilla.redhat.com/2583313 
│                       │       │                  ├ [37] : https://bugzilla.redhat.com/2583314 
│                       │       │                  ├ [38] : https://bugzilla.redhat.com/2583317 
│                       │       │                  ├ [39] : https://bugzilla.redhat.com/2583319 
│                       │       │                  ├ [40] : https://bugzilla.redhat.com/2583320 
│                       │       │                  ├ [41] : https://bugzilla.redhat.com/2583322 
│                       │       │                  ├ [42] : https://bugzilla.redhat.com/2583323 
│                       │       │                  ├ [43] : https://bugzilla.redhat.com/2583324 
│                       │       │                  ├ [44] : https://bugzilla.redhat.com/2583325 
│                       │       │                  ├ [45] : https://bugzilla.redhat.com/2583326 
│                       │       │                  ├ [46] : https://bugzilla.redhat.com/2583327 
│                       │       │                  ├ [47] : https://bugzilla.redhat.com/2583329 
│                       │       │                  ├ [48] : https://bugzilla.redhat.com/2583331 
│                       │       │                  ├ [49] : https://bugzilla.redhat.com/2583332 
│                       │       │                  ├ [50] : https://bugzilla.redhat.com/2583334 
│                       │       │                  ├ [51] : https://bugzilla.redhat.com/2583335 
│                       │       │                  ├ [52] : https://bugzilla.redhat.com/2583337 
│                       │       │                  ├ [53] : https://bugzilla.redhat.com/2583338 
│                       │       │                  ├ [54] : https://bugzilla.redhat.com/2583339 
│                       │       │                  ├ [55] : https://bugzilla.redhat.com/2583340 
│                       │       │                  ├ [56] : https://bugzilla.redhat.com/2583341 
│                       │       │                  ├ [57] : https://bugzilla.redhat.com/2583342 
│                       │       │                  ├ [58] : https://bugzilla.redhat.com/2583344 
│                       │       │                  ├ [59] : https://bugzilla.redhat.com/2583345 
│                       │       │                  ├ [60] : https://bugzilla.redhat.com/2583347 
│                       │       │                  ├ [61] : https://bugzilla.redhat.com/2583348 
│                       │       │                  ├ [62] : https://bugzilla.redhat.com/2583349 
│                       │       │                  ├ [63] : https://bugzilla.redhat.com/2583351 
│                       │       │                  ├ [64] : https://bugzilla.redhat.com/2583353 
│                       │       │                  ├ [65] : https://bugzilla.redhat.com/2583354 
│                       │       │                  ├ [66] : https://bugzilla.redhat.com/2583355 
│                       │       │                  ├ [67] : https://bugzilla.redhat.com/2583356 
│                       │       │                  ├ [68] : https://bugzilla.redhat.com/2583358 
│                       │       │                  ├ [69] : https://bugzilla.redhat.com/2583359 
│                       │       │                  ├ [70] : https://bugzilla.redhat.com/2583361 
│                       │       │                  ├ [71] : https://bugzilla.redhat.com/2583362 
│                       │       │                  ├ [72] : https://bugzilla.redhat.com/2583363 
│                       │       │                  ├ [73] : https://bugzilla.redhat.com/2583364 
│                       │       │                  ├ [74] : https://bugzilla.redhat.com/2583365 
│                       │       │                  ├ [75] : https://bugzilla.redhat.com/2583366 
│                       │       │                  ├ [76] : https://bugzilla.redhat.com/2583367 
│                       │       │                  ├ [77] : https://bugzilla.redhat.com/2583368 
│                       │       │                  ├ [78] : https://bugzilla.redhat.com/2583369 
│                       │       │                  ├ [79] : https://bugzilla.redhat.com/2583370 
│                       │       │                  ├ [80] : https://bugzilla.redhat.com/2583373 
│                       │       │                  ├ [81] : https://bugzilla.redhat.com/2583460 
│                       │       │                  ├ [82] : https://bugzilla.redhat.com/2583462 
│                       │       │                  ├ [83] : https://bugzilla.redhat.com/2583463 
│                       │       │                  ├ [84] : https://bugzilla.redhat.com/2583464 
│                       │       │                  ├ [85] : https://bugzilla.redhat.com/2583465 
│                       │       │                  ├ [86] : https://bugzilla.redhat.com/2583466 
│                       │       │                  ├ [87] : https://bugzilla.redhat.com/show_bug.cgi?id=2556110 
│                       │       │                  ├ [88] : https://bugzilla.redhat.com/show_bug.cgi?id=2559312 
│                       │       │                  ├ [89] : https://bugzilla.redhat.com/show_bug.cgi?id=2562538 
│                       │       │                  ├ [90] : https://bugzilla.redhat.com/show_bug.cgi?id=2562544 
│                       │       │                  ├ [91] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-113351 
│                       │       │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-115506 
│                       │       │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-117610 
│                       │       │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-118370 
│                       │       │                  ├ [96] : https://errata.almalinux.org/10/ALSA-2026-106862.html 
│                       │       │                  ├ [97] : https://errata.rockylinux.org/RLSA-2026:100681 
│                       │       │                  ├ [98] : https://github.com/hannob/lololol 
│                       │       │                  ├ [99] : https://github.com/libexpat/libexpat 
│                       │       │                  ├ [100]: https://github.com/libexpat/libexpat/issues/1160 
│                       │       │                  ├ [101]: https://github.com/libexpat/libexpat/pull/1433 
│                       │       │                  ├ [102]: https://linux.oracle.com/cve/CVE-2026-115506.html 
│                       │       │                  ├ [103]: https://linux.oracle.com/errata/ELSA-2026-106862.html 
│                       │       │                  ├ [104]: https://nvd.nist.gov/vuln/detail/CVE-2026-115506 
│                       │       │                  ├ [105]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │       │                  ├ [106]: https://www.cve.org/CVERecord?id=CVE-2026-115506 
│                       │       │                  ╰ [107]: https://www.vulncheck.com/advisories/libexpat-throu
│                       │       │                           gh-2.9.0-denial-of-service-via-billion-laughs-detec
│                       │       │                           tion-delay 
│                       │       ├ PublishedDate   : 2026-10-22T20:17:06.62Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T18:27:06.127Z 
│                       ├ [40]  ╭ VulnerabilityID : CVE-2026-117610 
│                       │       ├ PkgID           : libexpat@2.9.0-r0 
│                       │       ├ PkgName         : libexpat 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : a69563bb6027d4dc 
│                       │       ├ InstalledVersion: 2.9.0-r0 
│                       │       ├ FixedVersion    : 2.10.0-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-117610 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:45d1861a2d24a1afb91697d758c1a21212fde659f8bdbbb8ccfb
│                       │       │                   250b71a6e086 
│                       │       ├ Title           : expat: expat: Denial of Service via NULL pointer
│                       │       │                   dereference in external entity parsing 
│                       │       ├ Description     : libexpat through 2.9.0 contains a NULL pointer dereference
│                       │       │                   vulnerability in externalEntityInitProcessor2() in
│                       │       │                   lib/xmlparse.c that mishandles the XML_TOK_NONE token from
│                       │       │                   empty input. Attackers who control stream chunking can
│                       │       │                   force an empty non-final first parse on an external entity
│                       │       │                   subparser, causing a later parse to crash the
│                       │       │                   application. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector : CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                  │        │            :N/A:H 
│                       │       │                  │        ├ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │       │                  │        │            /VI:N/VA:H/SC:N/SI:N/SA:N 
│                       │       │                  │        ├ V3Score  : 7.5 
│                       │       │                  │        ╰ V40Score : 8.2 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:100681 
│                       │       │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:106862 
│                       │       │                  ├ [2]  : https://access.redhat.com/security/cve/CVE-2026-117
│                       │       │                  │        610 
│                       │       │                  ├ [3]  : https://bugzilla.redhat.com/2559312 
│                       │       │                  ├ [4]  : https://bugzilla.redhat.com/2562538 
│                       │       │                  ├ [5]  : https://bugzilla.redhat.com/2562544 
│                       │       │                  ├ [6]  : https://bugzilla.redhat.com/2583261 
│                       │       │                  ├ [7]  : https://bugzilla.redhat.com/2583262 
│                       │       │                  ├ [8]  : https://bugzilla.redhat.com/2583263 
│                       │       │                  ├ [9]  : https://bugzilla.redhat.com/2583264 
│                       │       │                  ├ [10] : https://bugzilla.redhat.com/2583265 
│                       │       │                  ├ [11] : https://bugzilla.redhat.com/2583268 
│                       │       │                  ├ [12] : https://bugzilla.redhat.com/2583269 
│                       │       │                  ├ [13] : https://bugzilla.redhat.com/2583272 
│                       │       │                  ├ [14] : https://bugzilla.redhat.com/2583276 
│                       │       │                  ├ [15] : https://bugzilla.redhat.com/2583278 
│                       │       │                  ├ [16] : https://bugzilla.redhat.com/2583280 
│                       │       │                  ├ [17] : https://bugzilla.redhat.com/2583281 
│                       │       │                  ├ [18] : https://bugzilla.redhat.com/2583283 
│                       │       │                  ├ [19] : https://bugzilla.redhat.com/2583284 
│                       │       │                  ├ [20] : https://bugzilla.redhat.com/2583286 
│                       │       │                  ├ [21] : https://bugzilla.redhat.com/2583287 
│                       │       │                  ├ [22] : https://bugzilla.redhat.com/2583289 
│                       │       │                  ├ [23] : https://bugzilla.redhat.com/2583290 
│                       │       │                  ├ [24] : https://bugzilla.redhat.com/2583291 
│                       │       │                  ├ [25] : https://bugzilla.redhat.com/2583292 
│                       │       │                  ├ [26] : https://bugzilla.redhat.com/2583293 
│                       │       │                  ├ [27] : https://bugzilla.redhat.com/2583294 
│                       │       │                  ├ [28] : https://bugzilla.redhat.com/2583295 
│                       │       │                  ├ [29] : https://bugzilla.redhat.com/2583297 
│                       │       │                  ├ [30] : https://bugzilla.redhat.com/2583299 
│                       │       │                  ├ [31] : https://bugzilla.redhat.com/2583301 
│                       │       │                  ├ [32] : https://bugzilla.redhat.com/2583302 
│                       │       │                  ├ [33] : https://bugzilla.redhat.com/2583304 
│                       │       │                  ├ [34] : https://bugzilla.redhat.com/2583307 
│                       │       │                  ├ [35] : https://bugzilla.redhat.com/2583309 
│                       │       │                  ├ [36] : https://bugzilla.redhat.com/2583313 
│                       │       │                  ├ [37] : https://bugzilla.redhat.com/2583314 
│                       │       │                  ├ [38] : https://bugzilla.redhat.com/2583317 
│                       │       │                  ├ [39] : https://bugzilla.redhat.com/2583319 
│                       │       │                  ├ [40] : https://bugzilla.redhat.com/2583320 
│                       │       │                  ├ [41] : https://bugzilla.redhat.com/2583322 
│                       │       │                  ├ [42] : https://bugzilla.redhat.com/2583323 
│                       │       │                  ├ [43] : https://bugzilla.redhat.com/2583324 
│                       │       │                  ├ [44] : https://bugzilla.redhat.com/2583325 
│                       │       │                  ├ [45] : https://bugzilla.redhat.com/2583326 
│                       │       │                  ├ [46] : https://bugzilla.redhat.com/2583327 
│                       │       │                  ├ [47] : https://bugzilla.redhat.com/2583329 
│                       │       │                  ├ [48] : https://bugzilla.redhat.com/2583331 
│                       │       │                  ├ [49] : https://bugzilla.redhat.com/2583332 
│                       │       │                  ├ [50] : https://bugzilla.redhat.com/2583334 
│                       │       │                  ├ [51] : https://bugzilla.redhat.com/2583335 
│                       │       │                  ├ [52] : https://bugzilla.redhat.com/2583337 
│                       │       │                  ├ [53] : https://bugzilla.redhat.com/2583338 
│                       │       │                  ├ [54] : https://bugzilla.redhat.com/2583339 
│                       │       │                  ├ [55] : https://bugzilla.redhat.com/2583340 
│                       │       │                  ├ [56] : https://bugzilla.redhat.com/2583341 
│                       │       │                  ├ [57] : https://bugzilla.redhat.com/2583342 
│                       │       │                  ├ [58] : https://bugzilla.redhat.com/2583344 
│                       │       │                  ├ [59] : https://bugzilla.redhat.com/2583345 
│                       │       │                  ├ [60] : https://bugzilla.redhat.com/2583347 
│                       │       │                  ├ [61] : https://bugzilla.redhat.com/2583348 
│                       │       │                  ├ [62] : https://bugzilla.redhat.com/2583349 
│                       │       │                  ├ [63] : https://bugzilla.redhat.com/2583351 
│                       │       │                  ├ [64] : https://bugzilla.redhat.com/2583353 
│                       │       │                  ├ [65] : https://bugzilla.redhat.com/2583354 
│                       │       │                  ├ [66] : https://bugzilla.redhat.com/2583355 
│                       │       │                  ├ [67] : https://bugzilla.redhat.com/2583356 
│                       │       │                  ├ [68] : https://bugzilla.redhat.com/2583358 
│                       │       │                  ├ [69] : https://bugzilla.redhat.com/2583359 
│                       │       │                  ├ [70] : https://bugzilla.redhat.com/2583361 
│                       │       │                  ├ [71] : https://bugzilla.redhat.com/2583362 
│                       │       │                  ├ [72] : https://bugzilla.redhat.com/2583363 
│                       │       │                  ├ [73] : https://bugzilla.redhat.com/2583364 
│                       │       │                  ├ [74] : https://bugzilla.redhat.com/2583365 
│                       │       │                  ├ [75] : https://bugzilla.redhat.com/2583366 
│                       │       │                  ├ [76] : https://bugzilla.redhat.com/2583367 
│                       │       │                  ├ [77] : https://bugzilla.redhat.com/2583368 
│                       │       │                  ├ [78] : https://bugzilla.redhat.com/2583369 
│                       │       │                  ├ [79] : https://bugzilla.redhat.com/2583370 
│                       │       │                  ├ [80] : https://bugzilla.redhat.com/2583373 
│                       │       │                  ├ [81] : https://bugzilla.redhat.com/2583460 
│                       │       │                  ├ [82] : https://bugzilla.redhat.com/2583462 
│                       │       │                  ├ [83] : https://bugzilla.redhat.com/2583463 
│                       │       │                  ├ [84] : https://bugzilla.redhat.com/2583464 
│                       │       │                  ├ [85] : https://bugzilla.redhat.com/2583465 
│                       │       │                  ├ [86] : https://bugzilla.redhat.com/2583466 
│                       │       │                  ├ [87] : https://bugzilla.redhat.com/show_bug.cgi?id=2556110 
│                       │       │                  ├ [88] : https://bugzilla.redhat.com/show_bug.cgi?id=2559312 
│                       │       │                  ├ [89] : https://bugzilla.redhat.com/show_bug.cgi?id=2562538 
│                       │       │                  ├ [90] : https://bugzilla.redhat.com/show_bug.cgi?id=2562544 
│                       │       │                  ├ [91] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-113351 
│                       │       │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-115506 
│                       │       │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-117610 
│                       │       │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-118370 
│                       │       │                  ├ [96] : https://errata.almalinux.org/10/ALSA-2026-106862.html 
│                       │       │                  ├ [97] : https://errata.rockylinux.org/RLSA-2026:100681 
│                       │       │                  ├ [98] : https://github.com/libexpat/libexpat 
│                       │       │                  ├ [99] : https://github.com/libexpat/libexpat/blob/a76b1174c
│                       │       │                  │        1ea52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.
│                       │       │                  │        c#L3468-L3510 
│                       │       │                  ├ [100]: https://github.com/libexpat/libexpat/commit/7b0d50e
│                       │       │                  │        4b1d16fafd55876260701e04279a7489d 
│                       │       │                  ├ [101]: https://github.com/libexpat/libexpat/commit/bfc2834
│                       │       │                  │        6fa3efeb8ca56c17437d24a7344e5feab 
│                       │       │                  ├ [102]: https://github.com/libexpat/libexpat/commit/cedb704
│                       │       │                  │        d2cad9d6ef77f8f172104d3e751eccfd2 
│                       │       │                  ├ [103]: https://github.com/libexpat/libexpat/pull/1444 
│                       │       │                  ├ [104]: https://linux.oracle.com/cve/CVE-2026-117610.html 
│                       │       │                  ├ [105]: https://linux.oracle.com/errata/ELSA-2026-106862.html 
│                       │       │                  ├ [106]: https://nvd.nist.gov/vuln/detail/CVE-2026-117610 
│                       │       │                  ├ [107]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │       │                  ├ [108]: https://www.cve.org/CVERecord?id=CVE-2026-117610 
│                       │       │                  ╰ [109]: https://www.vulncheck.com/advisories/libexpat-throu
│                       │       │                           gh-2.9.0-null-pointer-dereference-via-external-enti
│                       │       │                           ty-subparser 
│                       │       ├ PublishedDate   : 2026-10-28T03:17:12.777Z 
│                       │       ╰ LastModifiedDate: 2026-11-05T16:17:35.787Z 
│                       ├ [41]  ╭ VulnerabilityID : CVE-2026-118370 
│                       │       ├ PkgID           : libexpat@2.9.0-r0 
│                       │       ├ PkgName         : libexpat 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : a69563bb6027d4dc 
│                       │       ├ InstalledVersion: 2.9.0-r0 
│                       │       ├ FixedVersion    : 2.10.0-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-118370 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:f89fc1a093b3adaae663a4489f3019e4f977411072591098b270
│                       │       │                   4f574adeeda4 
│                       │       ├ Title           : expat: expat: Denial of Service via integer overflow during
│                       │       │                    XML attribute parsing 
│                       │       ├ Description     : libexpat through 2.9.0 contains a signed integer overflow
│                       │       │                   vulnerability in storeAtts() in lib/xmlparse.c that allows
│                       │       │                   attackers to trigger out-of-bounds writes via oversized
│                       │       │                   attribute counts. Attackers can supply a multi-gigabyte
│                       │       │                   document with a start tag carrying over 2^30 attributes to
│                       │       │                   overflow attIndex and nPrefixes, crashing applications or
│                       │       │                   corrupting heap memory. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-190 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 3 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector : CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                  │        │            :L/A:H 
│                       │       │                  │        ├ V40Vector: CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N
│                       │       │                  │        │            /VI:N/VA:H/SC:N/SI:N/SA:N 
│                       │       │                  │        ├ V3Score  : 8.2 
│                       │       │                  │        ╰ V40Score : 8.2 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           L/A:H 
│                       │       │                  │        ╰ V3Score : 8.2 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:100681 
│                       │       │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:106862 
│                       │       │                  ├ [2]  : https://access.redhat.com/security/cve/CVE-2026-118
│                       │       │                  │        370 
│                       │       │                  ├ [3]  : https://bugzilla.redhat.com/2559312 
│                       │       │                  ├ [4]  : https://bugzilla.redhat.com/2562538 
│                       │       │                  ├ [5]  : https://bugzilla.redhat.com/2562544 
│                       │       │                  ├ [6]  : https://bugzilla.redhat.com/2583261 
│                       │       │                  ├ [7]  : https://bugzilla.redhat.com/2583262 
│                       │       │                  ├ [8]  : https://bugzilla.redhat.com/2583263 
│                       │       │                  ├ [9]  : https://bugzilla.redhat.com/2583264 
│                       │       │                  ├ [10] : https://bugzilla.redhat.com/2583265 
│                       │       │                  ├ [11] : https://bugzilla.redhat.com/2583268 
│                       │       │                  ├ [12] : https://bugzilla.redhat.com/2583269 
│                       │       │                  ├ [13] : https://bugzilla.redhat.com/2583272 
│                       │       │                  ├ [14] : https://bugzilla.redhat.com/2583276 
│                       │       │                  ├ [15] : https://bugzilla.redhat.com/2583278 
│                       │       │                  ├ [16] : https://bugzilla.redhat.com/2583280 
│                       │       │                  ├ [17] : https://bugzilla.redhat.com/2583281 
│                       │       │                  ├ [18] : https://bugzilla.redhat.com/2583283 
│                       │       │                  ├ [19] : https://bugzilla.redhat.com/2583284 
│                       │       │                  ├ [20] : https://bugzilla.redhat.com/2583286 
│                       │       │                  ├ [21] : https://bugzilla.redhat.com/2583287 
│                       │       │                  ├ [22] : https://bugzilla.redhat.com/2583289 
│                       │       │                  ├ [23] : https://bugzilla.redhat.com/2583290 
│                       │       │                  ├ [24] : https://bugzilla.redhat.com/2583291 
│                       │       │                  ├ [25] : https://bugzilla.redhat.com/2583292 
│                       │       │                  ├ [26] : https://bugzilla.redhat.com/2583293 
│                       │       │                  ├ [27] : https://bugzilla.redhat.com/2583294 
│                       │       │                  ├ [28] : https://bugzilla.redhat.com/2583295 
│                       │       │                  ├ [29] : https://bugzilla.redhat.com/2583297 
│                       │       │                  ├ [30] : https://bugzilla.redhat.com/2583299 
│                       │       │                  ├ [31] : https://bugzilla.redhat.com/2583301 
│                       │       │                  ├ [32] : https://bugzilla.redhat.com/2583302 
│                       │       │                  ├ [33] : https://bugzilla.redhat.com/2583304 
│                       │       │                  ├ [34] : https://bugzilla.redhat.com/2583307 
│                       │       │                  ├ [35] : https://bugzilla.redhat.com/2583309 
│                       │       │                  ├ [36] : https://bugzilla.redhat.com/2583313 
│                       │       │                  ├ [37] : https://bugzilla.redhat.com/2583314 
│                       │       │                  ├ [38] : https://bugzilla.redhat.com/2583317 
│                       │       │                  ├ [39] : https://bugzilla.redhat.com/2583319 
│                       │       │                  ├ [40] : https://bugzilla.redhat.com/2583320 
│                       │       │                  ├ [41] : https://bugzilla.redhat.com/2583322 
│                       │       │                  ├ [42] : https://bugzilla.redhat.com/2583323 
│                       │       │                  ├ [43] : https://bugzilla.redhat.com/2583324 
│                       │       │                  ├ [44] : https://bugzilla.redhat.com/2583325 
│                       │       │                  ├ [45] : https://bugzilla.redhat.com/2583326 
│                       │       │                  ├ [46] : https://bugzilla.redhat.com/2583327 
│                       │       │                  ├ [47] : https://bugzilla.redhat.com/2583329 
│                       │       │                  ├ [48] : https://bugzilla.redhat.com/2583331 
│                       │       │                  ├ [49] : https://bugzilla.redhat.com/2583332 
│                       │       │                  ├ [50] : https://bugzilla.redhat.com/2583334 
│                       │       │                  ├ [51] : https://bugzilla.redhat.com/2583335 
│                       │       │                  ├ [52] : https://bugzilla.redhat.com/2583337 
│                       │       │                  ├ [53] : https://bugzilla.redhat.com/2583338 
│                       │       │                  ├ [54] : https://bugzilla.redhat.com/2583339 
│                       │       │                  ├ [55] : https://bugzilla.redhat.com/2583340 
│                       │       │                  ├ [56] : https://bugzilla.redhat.com/2583341 
│                       │       │                  ├ [57] : https://bugzilla.redhat.com/2583342 
│                       │       │                  ├ [58] : https://bugzilla.redhat.com/2583344 
│                       │       │                  ├ [59] : https://bugzilla.redhat.com/2583345 
│                       │       │                  ├ [60] : https://bugzilla.redhat.com/2583347 
│                       │       │                  ├ [61] : https://bugzilla.redhat.com/2583348 
│                       │       │                  ├ [62] : https://bugzilla.redhat.com/2583349 
│                       │       │                  ├ [63] : https://bugzilla.redhat.com/2583351 
│                       │       │                  ├ [64] : https://bugzilla.redhat.com/2583353 
│                       │       │                  ├ [65] : https://bugzilla.redhat.com/2583354 
│                       │       │                  ├ [66] : https://bugzilla.redhat.com/2583355 
│                       │       │                  ├ [67] : https://bugzilla.redhat.com/2583356 
│                       │       │                  ├ [68] : https://bugzilla.redhat.com/2583358 
│                       │       │                  ├ [69] : https://bugzilla.redhat.com/2583359 
│                       │       │                  ├ [70] : https://bugzilla.redhat.com/2583361 
│                       │       │                  ├ [71] : https://bugzilla.redhat.com/2583362 
│                       │       │                  ├ [72] : https://bugzilla.redhat.com/2583363 
│                       │       │                  ├ [73] : https://bugzilla.redhat.com/2583364 
│                       │       │                  ├ [74] : https://bugzilla.redhat.com/2583365 
│                       │       │                  ├ [75] : https://bugzilla.redhat.com/2583366 
│                       │       │                  ├ [76] : https://bugzilla.redhat.com/2583367 
│                       │       │                  ├ [77] : https://bugzilla.redhat.com/2583368 
│                       │       │                  ├ [78] : https://bugzilla.redhat.com/2583369 
│                       │       │                  ├ [79] : https://bugzilla.redhat.com/2583370 
│                       │       │                  ├ [80] : https://bugzilla.redhat.com/2583373 
│                       │       │                  ├ [81] : https://bugzilla.redhat.com/2583460 
│                       │       │                  ├ [82] : https://bugzilla.redhat.com/2583462 
│                       │       │                  ├ [83] : https://bugzilla.redhat.com/2583463 
│                       │       │                  ├ [84] : https://bugzilla.redhat.com/2583464 
│                       │       │                  ├ [85] : https://bugzilla.redhat.com/2583465 
│                       │       │                  ├ [86] : https://bugzilla.redhat.com/2583466 
│                       │       │                  ├ [87] : https://bugzilla.redhat.com/show_bug.cgi?id=2556110 
│                       │       │                  ├ [88] : https://bugzilla.redhat.com/show_bug.cgi?id=2559312 
│                       │       │                  ├ [89] : https://bugzilla.redhat.com/show_bug.cgi?id=2562538 
│                       │       │                  ├ [90] : https://bugzilla.redhat.com/show_bug.cgi?id=2562544 
│                       │       │                  ├ [91] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-113351 
│                       │       │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-115506 
│                       │       │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-117610 
│                       │       │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-
│                       │       │                  │        2026-118370 
│                       │       │                  ├ [96] : https://errata.almalinux.org/10/ALSA-2026-106862.html 
│                       │       │                  ├ [97] : https://errata.rockylinux.org/RLSA-2026:100681 
│                       │       │                  ├ [98] : https://github.com/libexpat/libexpat 
│                       │       │                  ├ [99] : https://github.com/libexpat/libexpat/blob/a76b1174c
│                       │       │                  │        1ea52abb639a4c69d52b630a8a106a2/expat/lib/xmlparse.
│                       │       │                  │        c#L4138-L4140 
│                       │       │                  ├ [100]: https://github.com/libexpat/libexpat/commit/1bac53c
│                       │       │                  │        4fc460a03cd9860f39501c7979f6750ae 
│                       │       │                  ├ [101]: https://github.com/libexpat/libexpat/commit/621cb2c
│                       │       │                  │        78b253ee023a86bc91d6ddb048481c04c 
│                       │       │                  ├ [102]: https://github.com/libexpat/libexpat/pull/1450 
│                       │       │                  ├ [103]: https://linux.oracle.com/cve/CVE-2026-118370.html 
│                       │       │                  ├ [104]: https://linux.oracle.com/errata/ELSA-2026-106862.html 
│                       │       │                  ├ [105]: https://nvd.nist.gov/vuln/detail/CVE-2026-118370 
│                       │       │                  ├ [106]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │       │                  ├ [107]: https://www.cve.org/CVERecord?id=CVE-2026-118370 
│                       │       │                  ╰ [108]: https://www.vulncheck.com/advisories/libexpat-throu
│                       │       │                           gh-2.9.0-integer-overflow-in-storeatts-via-attindex
│                       │       │                           -and-nprefixes 
│                       │       ├ PublishedDate   : 2026-10-28T03:17:13.293Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T20:17:37.377Z 
│                       ├ [42]  ╭ VulnerabilityID : CVE-2026-124317 
│                       │       ├ PkgID           : libexpat@2.9.0-r0 
│                       │       ├ PkgName         : libexpat 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : a69563bb6027d4dc 
│                       │       ├ InstalledVersion: 2.9.0-r0 
│                       │       ├ FixedVersion    : 2.11.0-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124317 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:de081f685f5ddf9d4a6cb860fdbab5d41d43f449a213de103142
│                       │       │                   d39be1e43af4 
│                       │       ├ Title           : libexpat through 2.10.0 contains an out-of-bounds read
│                       │       │                   vulnerability i ... 
│                       │       ├ Description     : libexpat through 2.10.0 contains an out-of-bounds read
│                       │       │                   vulnerability in unknown_toUtf8() and unknown_toUtf16() in
│                       │       │                   xmltok.c when handling application-registered unknown
│                       │       │                   encodings. Attackers can supply a document ending in a
│                       │       │                   truncated multibyte sequence so the convert callback reads
│                       │       │                   past the parse buffer, leaking adjacent memory or crashing
│                       │       │                   applications. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-126 
│                       │       ├ VendorSeverity   ╭ azure : 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ References       ╭ [0]: https://github.com/libexpat/libexpat 
│                       │       │                  ├ [1]: https://github.com/libexpat/libexpat/blob/a70841d9ffa
│                       │       │                  │      64ddde29ab824ed6305035ebe4c47/expat/lib/xmltok.c#L127
│                       │       │                  │      4-L1322 
│                       │       │                  ├ [2]: https://github.com/libexpat/libexpat/pull/1492 
│                       │       │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-124317 
│                       │       │                  ├ [4]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │       │                  ├ [5]: https://www.cve.org/CVERecord?id=CVE-2026-124317 
│                       │       │                  ╰ [6]: https://www.vulncheck.com/advisories/libexpat-through
│                       │       │                         -2.10.0-out-of-bounds-read-via-unknown-toutf8-and-unk
│                       │       │                         nown-toutf16 
│                       │       ├ PublishedDate   : 2026-11-07T15:17:16.08Z 
│                       │       ╰ LastModifiedDate: 2026-11-11T05:19:36.56Z 
│                       ├ [43]  ╭ VulnerabilityID : CVE-2026-128241 
│                       │       ├ PkgID           : libexpat@2.9.0-r0 
│                       │       ├ PkgName         : libexpat 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : a69563bb6027d4dc 
│                       │       ├ InstalledVersion: 2.9.0-r0 
│                       │       ├ FixedVersion    : 2.11.0-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128241 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:61ce9ea0accb343be5186f6ea5c68a52e7894c3d784293be2a23
│                       │       │                   fad7c9338985 
│                       │       ├ Title           : expat: libexpat xmlwf through 2.10.0 Symlink Following via
│                       │       │                   -d Output Directory 
│                       │       ├ Description     : The xmlwf tool in libexpat through 2.10.0 contains a
│                       │       │                   symlink following vulnerability because -d output mode
│                       │       │                   opens files with fopen("wb"), which follows symbolic links.
│                       │       │                    Local attackers with write access to the output directory
│                       │       │                   can plant a symlink at the expected output name to truncate
│                       │       │                    or overwrite files writable by the xmlwf user. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-59 
│                       │       ├ VendorSeverity   ╭ azure : 2 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:U/C:N/I:
│                       │       │                           │           H/A:N 
│                       │       │                           ╰ V3Score : 4.4 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-128241 
│                       │       │                  ├ [1]: https://github.com/libexpat/libexpat 
│                       │       │                  ├ [2]: https://github.com/libexpat/libexpat/blob/R_2_10_0/ex
│                       │       │                  │      pat/xmlwf/xmlwf.c#L1272-L1275 
│                       │       │                  ├ [3]: https://github.com/libexpat/libexpat/blob/R_2_10_0/ex
│                       │       │                  │      pat/xmlwf/xmlwf.c#L1338-L1347 
│                       │       │                  ├ [4]: https://github.com/libexpat/libexpat/pull/1502 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-128241 
│                       │       │                  ├ [6]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │       │                  ├ [7]: https://www.cve.org/CVERecord?id=CVE-2026-128241 
│                       │       │                  ╰ [8]: https://www.vulncheck.com/advisories/libexpat-xmlwf-t
│                       │       │                         hrough-2.10.0-symlink-following-via-d-output-director
│                       │       │                         y 
│                       │       ├ PublishedDate   : 2026-11-13T10:18:12.01Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T14:17:38.427Z 
│                       ├ [44]  ╭ VulnerabilityID : CVE-2026-134703 
│                       │       ├ PkgID           : libexpat@2.9.0-r0 
│                       │       ├ PkgName         : libexpat 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libexpat@2.9.0-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : a69563bb6027d4dc 
│                       │       ├ InstalledVersion: 2.9.0-r0 
│                       │       ├ FixedVersion    : 2.11.0-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-134703 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:f6aa6416be17006776ef757efed27ccff10d1a3ea9604bebe6a0
│                       │       │                   c6d301c7247a 
│                       │       ├ Title           : libexpat through 2.10.0 contains an improper Unicode
│                       │       │                   handling vulnerab ... 
│                       │       ├ Description     : libexpat through 2.10.0 contains an improper Unicode
│                       │       │                   handling vulnerability in DEFINE_UTF16_TO_UTF16 conversion
│                       │       │                   functions in xmltok.c that can split valid surrogate pairs
│                       │       │                   when output space is limited. In XML_UNICODE builds parsing
│                       │       │                    non-native byte order UTF-16 input, attackers can supply
│                       │       │                   crafted documents that deliver lone high surrogates to
│                       │       │                   character data and default handlers. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-176 
│                       │       ├ VendorSeverity   ─ ubuntu: 2 
│                       │       ├ References       ╭ [0]: https://github.com/libexpat/libexpat/blob/R_2_10_0/ex
│                       │       │                  │      pat/lib/xmltok.c 
│                       │       │                  ├ [1]: https://github.com/libexpat/libexpat/commit/702389c81
│                       │       │                  │      8cb402f2423fa998fa11907d621959f 
│                       │       │                  ├ [2]: https://github.com/libexpat/libexpat/pull/1519 
│                       │       │                  ├ [3]: https://ubuntu.com/security/notices/USN-9196-1 
│                       │       │                  ├ [4]: https://www.cve.org/CVERecord?id=CVE-2026-134703 
│                       │       │                  ╰ [5]: https://www.vulncheck.com/advisories/libexpat-through
│                       │       │                         -2.10.0-isolated-high-surrogate-via-utf-16-conversion
│                       │       │                          
│                       │       ├ PublishedDate   : 2026-11-22T02:17:09.447Z 
│                       │       ╰ LastModifiedDate: 2026-11-23T21:17:01.093Z 
│                       ├ [45]  ╭ VulnerabilityID : CVE-2026-107494 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:49ab4b5c84bbb669af24ce25bd6efc0b90da7e4a89a6c188f0b0
│                       │       │                   5a52edbc6293 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC
│                       │       │                   frame queueing 
│                       │       ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │       │                    frame also for
│                       │       │                   retransmitted NEW_CONNECTION_ID frames. This allows a
│                       │       │                   remote malicious
│                       │       │                   QUIC stack to queue an unlimited number of
│                       │       │                   RETIRE_CONNECTION_ID frames.
│                       │       │                   
│                       │       │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │       │                    out-of-memory
│                       │       │                   condition causing a Denial of Service.
│                       │       │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │       │                   Throttling
│                       │       │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │       │                   complete. It
│                       │       │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │       │                   frame. The QUIC
│                       │       │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │       │                   frame for every
│                       │       │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │       │                    was no limit
│                       │       │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │       │                   This issue allows a malicious remote QUIC stack to trigger
│                       │       │                   an unbounded
│                       │       │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │       │                   condition.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS module is not affected as the QUIC implementation
│                       │       │                   is outside the
│                       │       │                   OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-770 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 3 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │       │                  │      bdbf589bfec917e47598c1b21ddd3 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │       │                  │      73109ac86ad98ce42354c60499d1d 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │       │                  │      e8f81cef0e50cbbecdfad4d377849 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33544 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [46]  ╭ VulnerabilityID : CVE-2026-124709 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:6903d59f1b1e61ca904c0e6df760e86253451d44f6bcb0b8cf6e
│                       │       │                   6d5406b3251f 
│                       │       ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │       │                    stream handling 
│                       │       ├ Description     : Issue summary: A QUIC server that rejects a stream opened
│                       │       │                   by the peer may
│                       │       │                   retain that stream's state for the lifetime of the
│                       │       │                   connection if the peer
│                       │       │                   resets the stream before the rejection is signalled, even
│                       │       │                   though the peer's
│                       │       │                   stream credit is returned.
│                       │       │                   
│                       │       │                   Impact summary: A remote client that completes a QUIC
│                       │       │                   handshake can repeatedly
│                       │       │                   open and reset streams, causing server memory to grow
│                       │       │                   without bound until the
│                       │       │                   process runs out of memory and every connection on it is
│                       │       │                   lost. This is a
│                       │       │                   Denial of Service.
│                       │       │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │       │                   Lifetime
│                       │       │                   Description: QUIC servers track each stream the peer opens.
│                       │       │                    When the incoming
│                       │       │                   stream policy rejects a stream, OpenSSL schedules a
│                       │       │                   STOP_SENDING frame, marks
│                       │       │                   the stream deleted and returns the peer's stream credit. A
│                       │       │                   deleted stream is
│                       │       │                   collected only once its receive part is fully drained,
│                       │       │                   which for a rejected
│                       │       │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │       │                    peer sends
│                       │       │                   RESET_STREAM first, the reset cancels the pending
│                       │       │                   STOP_SENDING, so it is never
│                       │       │                   sent or acknowledged and the stream is never collected.
│                       │       │                   The default configuration reaches this path. Once a
│                       │       │                   connection has a default
│                       │       │                   stream, meaning the application has read from or written to
│                       │       │                    the connection as
│                       │       │                   the tutorial server does, the effective incoming stream
│                       │       │                   policy rejects streams
│                       │       │                   the application does not accept. Applications that set the
│                       │       │                   REJECT policy
│                       │       │                   explicitly are affected too.
│                       │       │                   Each retained stream costs about 300 bytes, and the peer's
│                       │       │                   stream credit
│                       │       │                   window paces how quickly they accumulate. A client that
│                       │       │                   keeps the connection
│                       │       │                   open and keeps opening and resetting streams grows server
│                       │       │                   memory without
│                       │       │                   bound. The severity is Low because growth is slow, needs a
│                       │       │                   long-lived
│                       │       │                   connection, and causes no memory corruption or disclosure.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-401 
│                       │       ├ VendorSeverity   ╭ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 3 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │       │                  │      f158fbb13bfbd572a33dbdbf290d2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/ead311df103
│                       │       │                  │      7e7994a6d86c7e862d71ad59c52c7 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │       │                  │      046741479482c51cec815839e1b05 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │       ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [47]  ╭ VulnerabilityID : CVE-2026-107496 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:ffaef93a0eaa1465b98a155fac7818af2df51c752debc6d64d56
│                       │       │                   b5f6db8e81c4 
│                       │       ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │       │                   certificate in CMS encryption 
│                       │       ├ Description     : Issue summary: Encrypting a CMS message to an EC
│                       │       │                   certificate whose group order
│                       │       │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │       │                   indefinitely.
│                       │       │                   
│                       │       │                   Impact summary: An attacker able to supply the recipient
│                       │       │                   certificate to an
│                       │       │                   application performing CMS encryption can cause that
│                       │       │                   application to loop
│                       │       │                   indefinitely, consuming CPU and resulting in Denial of
│                       │       │                   Service.
│                       │       │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │       │                   ('Infinite Loop')
│                       │       │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │       │                   message to one or
│                       │       │                   more recipient certificates and, for an EC recipient,
│                       │       │                   generate an ephemeral
│                       │       │                   key in the recipient's group. If the certificate declares a
│                       │       │                    group order of 1,
│                       │       │                   random scalar generation can only produce zero. The key
│                       │       │                   generation routine
│                       │       │                   then retries without limit while waiting for a nonzero
│                       │       │                   private scalar, so the
│                       │       │                   call never returns.
│                       │       │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │       │                   path. An application
│                       │       │                   is exposed only if it calls CMS_encrypt() or
│                       │       │                   CMS_encrypt_ex() with a recipient
│                       │       │                   certificate whose EC parameters are attacker-controlled.
│                       │       │                   Certificates with
│                       │       │                   normal EC group orders do not trigger the loop.
│                       │       │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │       │                   default builds.
│                       │       │                   These versions are affected only when configured with the
│                       │       │                   enable-ec_explicit_curves option.
│                       │       │                   The result is a hang that consumes a CPU core until the
│                       │       │                   process is
│                       │       │                   interrupted, a Denial of Service. The severity is Low
│                       │       │                   because the attacker
│                       │       │                   must supply the recipient certificate and the application
│                       │       │                   must choose to
│                       │       │                   encrypt to it; ordinary CMS encryption to trusted
│                       │       │                   recipients is unaffected.
│                       │       │                   The fix makes EC key generation fail when the group has no
│                       │       │                   valid nonzero
│                       │       │                   private scalar, instead of retrying indefinitely.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │       │                    The FIPS provider
│                       │       │                   does not support arbitrary explicit EC domain parameters,
│                       │       │                   so an order-1 group
│                       │       │                   is rejected during key import before the vulnerable key
│                       │       │                   generation path is
│                       │       │                   reached. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-835 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │       │                  │      cdff1b116eead6747718e6e729ad2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │       │                  │      bf5a047bc1c4faef65f80f7987366 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │       │                  │      1f86d2a2782a8b693926bb67b59e7 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │       ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [48]  ╭ VulnerabilityID : CVE-2026-121482 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:2b70e40bd923df1ddb2afe3e263e6766c45a7b76a005736c4102
│                       │       │                   4a8b0a983ef4 
│                       │       ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │       │                   PKCS#7 SignedData message 
│                       │       ├ Description     : Issue summary: Verifying a maliciously crafted CMS or
│                       │       │                   PKCS#7 SignedData
│                       │       │                   message with CRL checking enabled may consume excessive CPU
│                       │       │                    time, growing with
│                       │       │                   the square of the message size.
│                       │       │                   
│                       │       │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │       │                   SignedData message
│                       │       │                   to an application that verifies it with CRL checking
│                       │       │                   enabled can occupy a CPU
│                       │       │                   core for seconds to minutes, causing Denial of Service.
│                       │       │                   Applications that
│                       │       │                   leave CRL checking disabled are not affected.
│                       │       │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │       │                   Description: With CRL checking enabled, OpenSSL compares
│                       │       │                   each CRL distribution
│                       │       │                   point of a certificate against the issuing distribution
│                       │       │                   point of every
│                       │       │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │       │                   point, the full name
│                       │       │                   is the CRL issuer name with the relative name appended.
│                       │       │                   Since the change that
│                       │       │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │       │                   full name for each
│                       │       │                   candidate CRL and frees it again.
│                       │       │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │       │                   points and the
│                       │       │                   candidate CRLs from the message, and this scoring runs
│                       │       │                   before any signature is
│                       │       │                   checked. An application is exposed only if it sets
│                       │       │                   X509_V_FLAG_CRL_CHECK on
│                       │       │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │       │                   checking is off by
│                       │       │                   default. In TLS the CRLs come from the local store, so a
│                       │       │                   peer controls only
│                       │       │                   the distribution point count.
│                       │       │                   The cost grows with the product of the distribution point
│                       │       │                   count, the CRL count
│                       │       │                   and the issuer name length, all chosen by the message
│                       │       │                   author; a few hundred
│                       │       │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │       │                   Verification still fails
│                       │       │                   as it should, with no crash, no incorrect result and no
│                       │       │                   memory growth.
│                       │       │                   Requiring CRL checking is what limits the severity.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ╭ [0]: CWE-407 
│                       │       │                  ╰ [1]: CWE-400 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │       │                  │      a17437fb75545f33e4fc56e9d41f6 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │       │                  │      1a834b370b69ab321b8ffdfac23aa 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │       │                  │      3e86f5ed94d02275f1c31cf68afb3 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33546 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [49]  ╭ VulnerabilityID : CVE-2026-84786 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:98f8436a2bc192368a637e8b04d7d0d570b0e696385c547ff1e2
│                       │       │                   d948e8e5f8be 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │       │                   dereference during DANE TLSA record processing 
│                       │       ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │       │                   dereferencing a NULL
│                       │       │                   pointer when processing an unusual combination of
│                       │       │                   certificate and TLSA
│                       │       │                   records.
│                       │       │                   
│                       │       │                   Impact summary: The impact is limited to a client crash
│                       │       │                   (potential Denial
│                       │       │                   of Service).
│                       │       │                   CWE: CWE-476: NULL Pointer Dereference
│                       │       │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │       │                   records with at
│                       │       │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │       │                   the DANE-TA(2)
│                       │       │                   usage may crash by dereferencing a NULL pointer if the
│                       │       │                   server claims a trusted
│                       │       │                   CA's certificate to be its end-entity certificate and has
│                       │       │                   an unusual mix of
│                       │       │                   associated TLSA records.
│                       │       │                   DANE SMTP clients should not be affected since only the
│                       │       │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │       │                   applicable
│                       │       │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │       │                   while the Exim
│                       │       │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │       │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │       │                    is also
│                       │       │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │       │                   Only applications that support combining the DANE PKI with
│                       │       │                   a traditional PKI
│                       │       │                   are potentially affected.  A DANE-enabled browser or
│                       │       │                   similar, that uses
│                       │       │                   OpenSSL's DANE API could be affected.
│                       │       │                   FIPS impact: no
│                       │       │                   The DANE API is outside the FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │       │                  │      b8588b0d40edcc045fd633e93f0c2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │       │                  │      27330a42f5f116a4e125b13bdcfef 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │       │                  │      3be48afdaced3aeef243dc1566aab 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33634 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [50]  ╭ VulnerabilityID : CVE-2026-95691 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:b4cb7ad6dcfcf564084fea8b8fd883f14e978efd7038a1590f3d
│                       │       │                   bb731d988ce2 
│                       │       ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │       │                   CRYPTO frame processing 
│                       │       ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can
│                       │       │                   release packet storage
│                       │       │                   while the TLS record layer retains a direct pointer into
│                       │       │                   that storage causing
│                       │       │                   use after free.
│                       │       │                   
│                       │       │                   Impact summary: A malicious QUIC server can cause a
│                       │       │                   heap-use-after-free read
│                       │       │                   in the OpenSSL QUIC client. The server can also identify
│                       │       │                   one allocator-adjacent
│                       │       │                   byte through the client's protected Handshake response.
│                       │       │                   CWE: CWE-416: Use After Free
│                       │       │                   Description: During CRYPTO stream processing, a pointer
│                       │       │                   into the first frame's
│                       │       │                   memory on the stream is lent to the TLS handshake
│                       │       │                   processing. The memory
│                       │       │                   must remain stable until it is processed and released.
│                       │       │                   However the processing
│                       │       │                   of retransmitted CRYPTO frames could release the memory if
│                       │       │                   the retransmitted
│                       │       │                   frame fully overlapped the existing frame. This then causes
│                       │       │                    use-after-free read
│                       │       │                   when the TLS handshake processing continues.
│                       │       │                   The use-after-free read can lead to a Denial-of-Service of
│                       │       │                   the client
│                       │       │                   application or a minor leak of information about the heap
│                       │       │                   memory contents
│                       │       │                   that might be overwritten with other data, subsequently
│                       │       │                   allocated by
│                       │       │                   the application, to the peer.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS module is not affected as the QUIC implementation
│                       │       │                   is outside of
│                       │       │                   the OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-416 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 8.1 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 5.4 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │       │                  │      c2ddba336bb4a00be9ebabd84c2a1 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │       │                  │      989b29db5a3d7efdb4c285deaf386 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/f6244675833
│                       │       │                  │      e097c2429a40d1b206d95385bd42f 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [51]  ╭ VulnerabilityID : CVE-2026-95692 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:076dda46b48db10624e4ff1f7dfbc2914c1bd04bcdfc8ed0cdc7
│                       │       │                   b2f8d6e3c081 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │       │                   in AES-GCM-SIV 
│                       │       ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │       │                   expected nonce
│                       │       │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │       │                   out-of-bounds read.
│                       │       │                   Supplying a longer IV is silently truncated instead of
│                       │       │                   rejected.
│                       │       │                   
│                       │       │                   Impact summary: An application passing a caller-supplied IV
│                       │       │                    of the wrong
│                       │       │                   length may crash or read beyond its buffer. Because
│                       │       │                   trailing IV bytes are
│                       │       │                   ignored, an attacker who knows one message and tag may
│                       │       │                   forge messages under a
│                       │       │                   different IV.
│                       │       │                   CWE: CWE-125: Out-of-bounds Read
│                       │       │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │       │                   nonce into its
│                       │       │                   internal state using a copy whose length is taken from the
│                       │       │                   expected nonce size
│                       │       │                   rather than from the length the caller actually provided.
│                       │       │                   When the caller
│                       │       │                   passes a shorter IV, the copy reads past the end of the
│                       │       │                   caller's buffer;
│                       │       │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │       │                    through
│                       │       │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │       │                   caller passes a
│                       │       │                   longer IV, the implementation silently discards the
│                       │       │                   trailing bytes instead of
│                       │       │                   rejecting the length.
│                       │       │                   The truncation breaks the binding between the IV and the
│                       │       │                   computed
│                       │       │                   authentication tag. An attacker who has observed a message
│                       │       │                   and its tag under
│                       │       │                   one IV can produce a message and tag that verify under a
│                       │       │                   different IV whose
│                       │       │                   first bytes match, since the surplus bytes never influence
│                       │       │                   the computation.
│                       │       │                   The message itself is unchanged, so this is a failure of IV
│                       │       │                    commitment rather
│                       │       │                   than a classic existential forgery.
│                       │       │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │       │                   equivalent provider
│                       │       │                   cipher initialization) with an IV length other than the
│                       │       │                   standard 12 bytes for
│                       │       │                   AES-GCM-SIV are affected. The severity is limited because
│                       │       │                   the out-of-bounds
│                       │       │                   read is small and attacker-controlled only in length, and
│                       │       │                   the forgery requires
│                       │       │                   an unusual IV length choice by the application.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules are not affected by this issue, as
│                       │       │                   AES-GCM-SIV is not an
│                       │       │                   approved algorithm. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-125 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:N 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:L 
│                       │       │                           ╰ V3Score : 4.8 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │       │                  │      ef8d9dd2ef5b3e2d1c021a221b116 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/510872388f5
│                       │       │                  │      d145cf870868b3d288a23822cb776 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │       │                  │      f3be1b22fb1551bd0bfcff4f29613 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [52]  ╭ VulnerabilityID : CVE-2026-107493 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:902a5c4b44d31d83c3ecaa4e9a9d1a9325a909b3b7caf4c137c1
│                       │       │                   263901d33696 
│                       │       ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │       │                   in PEM_X509_INFO_read_bio_ex 
│                       │       ├ Description     : Issue summary: When an application passes a stack to
│                       │       │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │       │                   fails,
│                       │       │                   OpenSSL frees every entry in the stack, both the old ones
│                       │       │                   and any new
│                       │       │                   ones, but leaves them in the stack.
│                       │       │                   
│                       │       │                   Impact summary: An application that passes an existing
│                       │       │                   stack to
│                       │       │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │       │                   failed read may
│                       │       │                   use memory that was already freed. This can cause a crash
│                       │       │                   or, in
│                       │       │                   principle, memory corruption. Malformed PEM data can make
│                       │       │                   the read fail,
│                       │       │                   but only applications that pass an existing stack are
│                       │       │                   affected, and
│                       │       │                   OpenSSL itself does not do this.
│                       │       │                   CWE: CWE-416: Use After Free
│                       │       │                   Description: PEM_X509_INFO_read_bio_ex() reads
│                       │       │                   certificates, CRLs and
│                       │       │                   private keys from PEM data and adds them to a stack of
│                       │       │                   X509_INFO
│                       │       │                   structures. If the application passes a stack that is not
│                       │       │                   NULL, the
│                       │       │                   function adds the new entries to it and must leave the
│                       │       │                   entries that are
│                       │       │                   already there unchanged.
│                       │       │                   If reading fails, the function frees every entry in the
│                       │       │                   stack. This
│                       │       │                   includes the entries that were there before the call, and
│                       │       │                   the entries
│                       │       │                   added by the call. It does not remove these entries from
│                       │       │                   the stack, so
│                       │       │                   the stack keeps pointers to freed memory. The failure can
│                       │       │                   happen at any
│                       │       │                   point, even before any entry was added. A PEM item with
│                       │       │                   invalid content
│                       │       │                   is enough.  This also happens if the stack was empty:
│                       │       │                   entries added
│                       │       │                   before the failure are freed but stay in the stack.
│                       │       │                   An application that then reads or frees the stack will use
│                       │       │                   memory that
│                       │       │                   was already freed. This can crash the application or, in
│                       │       │                   principle,
│                       │       │                   corrupt memory.
│                       │       │                   Only applications that pass a stack that is not NULL are
│                       │       │                   affected.
│                       │       │                   OpenSSL itself never does this. Its own callers, including
│                       │       │                   the code that
│                       │       │                   TLS uses to load CA certificates, always pass NULL. When
│                       │       │                   the stack is
│                       │       │                   NULL, the function frees only the entries that it created
│                       │       │                   itself, which
│                       │       │                   is safe. We expect that very few applications pass an
│                       │       │                   existing stack. An
│                       │       │                   attacker can make the read fail with malformed PEM data,
│                       │       │                   but cannot make
│                       │       │                   an application pass an existing stack.
│                       │       │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │       │                   PEM_X509_INFO_read()
│                       │       │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │       │                   OpenSSL 1.1.1 and
│                       │       │                   1.0.2 have only the first two of these functions.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-416 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 3 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.7 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │       │                  │      558e1808f59d35a8d79e541c4e7d7 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │       │                  │      60755b5494a6870922b7c6cdd7dd8 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │       │                  │      d40b1bf83334e4a2ec9daf5943a3d 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │       ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [53]  ╭ VulnerabilityID : CVE-2026-120666 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:09b03c555fa82ee216c01498c2fd0cd3f13a86a35f8f827f9a58
│                       │       │                   37599ad5719a 
│                       │       ├ Title           : openssl: openssl: Message forgery via improper processing
│                       │       │                   of additional authenticated data in AES-SIV 
│                       │       ├ Description     : Issue summary: An application that passes additional
│                       │       │                   authenticated data to
│                       │       │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │       │                   plaintext when using
│                       │       │                   AES-SIV may have that data excluded from authentication,
│                       │       │                   while the call still
│                       │       │                   reports success.
│                       │       │                   
│                       │       │                   Impact summary: Data an application intended to
│                       │       │                   authenticate within a message
│                       │       │                   is silently left unauthenticated. An attacker can forge the
│                       │       │                    AAD in messages
│                       │       │                   sent or received by such an application.
│                       │       │                   CWE: CWE-345: Insufficient Verification of Data
│                       │       │                   Authenticity
│                       │       │                   Description: AES-SIV in the default provider is an AEAD
│                       │       │                   mode, and
│                       │       │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │       │                    fold every piece
│                       │       │                   of additional authenticated data (AAD) into the S2V state
│                       │       │                   before the tag is
│                       │       │                   computed. When an application supplies AAD after the
│                       │       │                   plaintext,
│                       │       │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │       │                   the tag has already
│                       │       │                   been computed and that state is never read again. The call
│                       │       │                   returns success and
│                       │       │                   leaves nothing on the error queue.
│                       │       │                   Only applications that use AES-SIV through the default
│                       │       │                   provider and pass AAD
│                       │       │                   in that order are exposed. The usual sequence, setting the
│                       │       │                   tag and supplying
│                       │       │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │       │                    TLS, QUIC and CMS
│                       │       │                   implementations do not use AES-SIV this way. Other AEAD
│                       │       │                   ciphers either reject
│                       │       │                   late AAD or authenticate it.
│                       │       │                   A signer that supplies AAD after the plaintext produces a
│                       │       │                   tag covering only
│                       │       │                   the AAD sent before it, so an attacker can drop the later
│                       │       │                   AAD and the message
│                       │       │                   still verifies. The severity is Low because the flaw
│                       │       │                   depends on an unusual
│                       │       │                   call order chosen by the application.
│                       │       │                   FIPS impact: no
│                       │       │                   The AES-SIV algorithms are not FIPS validated. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-345 
│                       │       ├ VendorSeverity   ╭ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed0
│                       │       │                  │      2e337ac260d45a583353edab40070 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625
│                       │       │                  │      b83643e4896115683cc12f39a8df6 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade
│                       │       │                  │      12430eb6ada25224ba04261310c41 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │       ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │       ╰ LastModifiedDate: 2026-12-07T19:17:30Z 
│                       ├ [54]  ╭ VulnerabilityID : CVE-2026-84785 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:e7b4274038c5c35477362896ee0deec30770475a063ec95cedb3
│                       │       │                   60bb39e46e97 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │       │                   out-of-order QUIC stream fragment buffering 
│                       │       ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │       │                   out-of-order STREAM fragments
│                       │       │                   while withholding the first byte of the stream may cause
│                       │       │                   OpenSSL to buffer
│                       │       │                   a large number of reassembly nodes occupying much larger
│                       │       │                   memory than
│                       │       │                   the actual data sent.
│                       │       │                   
│                       │       │                   Impact summary: A remote peer can pin large amounts of
│                       │       │                   memory on a server that
│                       │       │                   accepts incoming QUIC streams, potentially exhausting
│                       │       │                   memory and causing
│                       │       │                   Denial of Service.
│                       │       │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │       │                   Throttling
│                       │       │                   Description: QUIC receive flow control limits the highest
│                       │       │                   byte offset a peer
│                       │       │                   may reach on a stream. It does not limit how many
│                       │       │                   out-of-order fragments the
│                       │       │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │       │                   each non-adjacent
│                       │       │                   STREAM fragment and never caps the count. A peer that opens
│                       │       │                    a stream and sends
│                       │       │                   many one-byte fragments at increasing offsets, while
│                       │       │                   withholding the first
│                       │       │                   byte, makes the receiver retain one node per fragment
│                       │       │                   without delivering any
│                       │       │                   data.
│                       │       │                   Only applications that accept incoming streams are exposed.
│                       │       │                    With the default
│                       │       │                   policy, which rejects peer-initiated streams, the stream is
│                       │       │                    torn down before
│                       │       │                   state accumulates. Because the read side never advances
│                       │       │                   past the missing
│                       │       │                   prefix, the flow control window never slides and the nodes
│                       │       │                   stay pinned for the
│                       │       │                   life of the connection.
│                       │       │                   The per-stream window bounds the highest offset, so the
│                       │       │                   memory one stream can
│                       │       │                   pin is finite, but it can reach tens of megabytes and,
│                       │       │                   across many streams and
│                       │       │                   connections, drive memory pressure and Denial of Service.
│                       │       │                   The severity is
│                       │       │                   limited because the exhaustion is bounded by flow control
│                       │       │                   and requires a
│                       │       │                   non-default configuration.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-770 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 2 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 6.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │       │                  │      4665b989dc7001fc5f1f885f84194 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │       │                  │      881365881596231ea6f88e7d27c6e 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │       │                  │      6e5efffa62019ea451218c0aa79e9 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │       ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │       ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [55]  ╭ VulnerabilityID : CVE-2026-88822 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:a4925b4a4cbb317fa30701d9e8eae791e8201aac829ee1d1de92
│                       │       │                   8c72f39742f2 
│                       │       ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │       │                   memory in QUIC peer detection 
│                       │       ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │       │                   detection, may allow
│                       │       │                   uninitialized stack data to leak into the received address
│                       │       │                   which is then used
│                       │       │                   as the destination for outgoing packets.
│                       │       │                   
│                       │       │                   Impact summary: Applications using QUIC's automated peer
│                       │       │                   detection mechanism
│                       │       │                   may receive an invalid address, leading to connection loss
│                       │       │                   and disclosure of
│                       │       │                   uninitialized stack data to an attacker observing the
│                       │       │                   outgoing network traffic.
│                       │       │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │       │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │       │                   which, when using an
│                       │       │                   already connected socket, it will auto-detect the peer
│                       │       │                   address during the SSL
│                       │       │                   handshake.  This feature uses the getpeername() function,
│                       │       │                   passing a buffer of
│                       │       │                   sufficient length to hold any supported address family, but
│                       │       │                    passes a buffer
│                       │       │                   length that is only sized such that larger addresses, such
│                       │       │                   as IPv6, cannot be
│                       │       │                   retrieved. The getpeername() function however, still
│                       │       │                   returns the full address
│                       │       │                   length, which is accepted as the valid input buffer length,
│                       │       │                    leading to the
│                       │       │                   address buffer containing uninitialized stack data instead
│                       │       │                   of the actual peer
│                       │       │                   address. The invalid peer address is then used as
│                       │       │                   destination for the outgoing
│                       │       │                   packets which leads to a connectivity breakage and a
│                       │       │                   leakage of the
│                       │       │                   uninitialized stack data to passive network observers.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │       │                   affected by this CVE as
│                       │       │                   the affected protocol is not implemented in the FIPS
│                       │       │                   module. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-457 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 2 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:N 
│                       │       │                  │        ╰ V3Score : 6.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:
│                       │       │                           │           N/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │       │                  │      ad62d6f0329ea4779eadaa8d8fd75 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │       │                  │      401e7b777640050b5257ed2a70e88 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │       │                  │      50b95a206f1ad8cbdb986098982f3 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [56]  ╭ VulnerabilityID : CVE-2026-88823 
│                       │       ├ PkgID           : libssl3@3.5.9-r0 
│                       │       ├ PkgName         : libssl3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : abc3589264ed552b 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:2cf81d3daf6a41e9f4408499a8d3e363b5987c48cf31b16debae
│                       │       │                   da0dffd2e1ba 
│                       │       ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │       │                   zero-length AAD update 
│                       │       ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │       │                   zero-length Additional
│                       │       │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │       │                   supplied so far,
│                       │       │                   instead of leaving the AAD unchanged. An application that
│                       │       │                   supplies its AAD in
│                       │       │                   several fragments, one of which is empty, therefore
│                       │       │                   produces or verifies
│                       │       │                   messages whose authentication tag does not cover the AAD
│                       │       │                   supplied before
│                       │       │                   the empty fragment.
│                       │       │                   
│                       │       │                   Impact summary: Data an application intended to
│                       │       │                   authenticate alongside a
│                       │       │                   message is silently left unauthenticated. An attacker can
│                       │       │                   forge the AAD of such
│                       │       │                   a message.
│                       │       │                   CWE: CWE-325: Missing Cryptographic Step
│                       │       │                   Description: An application passing AAD in multiple chunks
│                       │       │                   of which some have
│                       │       │                   zero length will have the previous AAD chunks effectively
│                       │       │                   unauthenticated. Also,
│                       │       │                   on context re-initialisation, the AAD was not reset, which
│                       │       │                   meant that any AAD
│                       │       │                   accumulated from the previous context usage were also
│                       │       │                   included in the AAD of the
│                       │       │                   new message.
│                       │       │                   The fix makes a zero-length AAD update a no-op and clears
│                       │       │                   any accumulated AAD
│                       │       │                   whenever the context is re-initialised with a key or a
│                       │       │                   nonce.
│                       │       │                   A re-initialisation that only changes parameters keeps the
│                       │       │                   AAD.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │       │                   FIPS approved
│                       │       │                   algorithm and is implemented only in the default provider,
│                       │       │                   outside the
│                       │       │                   OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-325 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           H/A:N 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │       │                  │      8d7b9f09ad768c8e141def4aa1eb4 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │       │                  │      b5bfe00b32f8b5c74f73c5773c682 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │       │                  │      16dd7db46438040a70b0b5e5e0a90 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [57]  ╭ VulnerabilityID : CVE-2026-11979 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r5 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-11979 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:b184740260d9de63c6893aee65bc21ed08b828f5134ec61ed11a
│                       │       │                   75c4d7b6ce0e 
│                       │       ├ Title           : libxml2: libxml2: Arbitrary code execution in xmlcatalog
│                       │       │                   utility via buffer overflow 
│                       │       ├ Description     : libxml2 is vulnerable to multiple stack-based buffer
│                       │       │                   overflows in the xmlcatalog utility when running in --shell
│                       │       │                    mode. The usershell() function processes user input using
│                       │       │                   fixed-size stack buffers without proper bounds checking.
│                       │       │                   By supplying an overly long input line, an attacker can
│                       │       │                   overflow internal buffers (command, arg, and argv) during
│                       │       │                   input parsing. This results in memory corruption within the
│                       │       │                    stack frame.
│                       │       │                   Successful exploitation may cause a crash or potentially
│                       │       │                   allow arbitrary code execution in the context of the
│                       │       │                   xmlcatalog process.
│                       │       │                   
│                       │       │                   This issue has been fixed in the commit c2e233fc.
│                       │       │                   NOTE:
│                       │       │                   The maintainers of this project did not agree that this
│                       │       │                   issue is a vulnerability and considered it a bug. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-121 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ╰ rocky      : 3 
│                       │       ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98572 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-11979 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2494191 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2528987 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2528989 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2528990 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2528992 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/2529697 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │       │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │       │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │       │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │       │                  ├ [14]: https://cert.pl/en/posts/2026/06/CVE-2026-11979 
│                       │       │                  ├ [15]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [16]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-11979 
│                       │       │                  ├ [17]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-74860 
│                       │       │                  ├ [18]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86140 
│                       │       │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86142 
│                       │       │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86143 
│                       │       │                  ├ [21]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86144 
│                       │       │                  ├ [22]: https://errata.almalinux.org/10/ALSA-2026-98572.html 
│                       │       │                  ├ [23]: https://errata.rockylinux.org/RLSA-2026:98572 
│                       │       │                  ├ [24]: https://gitlab.gnome.org/GNOME/libxml2/-/commit/c2e2
│                       │       │                  │       33fc1b341685fc99621b2768b503f777a72e 
│                       │       │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-11979.html 
│                       │       │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-11979 
│                       │       │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-11979 
│                       │       ├ PublishedDate   : 2026-06-29T14:16:40.593Z 
│                       │       ╰ LastModifiedDate: 2026-10-25T21:10:00.77Z 
│                       ├ [58]  ╭ VulnerabilityID : CVE-2026-86138 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86138 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:aa35fa23a95da92f359e274e12523bbe612fda70051e29917945
│                       │       │                   2eb6ad0744be 
│                       │       ├ Title           : libxml2: libxml2: Arbitrary code execution via heap-based
│                       │       │                   buffer overflow 
│                       │       ├ Description     : In libxml2 before 2.15.4, xmlDictAddQString in dict.c has
│                       │       │                   an integer overflow and resultant heap-based buffer
│                       │       │                   overflow. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-190 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           H/A:L 
│                       │       │                           ╰ V3Score : 6.9 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:71586 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86138 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2528986 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2528987 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2528989 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2528990 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2528992 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/2529697 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2528986 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │       │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │       │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │       │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │       │                  ├ [14]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-74860 
│                       │       │                  ├ [16]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86138 
│                       │       │                  ├ [17]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86140 
│                       │       │                  ├ [18]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86142 
│                       │       │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86143 
│                       │       │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86144 
│                       │       │                  ├ [21]: https://errata.almalinux.org/10/ALSA-2026-71586.html 
│                       │       │                  ├ [22]: https://errata.rockylinux.org/RLSA-2026:71586 
│                       │       │                  ├ [23]: https://github.com/GNOME/libxml2/commit/a4cba4b5b5a8
│                       │       │                  │       c42e155ed42d2d2a44955465a2e4 
│                       │       │                  ├ [24]: https://github.com/GNOME/libxml2/compare/v2.15.3...v
│                       │       │                  │       2.15.4 
│                       │       │                  ├ [25]: https://github.com/advisories/GHSA-v4gg-2cxp-fc23 
│                       │       │                  ├ [26]: https://linux.oracle.com/cve/CVE-2026-86138.html 
│                       │       │                  ├ [27]: https://linux.oracle.com/errata/ELSA-2026-98468.html 
│                       │       │                  ├ [28]: https://nvd.nist.gov/vuln/detail/CVE-2026-86138 
│                       │       │                  ├ [29]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │       │                  ╰ [30]: https://www.cve.org/CVERecord?id=CVE-2026-86138 
│                       │       ├ PublishedDate   : 2026-09-05T05:17:12.6Z 
│                       │       ╰ LastModifiedDate: 2026-09-15T19:40:47.56Z 
│                       ├ [59]  ╭ VulnerabilityID : CVE-2026-86139 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86139 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:e02caae72adf73c66c858531c0f9cc399c40506cef7bb0922d7c
│                       │       │                   bad2e7f8bcf3 
│                       │       ├ Title           : libxml2: libxml2: Integer overflow in xmlURIEscapeStr may
│                       │       │                   lead to arbitrary code execution 
│                       │       ├ Description     : In libxml2 before 2.15.4, xmlURIEscapeStr in uri.c has an
│                       │       │                   integer overflow. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-190 
│                       │       ├ VendorSeverity   ╭ julia : 3 
│                       │       │                  ├ nvd   : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           H/A:L 
│                       │       │                           ╰ V3Score : 6.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86139 
│                       │       │                  ├ [1]: https://github.com/GNOME/libxml2/commit/8edbbdb09f24d
│                       │       │                  │      26a2f900141fddc2b9d014f53b0 
│                       │       │                  ├ [2]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2
│                       │       │                  │      .15.4 
│                       │       │                  ├ [3]: https://github.com/advisories/GHSA-xvw4-gjw8-rw38 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-86139 
│                       │       │                  ├ [5]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-86139 
│                       │       ├ PublishedDate   : 2026-09-05T05:17:12.73Z 
│                       │       ╰ LastModifiedDate: 2026-09-15T19:39:45.267Z 
│                       ├ [60]  ╭ VulnerabilityID : CVE-2026-86140 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86140 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:b0f129ba22f909e74dd87feebf3c8234744ab4cc8658f6df1179
│                       │       │                   7ba2c3c9242b 
│                       │       ├ Title           : libxml2: libxml2: Arbitrary code execution via stack-based
│                       │       │                   buffer overflow in xmlSnprintfElements 
│                       │       ├ Description     : In libxml2 before 2.15.4, xmlSnprintfElements in valid.c
│                       │       │                   has a strcat stack-based buffer overflow. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-121 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 3 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 3 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           H/A:H 
│                       │       │                           ╰ V3Score : 7.4 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98572 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86140 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2494191 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2528987 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2528989 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2528990 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2528992 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/2529697 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │       │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │       │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │       │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │       │                  ├ [14]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-11979 
│                       │       │                  ├ [16]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-74860 
│                       │       │                  ├ [17]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86140 
│                       │       │                  ├ [18]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86142 
│                       │       │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86143 
│                       │       │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86144 
│                       │       │                  ├ [21]: https://errata.almalinux.org/10/ALSA-2026-98572.html 
│                       │       │                  ├ [22]: https://errata.rockylinux.org/RLSA-2026:98572 
│                       │       │                  ├ [23]: https://github.com/GNOME/libxml2/commit/d1686f91dbda
│                       │       │                  │       141a752200419d35639fd6b38340 
│                       │       │                  ├ [24]: https://github.com/GNOME/libxml2/compare/v2.15.3...v
│                       │       │                  │       2.15.4 
│                       │       │                  ├ [25]: https://github.com/advisories/GHSA-6wmc-mmch-49h7 
│                       │       │                  ├ [26]: https://linux.oracle.com/cve/CVE-2026-86140.html 
│                       │       │                  ├ [27]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │       │                  ├ [28]: https://nvd.nist.gov/vuln/detail/CVE-2026-86140 
│                       │       │                  ├ [29]: https://ubuntu.com/security/notices/USN-8787-1 
│                       │       │                  ╰ [30]: https://www.cve.org/CVERecord?id=CVE-2026-86140 
│                       │       ├ PublishedDate   : 2026-09-05T05:17:12.877Z 
│                       │       ╰ LastModifiedDate: 2026-09-15T19:39:17.01Z 
│                       ├ [61]  ╭ VulnerabilityID : CVE-2026-86142 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86142 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:709716af0535e9520f054508f243a88f21505399f81b53f1c994
│                       │       │                   7804b6e9ab8d 
│                       │       ├ Title           : libxml2: libxml2: Heap-based buffer overflow in xmlXPtrEval
│                       │       │                    due to xpointer length saturation 
│                       │       ├ Description     : In libxml2 before 2.15.4, there is a heap-based buffer
│                       │       │                   overflow in xmlXPtrEvalXPtrPart because of xmlXPtrEval
│                       │       │                   xpointer length saturation. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-122 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           H/A:L 
│                       │       │                           ╰ V3Score : 6.9 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98572 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86142 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2494191 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2528987 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2528989 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2528990 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2528992 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/2529697 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │       │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │       │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │       │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │       │                  ├ [14]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-11979 
│                       │       │                  ├ [16]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-74860 
│                       │       │                  ├ [17]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86140 
│                       │       │                  ├ [18]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86142 
│                       │       │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86143 
│                       │       │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86144 
│                       │       │                  ├ [21]: https://errata.almalinux.org/10/ALSA-2026-98572.html 
│                       │       │                  ├ [22]: https://errata.rockylinux.org/RLSA-2026:98572 
│                       │       │                  ├ [23]: https://github.com/GNOME/libxml2/commit/6b3a736c0edc
│                       │       │                  │       74ceec3d82f5252499d7911b3a58 
│                       │       │                  ├ [24]: https://github.com/GNOME/libxml2/compare/v2.15.3...v
│                       │       │                  │       2.15.4 
│                       │       │                  ├ [25]: https://github.com/advisories/GHSA-499q-6rmh-w6p7 
│                       │       │                  ├ [26]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/
│                       │       │                  │       1113 
│                       │       │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-86142.html 
│                       │       │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │       │                  ├ [29]: https://nvd.nist.gov/vuln/detail/CVE-2026-86142 
│                       │       │                  ├ [30]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │       │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-86142 
│                       │       ├ PublishedDate   : 2026-09-05T05:17:13.133Z 
│                       │       ╰ LastModifiedDate: 2026-09-15T19:35:48.663Z 
│                       ├ [62]  ╭ VulnerabilityID : CVE-2026-86143 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86143 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:f3d7b4bf1f0f3cbb7bb7c97340074ddb356d600735d216258043
│                       │       │                   1154c93cdfe0 
│                       │       ├ Title           : libxml2: libxml2: Data integrity issues due to integer
│                       │       │                   overflow in write callbacks 
│                       │       ├ Description     : In xmlIO in libxml2 before 2.15.4, an inconsistency in
│                       │       │                   xmlOutputWriteCallback and xmlBufUse causes negative
│                       │       │                   lengths to reach write callbacks, aka a lack of a check for
│                       │       │                    integer overflow before calling writecallback. This has
│                       │       │                   security relevance for many types of uses of that length
│                       │       │                   value within a callback. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-192 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:L 
│                       │       │                  │        ╰ V3Score : 7.3 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:L 
│                       │       │                  │        ╰ V3Score : 7.3 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           H/A:L 
│                       │       │                           ╰ V3Score : 6.9 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98572 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86143 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2494191 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2528987 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2528989 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2528990 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2528992 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/2529697 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │       │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │       │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │       │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │       │                  ├ [14]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-11979 
│                       │       │                  ├ [16]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-74860 
│                       │       │                  ├ [17]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86140 
│                       │       │                  ├ [18]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86142 
│                       │       │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86143 
│                       │       │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86144 
│                       │       │                  ├ [21]: https://errata.almalinux.org/10/ALSA-2026-98572.html 
│                       │       │                  ├ [22]: https://errata.rockylinux.org/RLSA-2026:98572 
│                       │       │                  ├ [23]: https://github.com/GNOME/libxml2/commit/90f293ba74d2
│                       │       │                  │       8b1d570920382e707586f68ebf35 
│                       │       │                  ├ [24]: https://github.com/GNOME/libxml2/compare/v2.15.3...v
│                       │       │                  │       2.15.4 
│                       │       │                  ├ [25]: https://github.com/advisories/GHSA-r2q6-6v35-773j 
│                       │       │                  ├ [26]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/
│                       │       │                  │       1111 
│                       │       │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-86143.html 
│                       │       │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │       │                  ├ [29]: https://nvd.nist.gov/vuln/detail/CVE-2026-86143 
│                       │       │                  ├ [30]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │       │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-86143 
│                       │       ├ PublishedDate   : 2026-09-05T05:17:13.27Z 
│                       │       ╰ LastModifiedDate: 2026-09-15T19:31:15.857Z 
│                       ├ [63]  ╭ VulnerabilityID : CVE-2026-86144 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r3 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86144 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:c75850bb9b7e3daa2065c66d4edfdd5f02893ef8e580cf6cbbe2
│                       │       │                   27b5bcfc14e2 
│                       │       ├ Title           : libxml2: libxml2: Information disclosure, SSRF, or denial
│                       │       │                   of service due to improper parseFlags propagation. 
│                       │       ├ Description     : In xinclude in libxml2 before 2.15.4, xmlXIncludeProcess
│                       │       │                   and xmlXIncludeProcessTree do not propagate parseFlags.
│                       │       │                   This has security relevance for, for example, the
│                       │       │                   XML_PARSE_NONET flag, if (without it) a custom resource
│                       │       │                   loader accesses the internet and triggers XML external
│                       │       │                   entity injection, SSRF, or a denial of service (e.g., for
│                       │       │                   an attacker-controlled internet resource that is
│                       │       │                   intentionally slow). 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-669 
│                       │       ├ VendorSeverity   ╭ alma       : 3 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ julia      : 3 
│                       │       │                  ├ nvd        : 3 
│                       │       │                  ├ oracle-oval: 3 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 3 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           H/A:H 
│                       │       │                  │        ╰ V3Score : 7.8 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:C/C:L/I:
│                       │       │                           │           L/A:L 
│                       │       │                           ╰ V3Score : 5.6 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98572 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-86144 
│                       │       │                  ├ [2] : https://bugzilla.redhat.com/2494191 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2528987 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2528989 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/2528990 
│                       │       │                  ├ [6] : https://bugzilla.redhat.com/2528992 
│                       │       │                  ├ [7] : https://bugzilla.redhat.com/2529697 
│                       │       │                  ├ [8] : https://bugzilla.redhat.com/show_bug.cgi?id=2494191 
│                       │       │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2528987 
│                       │       │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2528989 
│                       │       │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2528990 
│                       │       │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2528992 
│                       │       │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2529697 
│                       │       │                  ├ [14]: https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-11979 
│                       │       │                  ├ [16]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-74860 
│                       │       │                  ├ [17]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86140 
│                       │       │                  ├ [18]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86142 
│                       │       │                  ├ [19]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86143 
│                       │       │                  ├ [20]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-86144 
│                       │       │                  ├ [21]: https://errata.almalinux.org/10/ALSA-2026-98572.html 
│                       │       │                  ├ [22]: https://errata.rockylinux.org/RLSA-2026:98572 
│                       │       │                  ├ [23]: https://github.com/GNOME/libxml2/commit/b63cd517afec
│                       │       │                  │       b76582dd9488c55e54ceaf50de61 
│                       │       │                  ├ [24]: https://github.com/GNOME/libxml2/compare/v2.15.3...v
│                       │       │                  │       2.15.4 
│                       │       │                  ├ [25]: https://github.com/advisories/GHSA-h6w8-m27h-f268 
│                       │       │                  ├ [26]: https://linux.oracle.com/cve/CVE-2026-86144.html 
│                       │       │                  ├ [27]: https://linux.oracle.com/errata/ELSA-2026-98572.html 
│                       │       │                  ├ [28]: https://nvd.nist.gov/vuln/detail/CVE-2026-86144 
│                       │       │                  ├ [29]: https://ubuntu.com/security/notices/USN-8910-1 
│                       │       │                  ╰ [30]: https://www.cve.org/CVERecord?id=CVE-2026-86144 
│                       │       ├ PublishedDate   : 2026-09-05T05:17:13.407Z 
│                       │       ╰ LastModifiedDate: 2026-09-15T19:20:15.06Z 
│                       ├ [64]  ╭ VulnerabilityID : CVE-2026-0990 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-0990 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:fb8972fa6ae46330b4c46282b23465e8de7859d3cb472d1d5bdb
│                       │       │                   e843b3be3760 
│                       │       ├ Title           : libxml2: libxml2: Denial of Service via uncontrolled
│                       │       │                   recursion in XML catalog processing 
│                       │       ├ Description     : A flaw was found in libxml2, an XML parsing library. This
│                       │       │                   uncontrolled recursion vulnerability occurs in the
│                       │       │                   xmlCatalogXMLResolveURI function when an XML catalog
│                       │       │                   contains a delegate URI entry that references itself. A
│                       │       │                   remote attacker could exploit this configuration-dependent
│                       │       │                   issue by providing a specially crafted XML catalog, leading
│                       │       │                    to infinite recursion and call stack exhaustion. This
│                       │       │                   ultimately results in a segmentation fault, causing a
│                       │       │                   Denial of Service (DoS) by crashing affected
│                       │       │                   applications. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-674 
│                       │       ├ VendorSeverity   ╭ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ cbl-mariner: 2 
│                       │       │                  ├ julia      : 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 5.9 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:7519 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-0990 
│                       │       │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2429959 
│                       │       │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1018 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-0990 
│                       │       │                  ├ [5]: https://ubuntu.com/security/notices/USN-7974-1 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-0990 
│                       │       ├ PublishedDate   : 2026-01-15T15:15:52.503Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T10:17:36.157Z 
│                       ├ [65]  ╭ VulnerabilityID : CVE-2026-1757 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r5 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-1757 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:b84d8b9b92570e0a417934b24bdebb505519d09b19038db1639d
│                       │       │                   b5dea0ba4e17 
│                       │       ├ Title           : libxml2: Memory Leak Leading to Local Denial of Service in
│                       │       │                   xmllint Interactive Shell 
│                       │       ├ Description     : A flaw was identified in the interactive shell of the
│                       │       │                   xmllint utility, part of the libxml2 project, where memory
│                       │       │                   allocated for user input is not properly released under
│                       │       │                   certain conditions. When a user submits input consisting
│                       │       │                   only of whitespace, the program skips command execution but
│                       │       │                    fails to free the allocated buffer. Repeating this action
│                       │       │                   causes memory to continuously accumulate. Over time, this
│                       │       │                   can exhaust system memory and terminate the xmllint
│                       │       │                   process, creating a denial-of-service condition on the
│                       │       │                   local system. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-401 
│                       │       ├ VendorSeverity   ╭ amazon: 1 
│                       │       │                  ├ photon: 2 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 1 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 6.2 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:7519 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-1757 
│                       │       │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2435940 
│                       │       │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1009 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-1757 
│                       │       │                  ├ [5]: https://ubuntu.com/security/notices/USN-8460-1 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-1757 
│                       │       ├ PublishedDate   : 2026-02-02T13:15:58.58Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T11:17:19.123Z 
│                       ├ [66]  ╭ VulnerabilityID : CVE-2026-86137 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86137 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:6a5143e9248af718e2e4813be162d8fe58ad9cf7632af4c9230b
│                       │       │                   30af1e3175cd 
│                       │       ├ Title           : libxml2: libxml2: Denial of Service via out-of-bounds read
│                       │       │                   in xmlFAParsePosCharGroup 
│                       │       ├ Description     : In libxml2 before 2.15.4, xmlFAParsePosCharGroup has an
│                       │       │                   out-of-bounds read, aka an out-of-bounds read in the NXT
│                       │       │                   macro in xmlregexp. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-125 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 1 
│                       │       │                  ├ julia : 2 
│                       │       │                  ├ nvd   : 2 
│                       │       │                  ├ photon: 2 
│                       │       │                  ╰ redhat: 1 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:L 
│                       │       │                  │        ╰ V3Score : 6.1 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:L 
│                       │       │                  │        ╰ V3Score : 6.1 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 2.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86137 
│                       │       │                  ├ [1]: https://github.com/GNOME/libxml2/commit/76fe08d97de88
│                       │       │                  │      bfaef2f7d5cd27f11954cc5bee2 
│                       │       │                  ├ [2]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2
│                       │       │                  │      .15.4 
│                       │       │                  ├ [3]: https://github.com/advisories/GHSA-cq7w-3xjv-g47g 
│                       │       │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1
│                       │       │                  │      099 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-86137 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-86137 
│                       │       ├ PublishedDate   : 2026-09-05T05:17:11.49Z 
│                       │       ╰ LastModifiedDate: 2026-09-15T19:46:11.827Z 
│                       ├ [67]  ╭ VulnerabilityID : CVE-2026-0989 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r5 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-0989 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:dd689ebba27aa0105786bd4323778fb044eab0925e13f580c48c
│                       │       │                   daa5ac5d1516 
│                       │       ├ Title           : libxml2: Unbounded RelaxNG Include Recursion Leading to
│                       │       │                   Stack Overflow 
│                       │       ├ Description     : A flaw was identified in the RelaxNG parser of libxml2
│                       │       │                   related to how external schema inclusions are handled. The
│                       │       │                   parser does not enforce a limit on inclusion depth when
│                       │       │                   resolving nested <include> directives. Specially crafted or
│                       │       │                    overly complex schemas can cause excessive recursion
│                       │       │                   during parsing. This may lead to stack exhaustion and
│                       │       │                   application crashes, creating a denial-of-service risk. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-674 
│                       │       ├ VendorSeverity   ╭ amazon: 1 
│                       │       │                  ├ azure : 1 
│                       │       │                  ├ julia : 1 
│                       │       │                  ├ photon: 1 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:L 
│                       │       │                  │        ╰ V3Score : 3.7 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:7519 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-0989 
│                       │       │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2429933 
│                       │       │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/998 
│                       │       │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/merge_reques
│                       │       │                  │      ts/374 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-0989 
│                       │       │                  ├ [6]: https://ubuntu.com/security/notices/USN-7974-1 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-0989 
│                       │       ├ PublishedDate   : 2026-01-15T15:15:52.35Z 
│                       │       ╰ LastModifiedDate: 2026-11-25T16:17:32.657Z 
│                       ├ [68]  ╭ VulnerabilityID : CVE-2026-0992 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-0992 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:7846ae8b3ee7703f433915e6df1ecf0a7b7fe25d6db38e1221f1
│                       │       │                   5171c5b21e56 
│                       │       ├ Title           : libxml2: libxml2: Denial of Service via crafted XML catalogs 
│                       │       ├ Description     : A flaw was found in the libxml2 library. This uncontrolled
│                       │       │                   resource consumption vulnerability occurs when processing
│                       │       │                   XML catalogs that contain repeated <nextCatalog> elements
│                       │       │                   pointing to the same downstream catalog. A remote attacker
│                       │       │                   can exploit this by supplying crafted catalogs, causing the
│                       │       │                    parser to redundantly traverse catalog chains. This leads
│                       │       │                   to excessive CPU consumption and degrades application
│                       │       │                   availability, resulting in a denial-of-service condition.[
│                       │       │                   m 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-400 
│                       │       ├ VendorSeverity   ╭ amazon     : 2 
│                       │       │                  ├ azure      : 1 
│                       │       │                  ├ cbl-mariner: 1 
│                       │       │                  ├ julia      : 1 
│                       │       │                  ├ photon     : 1 
│                       │       │                  ├ redhat     : 1 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:L 
│                       │       │                  │        ╰ V3Score : 2.9 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 2.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:7519 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-0992 
│                       │       │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2429975 
│                       │       │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1019 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-0992 
│                       │       │                  ├ [5]: https://ubuntu.com/security/notices/USN-7974-1 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-0992 
│                       │       ├ PublishedDate   : 2026-01-15T15:15:52.657Z 
│                       │       ╰ LastModifiedDate: 2026-11-25T16:17:32.9Z 
│                       ├ [69]  ╭ VulnerabilityID : CVE-2026-86141 
│                       │       ├ PkgID           : libxml2@2.13.9-r2 
│                       │       ├ PkgName         : libxml2 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libxml2@2.13.9-r2?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : b9ded0745aa17ecb 
│                       │       ├ InstalledVersion: 2.13.9-r2 
│                       │       ├ FixedVersion    : 2.13.9-r4 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ SeveritySource  : nvd 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86141 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:c83cf28ea4f20246b07ba88b28fd6eba14602ad31da3dd14e9ae
│                       │       │                   47f9e0ad1738 
│                       │       ├ Title           : libxml2: libxml2: Denial of Service due to NULL pointer
│                       │       │                   dereference in xmlRegNewParserCtxt 
│                       │       ├ Description     : xmlregexp in libxml2 before 2.15.4 has a NULL pointer
│                       │       │                   dereference in xmlRegNewParserCtxt after a strdup failure,
│                       │       │                   i.e., it does not calculate a string length after NULL
│                       │       │                   checking. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-252 
│                       │       ├ VendorSeverity   ╭ julia : 1 
│                       │       │                  ├ nvd   : 1 
│                       │       │                  ├ photon: 1 
│                       │       │                  ╰ redhat: 1 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:L 
│                       │       │                  │        ╰ V3Score : 3.3 
│                       │       │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:L 
│                       │       │                  │        ╰ V3Score : 3.3 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 2.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86141 
│                       │       │                  ├ [1]: https://github.com/GNOME/libxml2/commit/e89a8aae4c9b4
│                       │       │                  │      0cdafcf66b3f9e57c62db37bb55 
│                       │       │                  ├ [2]: https://github.com/GNOME/libxml2/compare/v2.15.3...v2
│                       │       │                  │      .15.4 
│                       │       │                  ├ [3]: https://github.com/advisories/GHSA-7g6w-jj32-qj92 
│                       │       │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1
│                       │       │                  │      107 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-86141 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-86141 
│                       │       ├ PublishedDate   : 2026-09-05T05:17:13.007Z 
│                       │       ╰ LastModifiedDate: 2026-09-15T19:37:41.44Z 
│                       ├ [70]  ╭ VulnerabilityID : CVE-2026-107494 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:8c5eb0352f9b0af3c2e97d1d296ad71ab1b6e925a9cdc66435ca
│                       │       │                   dd4d965b7e9e 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC
│                       │       │                   frame queueing 
│                       │       ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │       │                    frame also for
│                       │       │                   retransmitted NEW_CONNECTION_ID frames. This allows a
│                       │       │                   remote malicious
│                       │       │                   QUIC stack to queue an unlimited number of
│                       │       │                   RETIRE_CONNECTION_ID frames.
│                       │       │                   
│                       │       │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │       │                    out-of-memory
│                       │       │                   condition causing a Denial of Service.
│                       │       │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │       │                   Throttling
│                       │       │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │       │                   complete. It
│                       │       │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │       │                   frame. The QUIC
│                       │       │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │       │                   frame for every
│                       │       │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │       │                    was no limit
│                       │       │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │       │                   This issue allows a malicious remote QUIC stack to trigger
│                       │       │                   an unbounded
│                       │       │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │       │                   condition.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS module is not affected as the QUIC implementation
│                       │       │                   is outside the
│                       │       │                   OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-770 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 3 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │       │                  │      bdbf589bfec917e47598c1b21ddd3 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │       │                  │      73109ac86ad98ce42354c60499d1d 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │       │                  │      e8f81cef0e50cbbecdfad4d377849 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33544 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [71]  ╭ VulnerabilityID : CVE-2026-124709 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:23292340bcacf16592359abe5f9c0495254d836f0f32080351a6
│                       │       │                   5e936acecf10 
│                       │       ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │       │                    stream handling 
│                       │       ├ Description     : Issue summary: A QUIC server that rejects a stream opened
│                       │       │                   by the peer may
│                       │       │                   retain that stream's state for the lifetime of the
│                       │       │                   connection if the peer
│                       │       │                   resets the stream before the rejection is signalled, even
│                       │       │                   though the peer's
│                       │       │                   stream credit is returned.
│                       │       │                   
│                       │       │                   Impact summary: A remote client that completes a QUIC
│                       │       │                   handshake can repeatedly
│                       │       │                   open and reset streams, causing server memory to grow
│                       │       │                   without bound until the
│                       │       │                   process runs out of memory and every connection on it is
│                       │       │                   lost. This is a
│                       │       │                   Denial of Service.
│                       │       │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │       │                   Lifetime
│                       │       │                   Description: QUIC servers track each stream the peer opens.
│                       │       │                    When the incoming
│                       │       │                   stream policy rejects a stream, OpenSSL schedules a
│                       │       │                   STOP_SENDING frame, marks
│                       │       │                   the stream deleted and returns the peer's stream credit. A
│                       │       │                   deleted stream is
│                       │       │                   collected only once its receive part is fully drained,
│                       │       │                   which for a rejected
│                       │       │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │       │                    peer sends
│                       │       │                   RESET_STREAM first, the reset cancels the pending
│                       │       │                   STOP_SENDING, so it is never
│                       │       │                   sent or acknowledged and the stream is never collected.
│                       │       │                   The default configuration reaches this path. Once a
│                       │       │                   connection has a default
│                       │       │                   stream, meaning the application has read from or written to
│                       │       │                    the connection as
│                       │       │                   the tutorial server does, the effective incoming stream
│                       │       │                   policy rejects streams
│                       │       │                   the application does not accept. Applications that set the
│                       │       │                   REJECT policy
│                       │       │                   explicitly are affected too.
│                       │       │                   Each retained stream costs about 300 bytes, and the peer's
│                       │       │                   stream credit
│                       │       │                   window paces how quickly they accumulate. A client that
│                       │       │                   keeps the connection
│                       │       │                   open and keeps opening and resetting streams grows server
│                       │       │                   memory without
│                       │       │                   bound. The severity is Low because growth is slow, needs a
│                       │       │                   long-lived
│                       │       │                   connection, and causes no memory corruption or disclosure.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-401 
│                       │       ├ VendorSeverity   ╭ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 3 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │       │                  │      f158fbb13bfbd572a33dbdbf290d2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/ead311df103
│                       │       │                  │      7e7994a6d86c7e862d71ad59c52c7 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │       │                  │      046741479482c51cec815839e1b05 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │       ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [72]  ╭ VulnerabilityID : CVE-2026-107496 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:9c18cd13d503954195611362604183ca7183fe79b690b8a27204
│                       │       │                   9e725a1fa16c 
│                       │       ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │       │                   certificate in CMS encryption 
│                       │       ├ Description     : Issue summary: Encrypting a CMS message to an EC
│                       │       │                   certificate whose group order
│                       │       │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │       │                   indefinitely.
│                       │       │                   
│                       │       │                   Impact summary: An attacker able to supply the recipient
│                       │       │                   certificate to an
│                       │       │                   application performing CMS encryption can cause that
│                       │       │                   application to loop
│                       │       │                   indefinitely, consuming CPU and resulting in Denial of
│                       │       │                   Service.
│                       │       │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │       │                   ('Infinite Loop')
│                       │       │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │       │                   message to one or
│                       │       │                   more recipient certificates and, for an EC recipient,
│                       │       │                   generate an ephemeral
│                       │       │                   key in the recipient's group. If the certificate declares a
│                       │       │                    group order of 1,
│                       │       │                   random scalar generation can only produce zero. The key
│                       │       │                   generation routine
│                       │       │                   then retries without limit while waiting for a nonzero
│                       │       │                   private scalar, so the
│                       │       │                   call never returns.
│                       │       │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │       │                   path. An application
│                       │       │                   is exposed only if it calls CMS_encrypt() or
│                       │       │                   CMS_encrypt_ex() with a recipient
│                       │       │                   certificate whose EC parameters are attacker-controlled.
│                       │       │                   Certificates with
│                       │       │                   normal EC group orders do not trigger the loop.
│                       │       │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │       │                   default builds.
│                       │       │                   These versions are affected only when configured with the
│                       │       │                   enable-ec_explicit_curves option.
│                       │       │                   The result is a hang that consumes a CPU core until the
│                       │       │                   process is
│                       │       │                   interrupted, a Denial of Service. The severity is Low
│                       │       │                   because the attacker
│                       │       │                   must supply the recipient certificate and the application
│                       │       │                   must choose to
│                       │       │                   encrypt to it; ordinary CMS encryption to trusted
│                       │       │                   recipients is unaffected.
│                       │       │                   The fix makes EC key generation fail when the group has no
│                       │       │                   valid nonzero
│                       │       │                   private scalar, instead of retrying indefinitely.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │       │                    The FIPS provider
│                       │       │                   does not support arbitrary explicit EC domain parameters,
│                       │       │                   so an order-1 group
│                       │       │                   is rejected during key import before the vulnerable key
│                       │       │                   generation path is
│                       │       │                   reached. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-835 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │       │                  │      cdff1b116eead6747718e6e729ad2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │       │                  │      bf5a047bc1c4faef65f80f7987366 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │       │                  │      1f86d2a2782a8b693926bb67b59e7 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │       ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [73]  ╭ VulnerabilityID : CVE-2026-121482 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:54c712c2ed600bdf663a4898c32fe02a63412d5f3cf298e40c36
│                       │       │                   85c97ac3ec08 
│                       │       ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │       │                   PKCS#7 SignedData message 
│                       │       ├ Description     : Issue summary: Verifying a maliciously crafted CMS or
│                       │       │                   PKCS#7 SignedData
│                       │       │                   message with CRL checking enabled may consume excessive CPU
│                       │       │                    time, growing with
│                       │       │                   the square of the message size.
│                       │       │                   
│                       │       │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │       │                   SignedData message
│                       │       │                   to an application that verifies it with CRL checking
│                       │       │                   enabled can occupy a CPU
│                       │       │                   core for seconds to minutes, causing Denial of Service.
│                       │       │                   Applications that
│                       │       │                   leave CRL checking disabled are not affected.
│                       │       │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │       │                   Description: With CRL checking enabled, OpenSSL compares
│                       │       │                   each CRL distribution
│                       │       │                   point of a certificate against the issuing distribution
│                       │       │                   point of every
│                       │       │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │       │                   point, the full name
│                       │       │                   is the CRL issuer name with the relative name appended.
│                       │       │                   Since the change that
│                       │       │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │       │                   full name for each
│                       │       │                   candidate CRL and frees it again.
│                       │       │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │       │                   points and the
│                       │       │                   candidate CRLs from the message, and this scoring runs
│                       │       │                   before any signature is
│                       │       │                   checked. An application is exposed only if it sets
│                       │       │                   X509_V_FLAG_CRL_CHECK on
│                       │       │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │       │                   checking is off by
│                       │       │                   default. In TLS the CRLs come from the local store, so a
│                       │       │                   peer controls only
│                       │       │                   the distribution point count.
│                       │       │                   The cost grows with the product of the distribution point
│                       │       │                   count, the CRL count
│                       │       │                   and the issuer name length, all chosen by the message
│                       │       │                   author; a few hundred
│                       │       │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │       │                   Verification still fails
│                       │       │                   as it should, with no crash, no incorrect result and no
│                       │       │                   memory growth.
│                       │       │                   Requiring CRL checking is what limits the severity.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ╭ [0]: CWE-407 
│                       │       │                  ╰ [1]: CWE-400 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │       │                  │      a17437fb75545f33e4fc56e9d41f6 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │       │                  │      1a834b370b69ab321b8ffdfac23aa 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │       │                  │      3e86f5ed94d02275f1c31cf68afb3 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33546 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [74]  ╭ VulnerabilityID : CVE-2026-84786 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:d4c277492b62a57192020fef180595108d62255dc5f03148e21d
│                       │       │                   4259c1f9a23e 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │       │                   dereference during DANE TLSA record processing 
│                       │       ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │       │                   dereferencing a NULL
│                       │       │                   pointer when processing an unusual combination of
│                       │       │                   certificate and TLSA
│                       │       │                   records.
│                       │       │                   
│                       │       │                   Impact summary: The impact is limited to a client crash
│                       │       │                   (potential Denial
│                       │       │                   of Service).
│                       │       │                   CWE: CWE-476: NULL Pointer Dereference
│                       │       │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │       │                   records with at
│                       │       │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │       │                   the DANE-TA(2)
│                       │       │                   usage may crash by dereferencing a NULL pointer if the
│                       │       │                   server claims a trusted
│                       │       │                   CA's certificate to be its end-entity certificate and has
│                       │       │                   an unusual mix of
│                       │       │                   associated TLSA records.
│                       │       │                   DANE SMTP clients should not be affected since only the
│                       │       │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │       │                   applicable
│                       │       │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │       │                   while the Exim
│                       │       │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │       │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │       │                    is also
│                       │       │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │       │                   Only applications that support combining the DANE PKI with
│                       │       │                   a traditional PKI
│                       │       │                   are potentially affected.  A DANE-enabled browser or
│                       │       │                   similar, that uses
│                       │       │                   OpenSSL's DANE API could be affected.
│                       │       │                   FIPS impact: no
│                       │       │                   The DANE API is outside the FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-476 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:H 
│                       │       │                           ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │       │                  │      b8588b0d40edcc045fd633e93f0c2 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │       │                  │      27330a42f5f116a4e125b13bdcfef 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │       │                  │      3be48afdaced3aeef243dc1566aab 
│                       │       │                  ├ [5]: https://github.com/openssl/openssl/pull/33634 
│                       │       │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │       │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │       ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [75]  ╭ VulnerabilityID : CVE-2026-95691 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:befecc26a03802c90c7618fcc53bc85d57db79e9723834bb4feb
│                       │       │                   467a348f2c5c 
│                       │       ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │       │                   CRYPTO frame processing 
│                       │       ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can
│                       │       │                   release packet storage
│                       │       │                   while the TLS record layer retains a direct pointer into
│                       │       │                   that storage causing
│                       │       │                   use after free.
│                       │       │                   
│                       │       │                   Impact summary: A malicious QUIC server can cause a
│                       │       │                   heap-use-after-free read
│                       │       │                   in the OpenSSL QUIC client. The server can also identify
│                       │       │                   one allocator-adjacent
│                       │       │                   byte through the client's protected Handshake response.
│                       │       │                   CWE: CWE-416: Use After Free
│                       │       │                   Description: During CRYPTO stream processing, a pointer
│                       │       │                   into the first frame's
│                       │       │                   memory on the stream is lent to the TLS handshake
│                       │       │                   processing. The memory
│                       │       │                   must remain stable until it is processed and released.
│                       │       │                   However the processing
│                       │       │                   of retransmitted CRYPTO frames could release the memory if
│                       │       │                   the retransmitted
│                       │       │                   frame fully overlapped the existing frame. This then causes
│                       │       │                    use-after-free read
│                       │       │                   when the TLS handshake processing continues.
│                       │       │                   The use-after-free read can lead to a Denial-of-Service of
│                       │       │                   the client
│                       │       │                   application or a minor leak of information about the heap
│                       │       │                   memory contents
│                       │       │                   that might be overwritten with other data, subsequently
│                       │       │                   allocated by
│                       │       │                   the application, to the peer.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS module is not affected as the QUIC implementation
│                       │       │                   is outside of
│                       │       │                   the OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-416 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 8.1 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 5.4 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │       │                  │      c2ddba336bb4a00be9ebabd84c2a1 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │       │                  │      989b29db5a3d7efdb4c285deaf386 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/f6244675833
│                       │       │                  │      e097c2429a40d1b206d95385bd42f 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [76]  ╭ VulnerabilityID : CVE-2026-95692 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:e2ade7eb5b7d77843bb0027c8a8a0a283fc1ecf8bcd3acbabe78
│                       │       │                   f99a350b8569 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │       │                   in AES-GCM-SIV 
│                       │       ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │       │                   expected nonce
│                       │       │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │       │                   out-of-bounds read.
│                       │       │                   Supplying a longer IV is silently truncated instead of
│                       │       │                   rejected.
│                       │       │                   
│                       │       │                   Impact summary: An application passing a caller-supplied IV
│                       │       │                    of the wrong
│                       │       │                   length may crash or read beyond its buffer. Because
│                       │       │                   trailing IV bytes are
│                       │       │                   ignored, an attacker who knows one message and tag may
│                       │       │                   forge messages under a
│                       │       │                   different IV.
│                       │       │                   CWE: CWE-125: Out-of-bounds Read
│                       │       │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │       │                   nonce into its
│                       │       │                   internal state using a copy whose length is taken from the
│                       │       │                   expected nonce size
│                       │       │                   rather than from the length the caller actually provided.
│                       │       │                   When the caller
│                       │       │                   passes a shorter IV, the copy reads past the end of the
│                       │       │                   caller's buffer;
│                       │       │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │       │                    through
│                       │       │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │       │                   caller passes a
│                       │       │                   longer IV, the implementation silently discards the
│                       │       │                   trailing bytes instead of
│                       │       │                   rejecting the length.
│                       │       │                   The truncation breaks the binding between the IV and the
│                       │       │                   computed
│                       │       │                   authentication tag. An attacker who has observed a message
│                       │       │                   and its tag under
│                       │       │                   one IV can produce a message and tag that verify under a
│                       │       │                   different IV whose
│                       │       │                   first bytes match, since the surplus bytes never influence
│                       │       │                   the computation.
│                       │       │                   The message itself is unchanged, so this is a failure of IV
│                       │       │                    commitment rather
│                       │       │                   than a classic existential forgery.
│                       │       │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │       │                   equivalent provider
│                       │       │                   cipher initialization) with an IV length other than the
│                       │       │                   standard 12 bytes for
│                       │       │                   AES-GCM-SIV are affected. The severity is limited because
│                       │       │                   the out-of-bounds
│                       │       │                   read is small and attacker-controlled only in length, and
│                       │       │                   the forgery requires
│                       │       │                   an unusual IV length choice by the application.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules are not affected by this issue, as
│                       │       │                   AES-GCM-SIV is not an
│                       │       │                   approved algorithm. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-125 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 2 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:N 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:L 
│                       │       │                           ╰ V3Score : 4.8 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │       │                  │      ef8d9dd2ef5b3e2d1c021a221b116 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/510872388f5
│                       │       │                  │      d145cf870868b3d288a23822cb776 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │       │                  │      f3be1b22fb1551bd0bfcff4f29613 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [77]  ╭ VulnerabilityID : CVE-2026-107493 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:18bcfb7bd34976e4d57e951626ad462eeb9cda9143ac3ba15afc
│                       │       │                   92a7bde73275 
│                       │       ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │       │                   in PEM_X509_INFO_read_bio_ex 
│                       │       ├ Description     : Issue summary: When an application passes a stack to
│                       │       │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │       │                   fails,
│                       │       │                   OpenSSL frees every entry in the stack, both the old ones
│                       │       │                   and any new
│                       │       │                   ones, but leaves them in the stack.
│                       │       │                   
│                       │       │                   Impact summary: An application that passes an existing
│                       │       │                   stack to
│                       │       │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │       │                   failed read may
│                       │       │                   use memory that was already freed. This can cause a crash
│                       │       │                   or, in
│                       │       │                   principle, memory corruption. Malformed PEM data can make
│                       │       │                   the read fail,
│                       │       │                   but only applications that pass an existing stack are
│                       │       │                   affected, and
│                       │       │                   OpenSSL itself does not do this.
│                       │       │                   CWE: CWE-416: Use After Free
│                       │       │                   Description: PEM_X509_INFO_read_bio_ex() reads
│                       │       │                   certificates, CRLs and
│                       │       │                   private keys from PEM data and adds them to a stack of
│                       │       │                   X509_INFO
│                       │       │                   structures. If the application passes a stack that is not
│                       │       │                   NULL, the
│                       │       │                   function adds the new entries to it and must leave the
│                       │       │                   entries that are
│                       │       │                   already there unchanged.
│                       │       │                   If reading fails, the function frees every entry in the
│                       │       │                   stack. This
│                       │       │                   includes the entries that were there before the call, and
│                       │       │                   the entries
│                       │       │                   added by the call. It does not remove these entries from
│                       │       │                   the stack, so
│                       │       │                   the stack keeps pointers to freed memory. The failure can
│                       │       │                   happen at any
│                       │       │                   point, even before any entry was added. A PEM item with
│                       │       │                   invalid content
│                       │       │                   is enough.  This also happens if the stack was empty:
│                       │       │                   entries added
│                       │       │                   before the failure are freed but stay in the stack.
│                       │       │                   An application that then reads or frees the stack will use
│                       │       │                   memory that
│                       │       │                   was already freed. This can crash the application or, in
│                       │       │                   principle,
│                       │       │                   corrupt memory.
│                       │       │                   Only applications that pass a stack that is not NULL are
│                       │       │                   affected.
│                       │       │                   OpenSSL itself never does this. Its own callers, including
│                       │       │                   the code that
│                       │       │                   TLS uses to load CA certificates, always pass NULL. When
│                       │       │                   the stack is
│                       │       │                   NULL, the function frees only the entries that it created
│                       │       │                   itself, which
│                       │       │                   is safe. We expect that very few applications pass an
│                       │       │                   existing stack. An
│                       │       │                   attacker can make the read fail with malformed PEM data,
│                       │       │                   but cannot make
│                       │       │                   an application pass an existing stack.
│                       │       │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │       │                   PEM_X509_INFO_read()
│                       │       │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │       │                   OpenSSL 1.1.1 and
│                       │       │                   1.0.2 have only the first two of these functions.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-416 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 3 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 7.7 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │       │                  │      558e1808f59d35a8d79e541c4e7d7 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │       │                  │      60755b5494a6870922b7c6cdd7dd8 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │       │                  │      d40b1bf83334e4a2ec9daf5943a3d 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │       ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [78]  ╭ VulnerabilityID : CVE-2026-120666 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:c0160c9cb8e74abe9bc099e05e56733afb549a1966b5bce1eb1d
│                       │       │                   10c56f83fd51 
│                       │       ├ Title           : openssl: openssl: Message forgery via improper processing
│                       │       │                   of additional authenticated data in AES-SIV 
│                       │       ├ Description     : Issue summary: An application that passes additional
│                       │       │                   authenticated data to
│                       │       │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │       │                   plaintext when using
│                       │       │                   AES-SIV may have that data excluded from authentication,
│                       │       │                   while the call still
│                       │       │                   reports success.
│                       │       │                   
│                       │       │                   Impact summary: Data an application intended to
│                       │       │                   authenticate within a message
│                       │       │                   is silently left unauthenticated. An attacker can forge the
│                       │       │                    AAD in messages
│                       │       │                   sent or received by such an application.
│                       │       │                   CWE: CWE-345: Insufficient Verification of Data
│                       │       │                   Authenticity
│                       │       │                   Description: AES-SIV in the default provider is an AEAD
│                       │       │                   mode, and
│                       │       │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │       │                    fold every piece
│                       │       │                   of additional authenticated data (AAD) into the S2V state
│                       │       │                   before the tag is
│                       │       │                   computed. When an application supplies AAD after the
│                       │       │                   plaintext,
│                       │       │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │       │                   the tag has already
│                       │       │                   been computed and that state is never read again. The call
│                       │       │                   returns success and
│                       │       │                   leaves nothing on the error queue.
│                       │       │                   Only applications that use AES-SIV through the default
│                       │       │                   provider and pass AAD
│                       │       │                   in that order are exposed. The usual sequence, setting the
│                       │       │                   tag and supplying
│                       │       │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │       │                    TLS, QUIC and CMS
│                       │       │                   implementations do not use AES-SIV this way. Other AEAD
│                       │       │                   ciphers either reject
│                       │       │                   late AAD or authenticate it.
│                       │       │                   A signer that supplies AAD after the plaintext produces a
│                       │       │                   tag covering only
│                       │       │                   the AAD sent before it, so an attacker can drop the later
│                       │       │                   AAD and the message
│                       │       │                   still verifies. The severity is Low because the flaw
│                       │       │                   depends on an unusual
│                       │       │                   call order chosen by the application.
│                       │       │                   FIPS impact: no
│                       │       │                   The AES-SIV algorithms are not FIPS validated. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-345 
│                       │       ├ VendorSeverity   ╭ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed0
│                       │       │                  │      2e337ac260d45a583353edab40070 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625
│                       │       │                  │      b83643e4896115683cc12f39a8df6 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade
│                       │       │                  │      12430eb6ada25224ba04261310c41 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │       ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │       ╰ LastModifiedDate: 2026-12-07T19:17:30Z 
│                       ├ [79]  ╭ VulnerabilityID : CVE-2026-84785 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:4d9e217ec3dbab9f055ae79fc24ea6d2f2fa3da27890ef6fa399
│                       │       │                   3e0c9f9d757c 
│                       │       ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │       │                   out-of-order QUIC stream fragment buffering 
│                       │       ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │       │                   out-of-order STREAM fragments
│                       │       │                   while withholding the first byte of the stream may cause
│                       │       │                   OpenSSL to buffer
│                       │       │                   a large number of reassembly nodes occupying much larger
│                       │       │                   memory than
│                       │       │                   the actual data sent.
│                       │       │                   
│                       │       │                   Impact summary: A remote peer can pin large amounts of
│                       │       │                   memory on a server that
│                       │       │                   accepts incoming QUIC streams, potentially exhausting
│                       │       │                   memory and causing
│                       │       │                   Denial of Service.
│                       │       │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │       │                   Throttling
│                       │       │                   Description: QUIC receive flow control limits the highest
│                       │       │                   byte offset a peer
│                       │       │                   may reach on a stream. It does not limit how many
│                       │       │                   out-of-order fragments the
│                       │       │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │       │                   each non-adjacent
│                       │       │                   STREAM fragment and never caps the count. A peer that opens
│                       │       │                    a stream and sends
│                       │       │                   many one-byte fragments at increasing offsets, while
│                       │       │                   withholding the first
│                       │       │                   byte, makes the receiver retain one node per fragment
│                       │       │                   without delivering any
│                       │       │                   data.
│                       │       │                   Only applications that accept incoming streams are exposed.
│                       │       │                    With the default
│                       │       │                   policy, which rejects peer-initiated streams, the stream is
│                       │       │                    torn down before
│                       │       │                   state accumulates. Because the read side never advances
│                       │       │                   past the missing
│                       │       │                   prefix, the flow control window never slides and the nodes
│                       │       │                   stay pinned for the
│                       │       │                   life of the connection.
│                       │       │                   The per-stream window bounds the highest offset, so the
│                       │       │                   memory one stream can
│                       │       │                   pin is finite, but it can reach tens of megabytes and,
│                       │       │                   across many streams and
│                       │       │                   connections, drive memory pressure and Denial of Service.
│                       │       │                   The severity is
│                       │       │                   limited because the exhaustion is bounded by flow control
│                       │       │                   and requires a
│                       │       │                   non-default configuration.
│                       │       │                   FIPS impact: no
│                       │       │                   The affected code is outside the FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-770 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ julia : 2 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:
│                       │       │                  │        │           N/A:H 
│                       │       │                  │        ╰ V3Score : 6.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           N/A:L 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │       │                  │      4665b989dc7001fc5f1f885f84194 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │       │                  │      881365881596231ea6f88e7d27c6e 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │       │                  │      6e5efffa62019ea451218c0aa79e9 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │       ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │       ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [80]  ╭ VulnerabilityID : CVE-2026-88822 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:b98a1a0ca939235f3951ff83e4983fbd6d8205130b8513c3d746
│                       │       │                   02c73c8b963d 
│                       │       ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │       │                   memory in QUIC peer detection 
│                       │       ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │       │                   detection, may allow
│                       │       │                   uninitialized stack data to leak into the received address
│                       │       │                   which is then used
│                       │       │                   as the destination for outgoing packets.
│                       │       │                   
│                       │       │                   Impact summary: Applications using QUIC's automated peer
│                       │       │                   detection mechanism
│                       │       │                   may receive an invalid address, leading to connection loss
│                       │       │                   and disclosure of
│                       │       │                   uninitialized stack data to an attacker observing the
│                       │       │                   outgoing network traffic.
│                       │       │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │       │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │       │                   which, when using an
│                       │       │                   already connected socket, it will auto-detect the peer
│                       │       │                   address during the SSL
│                       │       │                   handshake.  This feature uses the getpeername() function,
│                       │       │                   passing a buffer of
│                       │       │                   sufficient length to hold any supported address family, but
│                       │       │                    passes a buffer
│                       │       │                   length that is only sized such that larger addresses, such
│                       │       │                   as IPv6, cannot be
│                       │       │                   retrieved. The getpeername() function however, still
│                       │       │                   returns the full address
│                       │       │                   length, which is accepted as the valid input buffer length,
│                       │       │                    leading to the
│                       │       │                   address buffer containing uninitialized stack data instead
│                       │       │                   of the actual peer
│                       │       │                   address. The invalid peer address is then used as
│                       │       │                   destination for the outgoing
│                       │       │                   packets which leads to a connectivity breakage and a
│                       │       │                   leakage of the
│                       │       │                   uninitialized stack data to passive network observers.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │       │                   affected by this CVE as
│                       │       │                   the affected protocol is not implemented in the FIPS
│                       │       │                   module. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-457 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 2 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                  │        │           N/A:N 
│                       │       │                  │        ╰ V3Score : 6.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:
│                       │       │                           │           N/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │       │                  │      ad62d6f0329ea4779eadaa8d8fd75 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │       │                  │      401e7b777640050b5257ed2a70e88 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │       │                  │      50b95a206f1ad8cbdb986098982f3 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [81]  ╭ VulnerabilityID : CVE-2026-88823 
│                       │       ├ PkgID           : openssl@3.5.9-r0 
│                       │       ├ PkgName         : openssl 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3
│                       │       │                  │       .25.0_alpha20260805 
│                       │       │                  ╰ UID : c6b8e9173ceb3442 
│                       │       ├ InstalledVersion: 3.5.9-r0 
│                       │       ├ FixedVersion    : 3.5.9-r1 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:9f0591eeccb83b942d7cc00ec36bf719d2a53ac1e0c234700900
│                       │       │                   3a5b2e227540 
│                       │       ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │       │                   zero-length AAD update 
│                       │       ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │       │                   zero-length Additional
│                       │       │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │       │                   supplied so far,
│                       │       │                   instead of leaving the AAD unchanged. An application that
│                       │       │                   supplies its AAD in
│                       │       │                   several fragments, one of which is empty, therefore
│                       │       │                   produces or verifies
│                       │       │                   messages whose authentication tag does not cover the AAD
│                       │       │                   supplied before
│                       │       │                   the empty fragment.
│                       │       │                   
│                       │       │                   Impact summary: Data an application intended to
│                       │       │                   authenticate alongside a
│                       │       │                   message is silently left unauthenticated. An attacker can
│                       │       │                   forge the AAD of such
│                       │       │                   a message.
│                       │       │                   CWE: CWE-325: Missing Cryptographic Step
│                       │       │                   Description: An application passing AAD in multiple chunks
│                       │       │                   of which some have
│                       │       │                   zero length will have the previous AAD chunks effectively
│                       │       │                   unauthenticated. Also,
│                       │       │                   on context re-initialisation, the AAD was not reset, which
│                       │       │                   meant that any AAD
│                       │       │                   accumulated from the previous context usage were also
│                       │       │                   included in the AAD of the
│                       │       │                   new message.
│                       │       │                   The fix makes a zero-length AAD update a no-op and clears
│                       │       │                   any accumulated AAD
│                       │       │                   whenever the context is re-initialised with a key or a
│                       │       │                   nonce.
│                       │       │                   A re-initialisation that only changes parameters keeps the
│                       │       │                   AAD.
│                       │       │                   FIPS impact: no
│                       │       │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │       │                   FIPS approved
│                       │       │                   algorithm and is implemented only in the default provider,
│                       │       │                   outside the
│                       │       │                   OpenSSL FIPS module boundary. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-325 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ├ azure : 2 
│                       │       │                  ├ julia : 3 
│                       │       │                  ├ photon: 3 
│                       │       │                  ├ redhat: 1 
│                       │       │                  ╰ ubuntu: 2 
│                       │       ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                  │        │           H/A:N 
│                       │       │                  │        ╰ V3Score : 7.5 
│                       │       │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │       │                  ├ [1]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │       │                  ├ [2]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │       │                  │      8d7b9f09ad768c8e141def4aa1eb4 
│                       │       │                  ├ [3]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │       │                  │      b5bfe00b32f8b5c74f73c5773c682 
│                       │       │                  ├ [4]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │       │                  │      16dd7db46438040a70b0b5e5e0a90 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │       │                  ├ [6]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │       │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │       │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │       ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [82]  ╭ VulnerabilityID : CVE-2026-115791 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115791 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:a01202e829ee68233ce40ef6e0d41aabd8186ef9c654b017aa65
│                       │       │                   3dc8d0d68c76 
│                       │       ├ Title           : When tarfile or zipfile command line interface (CLI) is
│                       │       │                   used to  decom ... 
│                       │       ├ Description     : When tarfile or zipfile command line interface (CLI) is
│                       │       │                   used to
│                       │       │                   
│                       │       │                   decompress an archive, a Python script shadowing the stdlib
│                       │       │                    can be
│                       │       │                   created. Then if an error occurs during decompressing the
│                       │       │                   next file,
│                       │       │                   the newly created Python script is executed. This is
│                       │       │                   especially true
│                       │       │                   if the created Python is called traceback.py. The problem
│                       │       │                   is that
│                       │       │                   Python adds the current directory to sys.path when python
│                       │       │                   -m MODULE is
│                       │       │                   run, and the archive is also decompressed in the current
│                       │       │                   directory.
│                       │       │                   The fix removes sys.path[0] in gzip, tarfile and zipfile
│                       │       │                   command line
│                       │       │                   interface to prevent shadowing standard library modules
│                       │       │                   from extracted
│                       │       │                   files. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-829 
│                       │       ├ VendorSeverity   ╭ amazon : 3 
│                       │       │                  ╰ bitnami: 2 
│                       │       ├ CVSS             ─ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:A/VC:
│                       │       │                            │            H/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                            ╰ V40Score : 5.3 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/10
│                       │       │                  │      /30 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/161705 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/161706 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/ZKKA4Q7B35JEHSDIJNZ6TYKRDQJUHDAG
│                       │       │                  │      / 
│                       │       │                  ╰ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115791 
│                       │       ├ PublishedDate   : 2026-11-10T17:17:22.853Z 
│                       │       ╰ LastModifiedDate: 2026-11-11T05:19:25.817Z 
│                       ├ [83]  ╭ VulnerabilityID : CVE-2026-107784 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107784 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:7d63806896de312d44dcb0b12837edcd2649f547abc5401fddc7
│                       │       │                   d9b2a35d709b 
│                       │       ├ Title           : python: python: Arbitrary file write via tarfile path
│                       │       │                   traversal on Windows 
│                       │       ├ Description     : On Windows, the tarfile "tar" and "data" extraction filters
│                       │       │                    did not reject member names or link targets that have a
│                       │       │                   drive but no root, such as "C:foo". When extracting to a
│                       │       │                   relative destination, such a member was written to the
│                       │       │                   current working directory of that drive instead of the
│                       │       │                   destination, and a symbolic link with such a target pointed
│                       │       │                    outside the destination. The filters now refuse these
│                       │       │                   member names and link targets with AbsolutePathError and
│                       │       │                   AbsoluteLinkError. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ╭ [0]: CWE-22 
│                       │       │                  ╰ [1]: CWE-59 
│                       │       ├ VendorSeverity   ╭ bitnami: 2 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/23
│                       │       │                  │      /18 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107784 
│                       │       │                  ├ [2]: https://github.com/python/cpython/issues/161323 
│                       │       │                  ├ [3]: https://github.com/python/cpython/pull/161334 
│                       │       │                  ├ [4]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/ANUOLPP6MFFJ45RT6XG2BRGZPFHMGDAS
│                       │       │                  │      / 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107784 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107784 
│                       │       ├ PublishedDate   : 2026-11-23T16:17:25.513Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T16:17:53.107Z 
│                       ├ [84]  ╭ VulnerabilityID : CVE-2026-114583 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114583 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:96df405d66876065b3c5a865d80aca13aea402a9ce56a8aa7665
│                       │       │                   a4a005d7bd7a 
│                       │       ├ Title           : python: python: Arbitrary file write via tarfile extraction
│                       │       │                    filter bypass 
│                       │       ├ Description     : tarfile.tar_filter could be bypassed using crafted link
│                       │       │                   entries, including symlinks with empty or directory-like
│                       │       │                   names, to redirect later archive members outside the
│                       │       │                   intended extraction directory. This allowed a malicious tar
│                       │       │                    archive to cause tarfile.extractall() with filter="tar" to
│                       │       │                    write files outside the destination directory, subject to
│                       │       │                   the permissions of the extracting process.
│                       │       │                   
│                       │       │                   This is the tarfile.tar_filter counterpart of
│                       │       │                   CVE-2026-7774, which covered tarfile.data_filter. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-22 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.9 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 6.2 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-114583 
│                       │       │                  ├ [2] : https://advisory.echohq.com/cve/cve-2026-114583 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [9] : https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [11]: https://github.com/cveproject/cvelistv5/tree/main/cv
│                       │       │                  │       es/2026/114xxx/cve-2026-114583.json 
│                       │       │                  ├ [12]: https://github.com/python/cpython 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/04d8fca7da2
│                       │       │                  │       cf3ebc0881fec8a53a1330c3b665d 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/0901ad4ffb2
│                       │       │                  │       2605f12b705d1c1197f0a01f0ba0b 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/bc93f8ad4c4
│                       │       │                  │       a0f92d184ec8fccc8ff8a651dcec2 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/c6ada401774
│                       │       │                  │       36e4e2533a7b252082b5f0c043477 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/e7e0b3523ad
│                       │       │                  │       6ba8472873dda594cf4021a16f8b5 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/f4401da82e2
│                       │       │                  │       baec5dab06cf070fbca77d53220f0 
│                       │       │                  ├ [19]: https://github.com/python/cpython/issues/160097 
│                       │       │                  ├ [20]: https://github.com/python/cpython/pull/160098 
│                       │       │                  ├ [21]: https://github.com/python/cpython/pull/160341 
│                       │       │                  ├ [22]: https://github.com/python/cpython/pull/160343 
│                       │       │                  ├ [23]: https://linux.oracle.com/cve/CVE-2026-114583.html 
│                       │       │                  ├ [24]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │       │                  ├ [25]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/43JOWPRAV5DI3VZ4FUEUAZOHCATXXO
│                       │       │                  │       CK/ 
│                       │       │                  ├ [26]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/43jowprav5di3vz4fueuazohcatxxo
│                       │       │                  │       ck 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-114583 
│                       │       │                  ├ [28]: https://nvd.nist.gov/vuln/detail/cve-2026-114583 
│                       │       │                  ├ [29]: https://security-tracker.debian.org/tracker/cve-2026
│                       │       │                  │       -114583 
│                       │       │                  ├ [30]: https://security.alpinelinux.org/vuln/cve-2026-114583 
│                       │       │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-114583 
│                       │       ├ PublishedDate   : 2026-10-22T21:17:16.543Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T13:17:35.597Z 
│                       ├ [85]  ╭ VulnerabilityID : CVE-2026-115557 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115557 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:c39a9610f6711443f5861b59644b175bd2b184436d1f5a9db566
│                       │       │                   770c757e7bcd 
│                       │       ├ Title           : python: Distrust compromised eMudhra intermediate
│                       │       │                   certificates in Python ssl module 
│                       │       ├ Description     : Python has added a denylist for known compromised
│                       │       │                   certificates to the "ssl" module to ensure user safety even
│                       │       │                    without certificate revocation configured. Known
│                       │       │                   compromised certificates will automatically be rejected
│                       │       │                   regardless of the SSLContext policy configuration. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-299 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 4 
│                       │       │                  ├ bitnami    : 4 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:
│                       │       │                  │         │            H/VI:H/VA:H/SC:H/SI:H/SA:H 
│                       │       │                  │         ╰ V40Score : 9.4 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 6.8 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       0/29 
│                       │       │                  ├ [1] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       4/5 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-115557 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [6] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [10]: https://emudhra.we-have-a-problem.com/ 
│                       │       │                  ├ [11]: https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/21a50891ab4
│                       │       │                  │       be2e9955239e625ae2b40c6b1854d 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/36cd295f32f
│                       │       │                  │       c9ba19399e01abee91231440a41dd 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/48d9b2712cd
│                       │       │                  │       52206c7a5882d0fdca4863ed65e93 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/7dd8b4736a1
│                       │       │                  │       419750b94a388e6d158be15836fe6 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/98f0e4ed349
│                       │       │                  │       f370dc8a00366da1a9797e11c9ed5 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/a17d9ef5490
│                       │       │                  │       08133eadf20689b1f4787902efe5b 
│                       │       │                  ├ [19]: https://github.com/python/cpython/commit/af52b41afa4
│                       │       │                  │       330fb38583db553631baa2f122f90 
│                       │       │                  ├ [20]: https://github.com/python/cpython/commit/c7fd7edf7e0
│                       │       │                  │       d122a3973cf676fae21b6aaa650a8 
│                       │       │                  ├ [21]: https://github.com/python/cpython/commit/e2a9dd97ef9
│                       │       │                  │       571c710ac0afaa834c8879aebce78 
│                       │       │                  ├ [22]: https://github.com/python/cpython/commit/e4500d8a437
│                       │       │                  │       ee5b988a5410cb9b59d177aa01370 
│                       │       │                  ├ [23]: https://github.com/python/cpython/commit/e4f63e65a93
│                       │       │                  │       cf44c14274aa987e644b8c003625e 
│                       │       │                  ├ [24]: https://github.com/python/cpython/commit/e9bf2cf84ee
│                       │       │                  │       bf838a1edaa1c648c2b36345b99d3 
│                       │       │                  ├ [25]: https://github.com/python/cpython/issues/160040 
│                       │       │                  ├ [26]: https://github.com/python/cpython/pull/160042 
│                       │       │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-115557.html 
│                       │       │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98533.html 
│                       │       │                  ├ [29]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/FNAJMZV6XQYLVPABNINDMF3VF66AYL
│                       │       │                  │       W4/ 
│                       │       │                  ├ [30]: https://nvd.nist.gov/vuln/detail/CVE-2026-115557 
│                       │       │                  ├ [31]: https://ubuntu.com/security/notices/USN-9293-1 
│                       │       │                  ├ [32]: https://ubuntu.com/security/notices/USN-9531-1 
│                       │       │                  ╰ [33]: https://www.cve.org/CVERecord?id=CVE-2026-115557 
│                       │       ├ PublishedDate   : 2026-10-24T15:17:33.6Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T15:17:15Z 
│                       ├ [86]  ╭ VulnerabilityID : CVE-2026-116566 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-116566 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:6ba1d641cb8629cf5f07805d61def529c2dcf30d316dc5bf8fbf
│                       │       │                   b7e555485c91 
│                       │       ├ Title           : python: python: Security bypass via null byte truncation in
│                       │       │                    socket.getaddrinfo() 
│                       │       ├ Description     : socket.getaddrinfo() previously accepted null bytes within
│                       │       │                   *host* and *port* parameters which can cause the values to
│                       │       │                   be silently truncated. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-158 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ╰ rocky      : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:A/AC:L/AT:P/PR:H/UI:P/VC:
│                       │       │                  │         │            H/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 5.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       9/4 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:104736 
│                       │       │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-116566 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2563615 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-116566 
│                       │       │                  ├ [7] : https://errata.almalinux.org/9/ALSA-2026-104736.html 
│                       │       │                  ├ [8] : https://errata.rockylinux.org/RLSA-2026:104736 
│                       │       │                  ├ [9] : https://github.com/python/cpython/commit/131a3a66c5f
│                       │       │                  │       400b588f9fd2732a5ed4e89623ee3 
│                       │       │                  ├ [10]: https://github.com/python/cpython/issues/160898 
│                       │       │                  ├ [11]: https://github.com/python/cpython/pull/160899 
│                       │       │                  ├ [12]: https://linux.oracle.com/cve/CVE-2026-116566.html 
│                       │       │                  ├ [13]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │       │                  ├ [14]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/HCHE62VYTPYI6WOPJQDWUBR4CINBPS
│                       │       │                  │       M7/ 
│                       │       │                  ├ [15]: https://nvd.nist.gov/vuln/detail/CVE-2026-116566 
│                       │       │                  ╰ [16]: https://www.cve.org/CVERecord?id=CVE-2026-116566 
│                       │       ├ PublishedDate   : 2026-10-29T18:17:24.667Z 
│                       │       ╰ LastModifiedDate: 2026-10-30T18:17:23.903Z 
│                       ├ [87]  ╭ VulnerabilityID : CVE-2026-119170 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119170 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:4325e28da25b63c588dda3043abc83c0b259a13ba403bfdba578
│                       │       │                   2a5181aa181d 
│                       │       ├ Title           : python: python: Cryptographic bypass via improper FIPS
│                       │       │                   algorithm enforcement in hashlib 
│                       │       ├ Description     : There was a regression in how FIPS algorithms were enforced
│                       │       │                    for the hashlib module. Only users that are using OpenSSL
│                       │       │                   in FIPS mode are affected. Only Python 3.14.10 is affected,
│                       │       │                    all other Python versions are unaffected. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-693 
│                       │       ├ VendorSeverity   ╭ bitnami: 3 
│                       │       │                  ├ photon : 3 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 8.2 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/06
│                       │       │                  │      /30 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-119170 
│                       │       │                  ├ [2]: https://github.com/python/cpython/issues/160923 
│                       │       │                  ├ [3]: https://github.com/python/cpython/pull/160984 
│                       │       │                  ├ [4]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/PXVTTOBPUMFJSSUXN6XCS7FC5DZOSZXK
│                       │       │                  │      / 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-119170 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-119170 
│                       │       ├ PublishedDate   : 2026-11-06T15:17:12.073Z 
│                       │       ╰ LastModifiedDate: 2026-11-07T01:17:01.81Z 
│                       ├ [88]  ╭ VulnerabilityID : CVE-2026-12345 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-12345 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:e95ab9d0a0457c3fbc8cb1b0b85bb50ce71b1227dba23304c35b
│                       │       │                   80941471e657 
│                       │       ├ Title           : python: python: Arbitrary file deletion via race condition
│                       │       │                   during temporary directory cleanup 
│                       │       ├ Description     : The cleanup of tempfile.TemporaryDirectory is vulnerable to
│                       │       │                    a race condition. An attacker who can modify the tree
│                       │       │                   during cleanup can replace a directory with a symbolic
│                       │       │                   link, causing files outside of the temporary directory to
│                       │       │                   be deleted or have their permissions and file flags reset,
│                       │       │                   with the privileges of the process performing the cleanup.
│                       │       │                   Note that platforms where
│                       │       │                   shutil.rmtree.avoids_symlink_attacks is false, remain
│                       │       │                   affected, and file flags may still be reset outside of the
│                       │       │                   tree on all platforms. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-59 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 1 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 5.9 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:H 
│                       │       │                            ╰ V3Score : 6.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/09/2
│                       │       │                  │       9/40 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-12345 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [9] : https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [11]: https://github.com/python/cpython/commit/0478b527881
│                       │       │                  │       17db4b831b3efd648f56b777628aa 
│                       │       │                  ├ [12]: https://github.com/python/cpython/commit/06ef3d43fda
│                       │       │                  │       f4da97af12fa694b4886092c4b970 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/458e7134a5a
│                       │       │                  │       f7f86aee9d21b51cf499b41aa4420 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/58ed0259cae
│                       │       │                  │       509a19138795df302fe60b544dc74 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/5b3dd2a4e0b
│                       │       │                  │       8bf5e998dca62d12db78877c21f57 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/5c20517a4fc
│                       │       │                  │       56683efe63a7751020db9573f538d 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/8fa0152f7db
│                       │       │                  │       d65b6341a7b00a56227127dc2ec99 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/aa17c688d2c
│                       │       │                  │       160969f2c8963f4454cdd139808e7 
│                       │       │                  ├ [19]: https://github.com/python/cpython/commit/ac0487e4206
│                       │       │                  │       0a39ce648e40f0a63e37391b2d816 
│                       │       │                  ├ [20]: https://github.com/python/cpython/commit/c39b52d00b4
│                       │       │                  │       2200aaadff679e2fe3f1006d57c58 
│                       │       │                  ├ [21]: https://github.com/python/cpython/commit/e1f3590f155
│                       │       │                  │       c6d66007e958c98c9d69316551993 
│                       │       │                  ├ [22]: https://github.com/python/cpython/commit/e82a65ade53
│                       │       │                  │       2d4204e9c507e462dbcce8815fb93 
│                       │       │                  ├ [23]: https://github.com/python/cpython/issues/157579 
│                       │       │                  ├ [24]: https://github.com/python/cpython/pull/157580 
│                       │       │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-12345.html 
│                       │       │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98615.html 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-12345 
│                       │       │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-12345 
│                       │       ├ PublishedDate   : 2026-09-29T18:17:14.707Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T01:17:36.28Z 
│                       ├ [89]  ╭ VulnerabilityID : CVE-2026-124249 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124249 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:d7cc4eb8eea53d04208804b721493f3c863ca2053ab45c6d54ab
│                       │       │                   0165ad46b3dd 
│                       │       ├ Title           : python: Python: Unauthorized cross-domain cookie deletion
│                       │       │                   via expired Set-Cookie headers 
│                       │       ├ Description     : http.cookiejar.CookieJar deleted a stored cookie when a
│                       │       │                   response carried an
│                       │       │                   already expired Set-Cookie header for it, using the Domain
│                       │       │                   and Path
│                       │       │                   attributes from the header without consulting the cookie
│                       │       │                   policy. A server
│                       │       │                   could therefore delete cookies belonging to other domains
│                       │       │                   from a shared
│                       │       │                   cookie jar, such as the one used by urllib's
│                       │       │                   HTTPCookieProcessor. The fix
│                       │       │                   consults the cookie policy before an expired cookie may
│                       │       │                   delete an existing
│                       │       │                   one, as required by RFC 6265 section 5.3. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-346 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ╰ redhat: 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/11/0
│                       │       │                  │       9/24 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124249 
│                       │       │                  ├ [2] : https://github.com/python/cpython/commit/4e9d037f1cf
│                       │       │                  │       c8e29efcb1f67bc668e06ff2b6643 
│                       │       │                  ├ [3] : https://github.com/python/cpython/commit/56d893d8d44
│                       │       │                  │       b75f2bd70d41d4a943346247d4603 
│                       │       │                  ├ [4] : https://github.com/python/cpython/commit/8eb3d2c1c41
│                       │       │                  │       ca7ce628554413981c1eb763a1494 
│                       │       │                  ├ [5] : https://github.com/python/cpython/commit/ac1d49f4fbb
│                       │       │                  │       33941475c5aa3cb663ab39d64cb73 
│                       │       │                  ├ [6] : https://github.com/python/cpython/commit/c43d8adf46d
│                       │       │                  │       7a73d9d8d4a671aa8d3f15467aca4 
│                       │       │                  ├ [7] : https://github.com/python/cpython/issues/161569 
│                       │       │                  ├ [8] : https://github.com/python/cpython/pull/161570 
│                       │       │                  ├ [9] : https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/Y6IKNZ2VZUS2L6CLQICSFUEMCLT7OL
│                       │       │                  │       TY/ 
│                       │       │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-124249 
│                       │       │                  ╰ [11]: https://www.cve.org/CVERecord?id=CVE-2026-124249 
│                       │       ├ PublishedDate   : 2026-11-09T15:17:14.963Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T01:17:36.107Z 
│                       ├ [90]  ╭ VulnerabilityID : CVE-2026-16052 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16052 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:d63af4c6e0c88a1a225a14499fbbedb065f4b32485b02439b009
│                       │       │                   f303c5cf93f9 
│                       │       ├ Title           : python: python: Cookie restriction bypass via unescaped
│                       │       │                   semicolons in http.cookies.Morsel 
│                       │       ├ Description     : The http.cookies.Morsel class allows separator semicolons
│                       │       │                   in attribute
│                       │       │                   values
│                       │       │                   and includes them verbatim in all output formats. An
│                       │       │                   attacker who can
│                       │       │                   control
│                       │       │                   these values could use this to relax the cookie's Domain or
│                       │       │                    SameSite
│                       │       │                   restrictions. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-74 
│                       │       ├ VendorSeverity   ╭ amazon : 2 
│                       │       │                  ├ bitnami: 1 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 2.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 4.3 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16052 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/161707 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/161711 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/IZL4QUFV7PKGT2JYSU2DCBMLTWYJDGKZ
│                       │       │                  │      / 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-16052 
│                       │       │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-16052 
│                       │       ├ PublishedDate   : 2026-11-12T17:17:44.237Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T17:18:06.23Z 
│                       ├ [91]  ╭ VulnerabilityID : CVE-2026-115559 
│                       │       ├ PkgID           : pyc@3.14.8-r0 
│                       │       ├ PkgName         : pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.8-r0?arch=x86_64&distro=3.25
│                       │       │                  │       .0_alpha20260805 
│                       │       │                  ╰ UID : f39f15741c12b13a 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115559 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:5e18d0893968d9b7a93825890c06d04da8c575e7de0911c8b2d9
│                       │       │                   bd8145cc8902 
│                       │       ├ Title           : python: python: Response injection in imaplib via unpurged
│                       │       │                   buffer during STARTTLS 
│                       │       ├ Description     : IMAP4.starttls() wraps the socket in TLS but leaves
│                       │       │                   self._readbuf, imaplib's own read-ahead buffer, untouched.
│                       │       │                   Any plaintext bytes that arrived in the same recv() as the
│                       │       │                   tagged OK to STARTTLS are returned by readline() after the
│                       │       │                   handshake, so the client treats them as the first responses
│                       │       │                    on the protected channel. A network attacker who cannot
│                       │       │                   break TLS can append forged lines after the server's OK,
│                       │       │                   let the handshake complete with the real server and a valid
│                       │       │                    certificate, and have the client accept the forged
│                       │       │                   CAPABILITY and the forged tagged completion of the next
│                       │       │                   command. This is the STARTTLS command/response injection
│                       │       │                   class of CVE-2011-0411. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-319 
│                       │       ├ VendorSeverity   ╭ amazon : 2 
│                       │       │                  ├ azure  : 2 
│                       │       │                  ├ bitnami: 2 
│                       │       │                  ╰ redhat : 1 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-115559 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/160369 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/160370 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/LVAGFOFG26QVXEM6VXXPRMMOZBHM4CVB
│                       │       │                  │      / 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115559 
│                       │       │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-115559 
│                       │       ├ PublishedDate   : 2026-11-10T19:19:11.053Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:26.107Z 
│                       ├ [92]  ╭ VulnerabilityID : CVE-2026-115791 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115791 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:27a68564a4544eebb5f3f71e0ddf434d1401c4c7b0da463be81c
│                       │       │                   e4b455f03308 
│                       │       ├ Title           : When tarfile or zipfile command line interface (CLI) is
│                       │       │                   used to  decom ... 
│                       │       ├ Description     : When tarfile or zipfile command line interface (CLI) is
│                       │       │                   used to
│                       │       │                   
│                       │       │                   decompress an archive, a Python script shadowing the stdlib
│                       │       │                    can be
│                       │       │                   created. Then if an error occurs during decompressing the
│                       │       │                   next file,
│                       │       │                   the newly created Python script is executed. This is
│                       │       │                   especially true
│                       │       │                   if the created Python is called traceback.py. The problem
│                       │       │                   is that
│                       │       │                   Python adds the current directory to sys.path when python
│                       │       │                   -m MODULE is
│                       │       │                   run, and the archive is also decompressed in the current
│                       │       │                   directory.
│                       │       │                   The fix removes sys.path[0] in gzip, tarfile and zipfile
│                       │       │                   command line
│                       │       │                   interface to prevent shadowing standard library modules
│                       │       │                   from extracted
│                       │       │                   files. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-829 
│                       │       ├ VendorSeverity   ╭ amazon : 3 
│                       │       │                  ╰ bitnami: 2 
│                       │       ├ CVSS             ─ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:A/VC:
│                       │       │                            │            H/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                            ╰ V40Score : 5.3 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/10
│                       │       │                  │      /30 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/161705 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/161706 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/ZKKA4Q7B35JEHSDIJNZ6TYKRDQJUHDAG
│                       │       │                  │      / 
│                       │       │                  ╰ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115791 
│                       │       ├ PublishedDate   : 2026-11-10T17:17:22.853Z 
│                       │       ╰ LastModifiedDate: 2026-11-11T05:19:25.817Z 
│                       ├ [93]  ╭ VulnerabilityID : CVE-2026-107784 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107784 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:fb50e3d86ad89e044a856b8cd80c99c2f1181d9427d3a17ed1df
│                       │       │                   a348d02601fa 
│                       │       ├ Title           : python: python: Arbitrary file write via tarfile path
│                       │       │                   traversal on Windows 
│                       │       ├ Description     : On Windows, the tarfile "tar" and "data" extraction filters
│                       │       │                    did not reject member names or link targets that have a
│                       │       │                   drive but no root, such as "C:foo". When extracting to a
│                       │       │                   relative destination, such a member was written to the
│                       │       │                   current working directory of that drive instead of the
│                       │       │                   destination, and a symbolic link with such a target pointed
│                       │       │                    outside the destination. The filters now refuse these
│                       │       │                   member names and link targets with AbsolutePathError and
│                       │       │                   AbsoluteLinkError. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ╭ [0]: CWE-22 
│                       │       │                  ╰ [1]: CWE-59 
│                       │       ├ VendorSeverity   ╭ bitnami: 2 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/23
│                       │       │                  │      /18 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107784 
│                       │       │                  ├ [2]: https://github.com/python/cpython/issues/161323 
│                       │       │                  ├ [3]: https://github.com/python/cpython/pull/161334 
│                       │       │                  ├ [4]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/ANUOLPP6MFFJ45RT6XG2BRGZPFHMGDAS
│                       │       │                  │      / 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107784 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107784 
│                       │       ├ PublishedDate   : 2026-11-23T16:17:25.513Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T16:17:53.107Z 
│                       ├ [94]  ╭ VulnerabilityID : CVE-2026-114583 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114583 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:e582948bef7c8833ac2fcf41b58f03596006201ce516f364f665
│                       │       │                   5e864f140840 
│                       │       ├ Title           : python: python: Arbitrary file write via tarfile extraction
│                       │       │                    filter bypass 
│                       │       ├ Description     : tarfile.tar_filter could be bypassed using crafted link
│                       │       │                   entries, including symlinks with empty or directory-like
│                       │       │                   names, to redirect later archive members outside the
│                       │       │                   intended extraction directory. This allowed a malicious tar
│                       │       │                    archive to cause tarfile.extractall() with filter="tar" to
│                       │       │                    write files outside the destination directory, subject to
│                       │       │                   the permissions of the extracting process.
│                       │       │                   
│                       │       │                   This is the tarfile.tar_filter counterpart of
│                       │       │                   CVE-2026-7774, which covered tarfile.data_filter. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-22 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.9 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 6.2 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-114583 
│                       │       │                  ├ [2] : https://advisory.echohq.com/cve/cve-2026-114583 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [9] : https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [11]: https://github.com/cveproject/cvelistv5/tree/main/cv
│                       │       │                  │       es/2026/114xxx/cve-2026-114583.json 
│                       │       │                  ├ [12]: https://github.com/python/cpython 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/04d8fca7da2
│                       │       │                  │       cf3ebc0881fec8a53a1330c3b665d 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/0901ad4ffb2
│                       │       │                  │       2605f12b705d1c1197f0a01f0ba0b 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/bc93f8ad4c4
│                       │       │                  │       a0f92d184ec8fccc8ff8a651dcec2 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/c6ada401774
│                       │       │                  │       36e4e2533a7b252082b5f0c043477 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/e7e0b3523ad
│                       │       │                  │       6ba8472873dda594cf4021a16f8b5 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/f4401da82e2
│                       │       │                  │       baec5dab06cf070fbca77d53220f0 
│                       │       │                  ├ [19]: https://github.com/python/cpython/issues/160097 
│                       │       │                  ├ [20]: https://github.com/python/cpython/pull/160098 
│                       │       │                  ├ [21]: https://github.com/python/cpython/pull/160341 
│                       │       │                  ├ [22]: https://github.com/python/cpython/pull/160343 
│                       │       │                  ├ [23]: https://linux.oracle.com/cve/CVE-2026-114583.html 
│                       │       │                  ├ [24]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │       │                  ├ [25]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/43JOWPRAV5DI3VZ4FUEUAZOHCATXXO
│                       │       │                  │       CK/ 
│                       │       │                  ├ [26]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/43jowprav5di3vz4fueuazohcatxxo
│                       │       │                  │       ck 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-114583 
│                       │       │                  ├ [28]: https://nvd.nist.gov/vuln/detail/cve-2026-114583 
│                       │       │                  ├ [29]: https://security-tracker.debian.org/tracker/cve-2026
│                       │       │                  │       -114583 
│                       │       │                  ├ [30]: https://security.alpinelinux.org/vuln/cve-2026-114583 
│                       │       │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-114583 
│                       │       ├ PublishedDate   : 2026-10-22T21:17:16.543Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T13:17:35.597Z 
│                       ├ [95]  ╭ VulnerabilityID : CVE-2026-115557 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115557 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:eec9311133ffe1c0d418586845d434ccc2b88e48b7d8c38b7144
│                       │       │                   55aeb54e313e 
│                       │       ├ Title           : python: Distrust compromised eMudhra intermediate
│                       │       │                   certificates in Python ssl module 
│                       │       ├ Description     : Python has added a denylist for known compromised
│                       │       │                   certificates to the "ssl" module to ensure user safety even
│                       │       │                    without certificate revocation configured. Known
│                       │       │                   compromised certificates will automatically be rejected
│                       │       │                   regardless of the SSLContext policy configuration. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-299 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 4 
│                       │       │                  ├ bitnami    : 4 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:
│                       │       │                  │         │            H/VI:H/VA:H/SC:H/SI:H/SA:H 
│                       │       │                  │         ╰ V40Score : 9.4 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 6.8 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       0/29 
│                       │       │                  ├ [1] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       4/5 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-115557 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [6] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [10]: https://emudhra.we-have-a-problem.com/ 
│                       │       │                  ├ [11]: https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/21a50891ab4
│                       │       │                  │       be2e9955239e625ae2b40c6b1854d 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/36cd295f32f
│                       │       │                  │       c9ba19399e01abee91231440a41dd 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/48d9b2712cd
│                       │       │                  │       52206c7a5882d0fdca4863ed65e93 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/7dd8b4736a1
│                       │       │                  │       419750b94a388e6d158be15836fe6 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/98f0e4ed349
│                       │       │                  │       f370dc8a00366da1a9797e11c9ed5 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/a17d9ef5490
│                       │       │                  │       08133eadf20689b1f4787902efe5b 
│                       │       │                  ├ [19]: https://github.com/python/cpython/commit/af52b41afa4
│                       │       │                  │       330fb38583db553631baa2f122f90 
│                       │       │                  ├ [20]: https://github.com/python/cpython/commit/c7fd7edf7e0
│                       │       │                  │       d122a3973cf676fae21b6aaa650a8 
│                       │       │                  ├ [21]: https://github.com/python/cpython/commit/e2a9dd97ef9
│                       │       │                  │       571c710ac0afaa834c8879aebce78 
│                       │       │                  ├ [22]: https://github.com/python/cpython/commit/e4500d8a437
│                       │       │                  │       ee5b988a5410cb9b59d177aa01370 
│                       │       │                  ├ [23]: https://github.com/python/cpython/commit/e4f63e65a93
│                       │       │                  │       cf44c14274aa987e644b8c003625e 
│                       │       │                  ├ [24]: https://github.com/python/cpython/commit/e9bf2cf84ee
│                       │       │                  │       bf838a1edaa1c648c2b36345b99d3 
│                       │       │                  ├ [25]: https://github.com/python/cpython/issues/160040 
│                       │       │                  ├ [26]: https://github.com/python/cpython/pull/160042 
│                       │       │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-115557.html 
│                       │       │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98533.html 
│                       │       │                  ├ [29]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/FNAJMZV6XQYLVPABNINDMF3VF66AYL
│                       │       │                  │       W4/ 
│                       │       │                  ├ [30]: https://nvd.nist.gov/vuln/detail/CVE-2026-115557 
│                       │       │                  ├ [31]: https://ubuntu.com/security/notices/USN-9293-1 
│                       │       │                  ├ [32]: https://ubuntu.com/security/notices/USN-9531-1 
│                       │       │                  ╰ [33]: https://www.cve.org/CVERecord?id=CVE-2026-115557 
│                       │       ├ PublishedDate   : 2026-10-24T15:17:33.6Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T15:17:15Z 
│                       ├ [96]  ╭ VulnerabilityID : CVE-2026-116566 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-116566 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:615ea53d83fe2640fe2c7c8126ed2420b6fd73486df19cffb6d3
│                       │       │                   73b16c134e16 
│                       │       ├ Title           : python: python: Security bypass via null byte truncation in
│                       │       │                    socket.getaddrinfo() 
│                       │       ├ Description     : socket.getaddrinfo() previously accepted null bytes within
│                       │       │                   *host* and *port* parameters which can cause the values to
│                       │       │                   be silently truncated. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-158 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ╰ rocky      : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:A/AC:L/AT:P/PR:H/UI:P/VC:
│                       │       │                  │         │            H/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 5.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       9/4 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:104736 
│                       │       │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-116566 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2563615 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-116566 
│                       │       │                  ├ [7] : https://errata.almalinux.org/9/ALSA-2026-104736.html 
│                       │       │                  ├ [8] : https://errata.rockylinux.org/RLSA-2026:104736 
│                       │       │                  ├ [9] : https://github.com/python/cpython/commit/131a3a66c5f
│                       │       │                  │       400b588f9fd2732a5ed4e89623ee3 
│                       │       │                  ├ [10]: https://github.com/python/cpython/issues/160898 
│                       │       │                  ├ [11]: https://github.com/python/cpython/pull/160899 
│                       │       │                  ├ [12]: https://linux.oracle.com/cve/CVE-2026-116566.html 
│                       │       │                  ├ [13]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │       │                  ├ [14]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/HCHE62VYTPYI6WOPJQDWUBR4CINBPS
│                       │       │                  │       M7/ 
│                       │       │                  ├ [15]: https://nvd.nist.gov/vuln/detail/CVE-2026-116566 
│                       │       │                  ╰ [16]: https://www.cve.org/CVERecord?id=CVE-2026-116566 
│                       │       ├ PublishedDate   : 2026-10-29T18:17:24.667Z 
│                       │       ╰ LastModifiedDate: 2026-10-30T18:17:23.903Z 
│                       ├ [97]  ╭ VulnerabilityID : CVE-2026-119170 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119170 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:a1e106f7c34cea28d41be862fde93a7b5ba2be6fc989497a6641
│                       │       │                   ba121f1b628c 
│                       │       ├ Title           : python: python: Cryptographic bypass via improper FIPS
│                       │       │                   algorithm enforcement in hashlib 
│                       │       ├ Description     : There was a regression in how FIPS algorithms were enforced
│                       │       │                    for the hashlib module. Only users that are using OpenSSL
│                       │       │                   in FIPS mode are affected. Only Python 3.14.10 is affected,
│                       │       │                    all other Python versions are unaffected. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-693 
│                       │       ├ VendorSeverity   ╭ bitnami: 3 
│                       │       │                  ├ photon : 3 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 8.2 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/06
│                       │       │                  │      /30 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-119170 
│                       │       │                  ├ [2]: https://github.com/python/cpython/issues/160923 
│                       │       │                  ├ [3]: https://github.com/python/cpython/pull/160984 
│                       │       │                  ├ [4]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/PXVTTOBPUMFJSSUXN6XCS7FC5DZOSZXK
│                       │       │                  │      / 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-119170 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-119170 
│                       │       ├ PublishedDate   : 2026-11-06T15:17:12.073Z 
│                       │       ╰ LastModifiedDate: 2026-11-07T01:17:01.81Z 
│                       ├ [98]  ╭ VulnerabilityID : CVE-2026-12345 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-12345 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:ff13ea185b5817fcc8396bf471a329be7d91e19fb43760cc805c
│                       │       │                   82c898904d41 
│                       │       ├ Title           : python: python: Arbitrary file deletion via race condition
│                       │       │                   during temporary directory cleanup 
│                       │       ├ Description     : The cleanup of tempfile.TemporaryDirectory is vulnerable to
│                       │       │                    a race condition. An attacker who can modify the tree
│                       │       │                   during cleanup can replace a directory with a symbolic
│                       │       │                   link, causing files outside of the temporary directory to
│                       │       │                   be deleted or have their permissions and file flags reset,
│                       │       │                   with the privileges of the process performing the cleanup.
│                       │       │                   Note that platforms where
│                       │       │                   shutil.rmtree.avoids_symlink_attacks is false, remain
│                       │       │                   affected, and file flags may still be reset outside of the
│                       │       │                   tree on all platforms. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-59 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 1 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 5.9 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:H 
│                       │       │                            ╰ V3Score : 6.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/09/2
│                       │       │                  │       9/40 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-12345 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [9] : https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [11]: https://github.com/python/cpython/commit/0478b527881
│                       │       │                  │       17db4b831b3efd648f56b777628aa 
│                       │       │                  ├ [12]: https://github.com/python/cpython/commit/06ef3d43fda
│                       │       │                  │       f4da97af12fa694b4886092c4b970 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/458e7134a5a
│                       │       │                  │       f7f86aee9d21b51cf499b41aa4420 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/58ed0259cae
│                       │       │                  │       509a19138795df302fe60b544dc74 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/5b3dd2a4e0b
│                       │       │                  │       8bf5e998dca62d12db78877c21f57 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/5c20517a4fc
│                       │       │                  │       56683efe63a7751020db9573f538d 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/8fa0152f7db
│                       │       │                  │       d65b6341a7b00a56227127dc2ec99 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/aa17c688d2c
│                       │       │                  │       160969f2c8963f4454cdd139808e7 
│                       │       │                  ├ [19]: https://github.com/python/cpython/commit/ac0487e4206
│                       │       │                  │       0a39ce648e40f0a63e37391b2d816 
│                       │       │                  ├ [20]: https://github.com/python/cpython/commit/c39b52d00b4
│                       │       │                  │       2200aaadff679e2fe3f1006d57c58 
│                       │       │                  ├ [21]: https://github.com/python/cpython/commit/e1f3590f155
│                       │       │                  │       c6d66007e958c98c9d69316551993 
│                       │       │                  ├ [22]: https://github.com/python/cpython/commit/e82a65ade53
│                       │       │                  │       2d4204e9c507e462dbcce8815fb93 
│                       │       │                  ├ [23]: https://github.com/python/cpython/issues/157579 
│                       │       │                  ├ [24]: https://github.com/python/cpython/pull/157580 
│                       │       │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-12345.html 
│                       │       │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98615.html 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-12345 
│                       │       │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-12345 
│                       │       ├ PublishedDate   : 2026-09-29T18:17:14.707Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T01:17:36.28Z 
│                       ├ [99]  ╭ VulnerabilityID : CVE-2026-124249 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124249 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:e6ac0fdeb3a8bc340b756f1ee0414be2e7580c72be720fec8f46
│                       │       │                   6b4fad79fa85 
│                       │       ├ Title           : python: Python: Unauthorized cross-domain cookie deletion
│                       │       │                   via expired Set-Cookie headers 
│                       │       ├ Description     : http.cookiejar.CookieJar deleted a stored cookie when a
│                       │       │                   response carried an
│                       │       │                   already expired Set-Cookie header for it, using the Domain
│                       │       │                   and Path
│                       │       │                   attributes from the header without consulting the cookie
│                       │       │                   policy. A server
│                       │       │                   could therefore delete cookies belonging to other domains
│                       │       │                   from a shared
│                       │       │                   cookie jar, such as the one used by urllib's
│                       │       │                   HTTPCookieProcessor. The fix
│                       │       │                   consults the cookie policy before an expired cookie may
│                       │       │                   delete an existing
│                       │       │                   one, as required by RFC 6265 section 5.3. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-346 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ╰ redhat: 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/11/0
│                       │       │                  │       9/24 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124249 
│                       │       │                  ├ [2] : https://github.com/python/cpython/commit/4e9d037f1cf
│                       │       │                  │       c8e29efcb1f67bc668e06ff2b6643 
│                       │       │                  ├ [3] : https://github.com/python/cpython/commit/56d893d8d44
│                       │       │                  │       b75f2bd70d41d4a943346247d4603 
│                       │       │                  ├ [4] : https://github.com/python/cpython/commit/8eb3d2c1c41
│                       │       │                  │       ca7ce628554413981c1eb763a1494 
│                       │       │                  ├ [5] : https://github.com/python/cpython/commit/ac1d49f4fbb
│                       │       │                  │       33941475c5aa3cb663ab39d64cb73 
│                       │       │                  ├ [6] : https://github.com/python/cpython/commit/c43d8adf46d
│                       │       │                  │       7a73d9d8d4a671aa8d3f15467aca4 
│                       │       │                  ├ [7] : https://github.com/python/cpython/issues/161569 
│                       │       │                  ├ [8] : https://github.com/python/cpython/pull/161570 
│                       │       │                  ├ [9] : https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/Y6IKNZ2VZUS2L6CLQICSFUEMCLT7OL
│                       │       │                  │       TY/ 
│                       │       │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-124249 
│                       │       │                  ╰ [11]: https://www.cve.org/CVERecord?id=CVE-2026-124249 
│                       │       ├ PublishedDate   : 2026-11-09T15:17:14.963Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T01:17:36.107Z 
│                       ├ [100] ╭ VulnerabilityID : CVE-2026-16052 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16052 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:d91bfcb4eeaa86a88768e4bd7d44c3a7626ae7389f70846826ad
│                       │       │                   86f0fcec873e 
│                       │       ├ Title           : python: python: Cookie restriction bypass via unescaped
│                       │       │                   semicolons in http.cookies.Morsel 
│                       │       ├ Description     : The http.cookies.Morsel class allows separator semicolons
│                       │       │                   in attribute
│                       │       │                   values
│                       │       │                   and includes them verbatim in all output formats. An
│                       │       │                   attacker who can
│                       │       │                   control
│                       │       │                   these values could use this to relax the cookie's Domain or
│                       │       │                    SameSite
│                       │       │                   restrictions. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-74 
│                       │       ├ VendorSeverity   ╭ amazon : 2 
│                       │       │                  ├ bitnami: 1 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 2.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 4.3 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16052 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/161707 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/161711 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/IZL4QUFV7PKGT2JYSU2DCBMLTWYJDGKZ
│                       │       │                  │      / 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-16052 
│                       │       │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-16052 
│                       │       ├ PublishedDate   : 2026-11-12T17:17:44.237Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T17:18:06.23Z 
│                       ├ [101] ╭ VulnerabilityID : CVE-2026-115559 
│                       │       ├ PkgID           : python3@3.14.8-r0 
│                       │       ├ PkgName         : python3 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.8-r0?arch=x86_64&distro=
│                       │       │                  │       3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 7d1b689cfbdfe34 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115559 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:922e222044c39fe07ced45abb39b89630ab0d47adfc452e6b4e7
│                       │       │                   1ceaa6ab094e 
│                       │       ├ Title           : python: python: Response injection in imaplib via unpurged
│                       │       │                   buffer during STARTTLS 
│                       │       ├ Description     : IMAP4.starttls() wraps the socket in TLS but leaves
│                       │       │                   self._readbuf, imaplib's own read-ahead buffer, untouched.
│                       │       │                   Any plaintext bytes that arrived in the same recv() as the
│                       │       │                   tagged OK to STARTTLS are returned by readline() after the
│                       │       │                   handshake, so the client treats them as the first responses
│                       │       │                    on the protected channel. A network attacker who cannot
│                       │       │                   break TLS can append forged lines after the server's OK,
│                       │       │                   let the handshake complete with the real server and a valid
│                       │       │                    certificate, and have the client accept the forged
│                       │       │                   CAPABILITY and the forged tagged completion of the next
│                       │       │                   command. This is the STARTTLS command/response injection
│                       │       │                   class of CVE-2011-0411. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-319 
│                       │       ├ VendorSeverity   ╭ amazon : 2 
│                       │       │                  ├ azure  : 2 
│                       │       │                  ├ bitnami: 2 
│                       │       │                  ╰ redhat : 1 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-115559 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/160369 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/160370 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/LVAGFOFG26QVXEM6VXXPRMMOZBHM4CVB
│                       │       │                  │      / 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115559 
│                       │       │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-115559 
│                       │       ├ PublishedDate   : 2026-11-10T19:19:11.053Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:26.107Z 
│                       ├ [102] ╭ VulnerabilityID : CVE-2026-115791 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115791 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:74b2941e9ea143051e2cbc0c1c05c247949723a906a118bd6ace
│                       │       │                   7864ebb637bc 
│                       │       ├ Title           : When tarfile or zipfile command line interface (CLI) is
│                       │       │                   used to  decom ... 
│                       │       ├ Description     : When tarfile or zipfile command line interface (CLI) is
│                       │       │                   used to
│                       │       │                   
│                       │       │                   decompress an archive, a Python script shadowing the stdlib
│                       │       │                    can be
│                       │       │                   created. Then if an error occurs during decompressing the
│                       │       │                   next file,
│                       │       │                   the newly created Python script is executed. This is
│                       │       │                   especially true
│                       │       │                   if the created Python is called traceback.py. The problem
│                       │       │                   is that
│                       │       │                   Python adds the current directory to sys.path when python
│                       │       │                   -m MODULE is
│                       │       │                   run, and the archive is also decompressed in the current
│                       │       │                   directory.
│                       │       │                   The fix removes sys.path[0] in gzip, tarfile and zipfile
│                       │       │                   command line
│                       │       │                   interface to prevent shadowing standard library modules
│                       │       │                   from extracted
│                       │       │                   files. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-829 
│                       │       ├ VendorSeverity   ╭ amazon : 3 
│                       │       │                  ╰ bitnami: 2 
│                       │       ├ CVSS             ─ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:A/VC:
│                       │       │                            │            H/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                            ╰ V40Score : 5.3 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/10
│                       │       │                  │      /30 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/161705 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/161706 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/ZKKA4Q7B35JEHSDIJNZ6TYKRDQJUHDAG
│                       │       │                  │      / 
│                       │       │                  ╰ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115791 
│                       │       ├ PublishedDate   : 2026-11-10T17:17:22.853Z 
│                       │       ╰ LastModifiedDate: 2026-11-11T05:19:25.817Z 
│                       ├ [103] ╭ VulnerabilityID : CVE-2026-107784 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107784 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:8e9523996a00fd36c538fa2e985fc48e981622f38709b18ca6b4
│                       │       │                   074d39615b5f 
│                       │       ├ Title           : python: python: Arbitrary file write via tarfile path
│                       │       │                   traversal on Windows 
│                       │       ├ Description     : On Windows, the tarfile "tar" and "data" extraction filters
│                       │       │                    did not reject member names or link targets that have a
│                       │       │                   drive but no root, such as "C:foo". When extracting to a
│                       │       │                   relative destination, such a member was written to the
│                       │       │                   current working directory of that drive instead of the
│                       │       │                   destination, and a symbolic link with such a target pointed
│                       │       │                    outside the destination. The filters now refuse these
│                       │       │                   member names and link targets with AbsolutePathError and
│                       │       │                   AbsoluteLinkError. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ╭ [0]: CWE-22 
│                       │       │                  ╰ [1]: CWE-59 
│                       │       ├ VendorSeverity   ╭ bitnami: 2 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/23
│                       │       │                  │      /18 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107784 
│                       │       │                  ├ [2]: https://github.com/python/cpython/issues/161323 
│                       │       │                  ├ [3]: https://github.com/python/cpython/pull/161334 
│                       │       │                  ├ [4]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/ANUOLPP6MFFJ45RT6XG2BRGZPFHMGDAS
│                       │       │                  │      / 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107784 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107784 
│                       │       ├ PublishedDate   : 2026-11-23T16:17:25.513Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T16:17:53.107Z 
│                       ├ [104] ╭ VulnerabilityID : CVE-2026-114583 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114583 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:d4fcf9d5386707a6b392db7539080e5ef61b01685ae9ddf5536e
│                       │       │                   d886219393c8 
│                       │       ├ Title           : python: python: Arbitrary file write via tarfile extraction
│                       │       │                    filter bypass 
│                       │       ├ Description     : tarfile.tar_filter could be bypassed using crafted link
│                       │       │                   entries, including symlinks with empty or directory-like
│                       │       │                   names, to redirect later archive members outside the
│                       │       │                   intended extraction directory. This allowed a malicious tar
│                       │       │                    archive to cause tarfile.extractall() with filter="tar" to
│                       │       │                    write files outside the destination directory, subject to
│                       │       │                   the permissions of the extracting process.
│                       │       │                   
│                       │       │                   This is the tarfile.tar_filter counterpart of
│                       │       │                   CVE-2026-7774, which covered tarfile.data_filter. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-22 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.9 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 6.2 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-114583 
│                       │       │                  ├ [2] : https://advisory.echohq.com/cve/cve-2026-114583 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [9] : https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [11]: https://github.com/cveproject/cvelistv5/tree/main/cv
│                       │       │                  │       es/2026/114xxx/cve-2026-114583.json 
│                       │       │                  ├ [12]: https://github.com/python/cpython 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/04d8fca7da2
│                       │       │                  │       cf3ebc0881fec8a53a1330c3b665d 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/0901ad4ffb2
│                       │       │                  │       2605f12b705d1c1197f0a01f0ba0b 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/bc93f8ad4c4
│                       │       │                  │       a0f92d184ec8fccc8ff8a651dcec2 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/c6ada401774
│                       │       │                  │       36e4e2533a7b252082b5f0c043477 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/e7e0b3523ad
│                       │       │                  │       6ba8472873dda594cf4021a16f8b5 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/f4401da82e2
│                       │       │                  │       baec5dab06cf070fbca77d53220f0 
│                       │       │                  ├ [19]: https://github.com/python/cpython/issues/160097 
│                       │       │                  ├ [20]: https://github.com/python/cpython/pull/160098 
│                       │       │                  ├ [21]: https://github.com/python/cpython/pull/160341 
│                       │       │                  ├ [22]: https://github.com/python/cpython/pull/160343 
│                       │       │                  ├ [23]: https://linux.oracle.com/cve/CVE-2026-114583.html 
│                       │       │                  ├ [24]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │       │                  ├ [25]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/43JOWPRAV5DI3VZ4FUEUAZOHCATXXO
│                       │       │                  │       CK/ 
│                       │       │                  ├ [26]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/43jowprav5di3vz4fueuazohcatxxo
│                       │       │                  │       ck 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-114583 
│                       │       │                  ├ [28]: https://nvd.nist.gov/vuln/detail/cve-2026-114583 
│                       │       │                  ├ [29]: https://security-tracker.debian.org/tracker/cve-2026
│                       │       │                  │       -114583 
│                       │       │                  ├ [30]: https://security.alpinelinux.org/vuln/cve-2026-114583 
│                       │       │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-114583 
│                       │       ├ PublishedDate   : 2026-10-22T21:17:16.543Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T13:17:35.597Z 
│                       ├ [105] ╭ VulnerabilityID : CVE-2026-115557 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115557 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:24cf48239c46841ff4d2f98ba1450da94cbb71e17aef054b54f1
│                       │       │                   280c8af312bc 
│                       │       ├ Title           : python: Distrust compromised eMudhra intermediate
│                       │       │                   certificates in Python ssl module 
│                       │       ├ Description     : Python has added a denylist for known compromised
│                       │       │                   certificates to the "ssl" module to ensure user safety even
│                       │       │                    without certificate revocation configured. Known
│                       │       │                   compromised certificates will automatically be rejected
│                       │       │                   regardless of the SSLContext policy configuration. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-299 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 4 
│                       │       │                  ├ bitnami    : 4 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:
│                       │       │                  │         │            H/VI:H/VA:H/SC:H/SI:H/SA:H 
│                       │       │                  │         ╰ V40Score : 9.4 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 6.8 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       0/29 
│                       │       │                  ├ [1] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       4/5 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-115557 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [6] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [10]: https://emudhra.we-have-a-problem.com/ 
│                       │       │                  ├ [11]: https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/21a50891ab4
│                       │       │                  │       be2e9955239e625ae2b40c6b1854d 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/36cd295f32f
│                       │       │                  │       c9ba19399e01abee91231440a41dd 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/48d9b2712cd
│                       │       │                  │       52206c7a5882d0fdca4863ed65e93 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/7dd8b4736a1
│                       │       │                  │       419750b94a388e6d158be15836fe6 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/98f0e4ed349
│                       │       │                  │       f370dc8a00366da1a9797e11c9ed5 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/a17d9ef5490
│                       │       │                  │       08133eadf20689b1f4787902efe5b 
│                       │       │                  ├ [19]: https://github.com/python/cpython/commit/af52b41afa4
│                       │       │                  │       330fb38583db553631baa2f122f90 
│                       │       │                  ├ [20]: https://github.com/python/cpython/commit/c7fd7edf7e0
│                       │       │                  │       d122a3973cf676fae21b6aaa650a8 
│                       │       │                  ├ [21]: https://github.com/python/cpython/commit/e2a9dd97ef9
│                       │       │                  │       571c710ac0afaa834c8879aebce78 
│                       │       │                  ├ [22]: https://github.com/python/cpython/commit/e4500d8a437
│                       │       │                  │       ee5b988a5410cb9b59d177aa01370 
│                       │       │                  ├ [23]: https://github.com/python/cpython/commit/e4f63e65a93
│                       │       │                  │       cf44c14274aa987e644b8c003625e 
│                       │       │                  ├ [24]: https://github.com/python/cpython/commit/e9bf2cf84ee
│                       │       │                  │       bf838a1edaa1c648c2b36345b99d3 
│                       │       │                  ├ [25]: https://github.com/python/cpython/issues/160040 
│                       │       │                  ├ [26]: https://github.com/python/cpython/pull/160042 
│                       │       │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-115557.html 
│                       │       │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98533.html 
│                       │       │                  ├ [29]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/FNAJMZV6XQYLVPABNINDMF3VF66AYL
│                       │       │                  │       W4/ 
│                       │       │                  ├ [30]: https://nvd.nist.gov/vuln/detail/CVE-2026-115557 
│                       │       │                  ├ [31]: https://ubuntu.com/security/notices/USN-9293-1 
│                       │       │                  ├ [32]: https://ubuntu.com/security/notices/USN-9531-1 
│                       │       │                  ╰ [33]: https://www.cve.org/CVERecord?id=CVE-2026-115557 
│                       │       ├ PublishedDate   : 2026-10-24T15:17:33.6Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T15:17:15Z 
│                       ├ [106] ╭ VulnerabilityID : CVE-2026-116566 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-116566 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:07cf217feb16abd98c57967fe2ca4ed057ceb5c86755c054a221
│                       │       │                   816b3f9457f9 
│                       │       ├ Title           : python: python: Security bypass via null byte truncation in
│                       │       │                    socket.getaddrinfo() 
│                       │       ├ Description     : socket.getaddrinfo() previously accepted null bytes within
│                       │       │                   *host* and *port* parameters which can cause the values to
│                       │       │                   be silently truncated. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-158 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ╰ rocky      : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:A/AC:L/AT:P/PR:H/UI:P/VC:
│                       │       │                  │         │            H/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 5.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       9/4 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:104736 
│                       │       │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-116566 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2563615 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-116566 
│                       │       │                  ├ [7] : https://errata.almalinux.org/9/ALSA-2026-104736.html 
│                       │       │                  ├ [8] : https://errata.rockylinux.org/RLSA-2026:104736 
│                       │       │                  ├ [9] : https://github.com/python/cpython/commit/131a3a66c5f
│                       │       │                  │       400b588f9fd2732a5ed4e89623ee3 
│                       │       │                  ├ [10]: https://github.com/python/cpython/issues/160898 
│                       │       │                  ├ [11]: https://github.com/python/cpython/pull/160899 
│                       │       │                  ├ [12]: https://linux.oracle.com/cve/CVE-2026-116566.html 
│                       │       │                  ├ [13]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │       │                  ├ [14]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/HCHE62VYTPYI6WOPJQDWUBR4CINBPS
│                       │       │                  │       M7/ 
│                       │       │                  ├ [15]: https://nvd.nist.gov/vuln/detail/CVE-2026-116566 
│                       │       │                  ╰ [16]: https://www.cve.org/CVERecord?id=CVE-2026-116566 
│                       │       ├ PublishedDate   : 2026-10-29T18:17:24.667Z 
│                       │       ╰ LastModifiedDate: 2026-10-30T18:17:23.903Z 
│                       ├ [107] ╭ VulnerabilityID : CVE-2026-119170 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119170 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:9dff1668fd9ac6c0b6ff9fa217e86fe479f26bf416be67b06573
│                       │       │                   d8dac05c50e5 
│                       │       ├ Title           : python: python: Cryptographic bypass via improper FIPS
│                       │       │                   algorithm enforcement in hashlib 
│                       │       ├ Description     : There was a regression in how FIPS algorithms were enforced
│                       │       │                    for the hashlib module. Only users that are using OpenSSL
│                       │       │                   in FIPS mode are affected. Only Python 3.14.10 is affected,
│                       │       │                    all other Python versions are unaffected. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-693 
│                       │       ├ VendorSeverity   ╭ bitnami: 3 
│                       │       │                  ├ photon : 3 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 8.2 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/06
│                       │       │                  │      /30 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-119170 
│                       │       │                  ├ [2]: https://github.com/python/cpython/issues/160923 
│                       │       │                  ├ [3]: https://github.com/python/cpython/pull/160984 
│                       │       │                  ├ [4]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/PXVTTOBPUMFJSSUXN6XCS7FC5DZOSZXK
│                       │       │                  │      / 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-119170 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-119170 
│                       │       ├ PublishedDate   : 2026-11-06T15:17:12.073Z 
│                       │       ╰ LastModifiedDate: 2026-11-07T01:17:01.81Z 
│                       ├ [108] ╭ VulnerabilityID : CVE-2026-12345 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-12345 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:a330dd41001ec75ea6e2feefb7fae78a598859870526d75c062a
│                       │       │                   d1d8e4187c4d 
│                       │       ├ Title           : python: python: Arbitrary file deletion via race condition
│                       │       │                   during temporary directory cleanup 
│                       │       ├ Description     : The cleanup of tempfile.TemporaryDirectory is vulnerable to
│                       │       │                    a race condition. An attacker who can modify the tree
│                       │       │                   during cleanup can replace a directory with a symbolic
│                       │       │                   link, causing files outside of the temporary directory to
│                       │       │                   be deleted or have their permissions and file flags reset,
│                       │       │                   with the privileges of the process performing the cleanup.
│                       │       │                   Note that platforms where
│                       │       │                   shutil.rmtree.avoids_symlink_attacks is false, remain
│                       │       │                   affected, and file flags may still be reset outside of the
│                       │       │                   tree on all platforms. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-59 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 1 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 5.9 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:H 
│                       │       │                            ╰ V3Score : 6.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/09/2
│                       │       │                  │       9/40 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-12345 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [9] : https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [11]: https://github.com/python/cpython/commit/0478b527881
│                       │       │                  │       17db4b831b3efd648f56b777628aa 
│                       │       │                  ├ [12]: https://github.com/python/cpython/commit/06ef3d43fda
│                       │       │                  │       f4da97af12fa694b4886092c4b970 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/458e7134a5a
│                       │       │                  │       f7f86aee9d21b51cf499b41aa4420 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/58ed0259cae
│                       │       │                  │       509a19138795df302fe60b544dc74 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/5b3dd2a4e0b
│                       │       │                  │       8bf5e998dca62d12db78877c21f57 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/5c20517a4fc
│                       │       │                  │       56683efe63a7751020db9573f538d 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/8fa0152f7db
│                       │       │                  │       d65b6341a7b00a56227127dc2ec99 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/aa17c688d2c
│                       │       │                  │       160969f2c8963f4454cdd139808e7 
│                       │       │                  ├ [19]: https://github.com/python/cpython/commit/ac0487e4206
│                       │       │                  │       0a39ce648e40f0a63e37391b2d816 
│                       │       │                  ├ [20]: https://github.com/python/cpython/commit/c39b52d00b4
│                       │       │                  │       2200aaadff679e2fe3f1006d57c58 
│                       │       │                  ├ [21]: https://github.com/python/cpython/commit/e1f3590f155
│                       │       │                  │       c6d66007e958c98c9d69316551993 
│                       │       │                  ├ [22]: https://github.com/python/cpython/commit/e82a65ade53
│                       │       │                  │       2d4204e9c507e462dbcce8815fb93 
│                       │       │                  ├ [23]: https://github.com/python/cpython/issues/157579 
│                       │       │                  ├ [24]: https://github.com/python/cpython/pull/157580 
│                       │       │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-12345.html 
│                       │       │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98615.html 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-12345 
│                       │       │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-12345 
│                       │       ├ PublishedDate   : 2026-09-29T18:17:14.707Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T01:17:36.28Z 
│                       ├ [109] ╭ VulnerabilityID : CVE-2026-124249 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124249 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:0a4bdf084609389f6aff214e79374ab556790acdc9ff5cff2d49
│                       │       │                   23eac05d5b19 
│                       │       ├ Title           : python: Python: Unauthorized cross-domain cookie deletion
│                       │       │                   via expired Set-Cookie headers 
│                       │       ├ Description     : http.cookiejar.CookieJar deleted a stored cookie when a
│                       │       │                   response carried an
│                       │       │                   already expired Set-Cookie header for it, using the Domain
│                       │       │                   and Path
│                       │       │                   attributes from the header without consulting the cookie
│                       │       │                   policy. A server
│                       │       │                   could therefore delete cookies belonging to other domains
│                       │       │                   from a shared
│                       │       │                   cookie jar, such as the one used by urllib's
│                       │       │                   HTTPCookieProcessor. The fix
│                       │       │                   consults the cookie policy before an expired cookie may
│                       │       │                   delete an existing
│                       │       │                   one, as required by RFC 6265 section 5.3. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-346 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ╰ redhat: 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/11/0
│                       │       │                  │       9/24 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124249 
│                       │       │                  ├ [2] : https://github.com/python/cpython/commit/4e9d037f1cf
│                       │       │                  │       c8e29efcb1f67bc668e06ff2b6643 
│                       │       │                  ├ [3] : https://github.com/python/cpython/commit/56d893d8d44
│                       │       │                  │       b75f2bd70d41d4a943346247d4603 
│                       │       │                  ├ [4] : https://github.com/python/cpython/commit/8eb3d2c1c41
│                       │       │                  │       ca7ce628554413981c1eb763a1494 
│                       │       │                  ├ [5] : https://github.com/python/cpython/commit/ac1d49f4fbb
│                       │       │                  │       33941475c5aa3cb663ab39d64cb73 
│                       │       │                  ├ [6] : https://github.com/python/cpython/commit/c43d8adf46d
│                       │       │                  │       7a73d9d8d4a671aa8d3f15467aca4 
│                       │       │                  ├ [7] : https://github.com/python/cpython/issues/161569 
│                       │       │                  ├ [8] : https://github.com/python/cpython/pull/161570 
│                       │       │                  ├ [9] : https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/Y6IKNZ2VZUS2L6CLQICSFUEMCLT7OL
│                       │       │                  │       TY/ 
│                       │       │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-124249 
│                       │       │                  ╰ [11]: https://www.cve.org/CVERecord?id=CVE-2026-124249 
│                       │       ├ PublishedDate   : 2026-11-09T15:17:14.963Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T01:17:36.107Z 
│                       ├ [110] ╭ VulnerabilityID : CVE-2026-16052 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16052 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:de48abaa2138da0f4e9948f6596bbf1d14db0026ca5c12329103
│                       │       │                   287f41d2cd66 
│                       │       ├ Title           : python: python: Cookie restriction bypass via unescaped
│                       │       │                   semicolons in http.cookies.Morsel 
│                       │       ├ Description     : The http.cookies.Morsel class allows separator semicolons
│                       │       │                   in attribute
│                       │       │                   values
│                       │       │                   and includes them verbatim in all output formats. An
│                       │       │                   attacker who can
│                       │       │                   control
│                       │       │                   these values could use this to relax the cookie's Domain or
│                       │       │                    SameSite
│                       │       │                   restrictions. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-74 
│                       │       ├ VendorSeverity   ╭ amazon : 2 
│                       │       │                  ├ bitnami: 1 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 2.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 4.3 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16052 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/161707 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/161711 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/IZL4QUFV7PKGT2JYSU2DCBMLTWYJDGKZ
│                       │       │                  │      / 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-16052 
│                       │       │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-16052 
│                       │       ├ PublishedDate   : 2026-11-12T17:17:44.237Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T17:18:06.23Z 
│                       ├ [111] ╭ VulnerabilityID : CVE-2026-115559 
│                       │       ├ PkgID           : python3-pyc@3.14.8-r0 
│                       │       ├ PkgName         : python3-pyc 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.8-r0?arch=x86_64&dis
│                       │       │                  │       tro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : e46287aff07cc345 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115559 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:614389d8fcc6fa84a70330df6ad100d07e713d3747a04c516e5d
│                       │       │                   e863901befb4 
│                       │       ├ Title           : python: python: Response injection in imaplib via unpurged
│                       │       │                   buffer during STARTTLS 
│                       │       ├ Description     : IMAP4.starttls() wraps the socket in TLS but leaves
│                       │       │                   self._readbuf, imaplib's own read-ahead buffer, untouched.
│                       │       │                   Any plaintext bytes that arrived in the same recv() as the
│                       │       │                   tagged OK to STARTTLS are returned by readline() after the
│                       │       │                   handshake, so the client treats them as the first responses
│                       │       │                    on the protected channel. A network attacker who cannot
│                       │       │                   break TLS can append forged lines after the server's OK,
│                       │       │                   let the handshake complete with the real server and a valid
│                       │       │                    certificate, and have the client accept the forged
│                       │       │                   CAPABILITY and the forged tagged completion of the next
│                       │       │                   command. This is the STARTTLS command/response injection
│                       │       │                   class of CVE-2011-0411. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-319 
│                       │       ├ VendorSeverity   ╭ amazon : 2 
│                       │       │                  ├ azure  : 2 
│                       │       │                  ├ bitnami: 2 
│                       │       │                  ╰ redhat : 1 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-115559 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/160369 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/160370 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/LVAGFOFG26QVXEM6VXXPRMMOZBHM4CVB
│                       │       │                  │      / 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115559 
│                       │       │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-115559 
│                       │       ├ PublishedDate   : 2026-11-10T19:19:11.053Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:26.107Z 
│                       ├ [112] ╭ VulnerabilityID : CVE-2026-115791 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115791 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:250866dd99d0ce236103acb7fe7abe693b7291ecc54d75d04209
│                       │       │                   3bf552c408b6 
│                       │       ├ Title           : When tarfile or zipfile command line interface (CLI) is
│                       │       │                   used to  decom ... 
│                       │       ├ Description     : When tarfile or zipfile command line interface (CLI) is
│                       │       │                   used to
│                       │       │                   
│                       │       │                   decompress an archive, a Python script shadowing the stdlib
│                       │       │                    can be
│                       │       │                   created. Then if an error occurs during decompressing the
│                       │       │                   next file,
│                       │       │                   the newly created Python script is executed. This is
│                       │       │                   especially true
│                       │       │                   if the created Python is called traceback.py. The problem
│                       │       │                   is that
│                       │       │                   Python adds the current directory to sys.path when python
│                       │       │                   -m MODULE is
│                       │       │                   run, and the archive is also decompressed in the current
│                       │       │                   directory.
│                       │       │                   The fix removes sys.path[0] in gzip, tarfile and zipfile
│                       │       │                   command line
│                       │       │                   interface to prevent shadowing standard library modules
│                       │       │                   from extracted
│                       │       │                   files. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-829 
│                       │       ├ VendorSeverity   ╭ amazon : 3 
│                       │       │                  ╰ bitnami: 2 
│                       │       ├ CVSS             ─ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:A/VC:
│                       │       │                            │            H/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                            ╰ V40Score : 5.3 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/10
│                       │       │                  │      /30 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/161705 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/161706 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/ZKKA4Q7B35JEHSDIJNZ6TYKRDQJUHDAG
│                       │       │                  │      / 
│                       │       │                  ╰ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115791 
│                       │       ├ PublishedDate   : 2026-11-10T17:17:22.853Z 
│                       │       ╰ LastModifiedDate: 2026-11-11T05:19:25.817Z 
│                       ├ [113] ╭ VulnerabilityID : CVE-2026-107784 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107784 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:c59e8f295b3f097ca750b50c5bd2507869ec9307fd2b6c83ae42
│                       │       │                   a0dfb3545b48 
│                       │       ├ Title           : python: python: Arbitrary file write via tarfile path
│                       │       │                   traversal on Windows 
│                       │       ├ Description     : On Windows, the tarfile "tar" and "data" extraction filters
│                       │       │                    did not reject member names or link targets that have a
│                       │       │                   drive but no root, such as "C:foo". When extracting to a
│                       │       │                   relative destination, such a member was written to the
│                       │       │                   current working directory of that drive instead of the
│                       │       │                   destination, and a symbolic link with such a target pointed
│                       │       │                    outside the destination. The filters now refuse these
│                       │       │                   member names and link targets with AbsolutePathError and
│                       │       │                   AbsoluteLinkError. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ╭ [0]: CWE-22 
│                       │       │                  ╰ [1]: CWE-59 
│                       │       ├ VendorSeverity   ╭ bitnami: 2 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/23
│                       │       │                  │      /18 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107784 
│                       │       │                  ├ [2]: https://github.com/python/cpython/issues/161323 
│                       │       │                  ├ [3]: https://github.com/python/cpython/pull/161334 
│                       │       │                  ├ [4]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/ANUOLPP6MFFJ45RT6XG2BRGZPFHMGDAS
│                       │       │                  │      / 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107784 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107784 
│                       │       ├ PublishedDate   : 2026-11-23T16:17:25.513Z 
│                       │       ╰ LastModifiedDate: 2026-11-24T16:17:53.107Z 
│                       ├ [114] ╭ VulnerabilityID : CVE-2026-114583 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-114583 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:32fc6f25c9f7d95d6b388a0135ce6b96797fb1b8cf86c227ee1f
│                       │       │                   d3175aeb7d02 
│                       │       ├ Title           : python: python: Arbitrary file write via tarfile extraction
│                       │       │                    filter bypass 
│                       │       ├ Description     : tarfile.tar_filter could be bypassed using crafted link
│                       │       │                   entries, including symlinks with empty or directory-like
│                       │       │                   names, to redirect later archive members outside the
│                       │       │                   intended extraction directory. This allowed a malicious tar
│                       │       │                    archive to cause tarfile.extractall() with filter="tar" to
│                       │       │                    write files outside the destination directory, subject to
│                       │       │                   the permissions of the extracting process.
│                       │       │                   
│                       │       │                   This is the tarfile.tar_filter counterpart of
│                       │       │                   CVE-2026-7774, which covered tarfile.data_filter. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-22 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 2 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.9 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 6.2 
│                       │       ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-114583 
│                       │       │                  ├ [2] : https://advisory.echohq.com/cve/cve-2026-114583 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [9] : https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [11]: https://github.com/cveproject/cvelistv5/tree/main/cv
│                       │       │                  │       es/2026/114xxx/cve-2026-114583.json 
│                       │       │                  ├ [12]: https://github.com/python/cpython 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/04d8fca7da2
│                       │       │                  │       cf3ebc0881fec8a53a1330c3b665d 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/0901ad4ffb2
│                       │       │                  │       2605f12b705d1c1197f0a01f0ba0b 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/bc93f8ad4c4
│                       │       │                  │       a0f92d184ec8fccc8ff8a651dcec2 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/c6ada401774
│                       │       │                  │       36e4e2533a7b252082b5f0c043477 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/e7e0b3523ad
│                       │       │                  │       6ba8472873dda594cf4021a16f8b5 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/f4401da82e2
│                       │       │                  │       baec5dab06cf070fbca77d53220f0 
│                       │       │                  ├ [19]: https://github.com/python/cpython/issues/160097 
│                       │       │                  ├ [20]: https://github.com/python/cpython/pull/160098 
│                       │       │                  ├ [21]: https://github.com/python/cpython/pull/160341 
│                       │       │                  ├ [22]: https://github.com/python/cpython/pull/160343 
│                       │       │                  ├ [23]: https://linux.oracle.com/cve/CVE-2026-114583.html 
│                       │       │                  ├ [24]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │       │                  ├ [25]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/43JOWPRAV5DI3VZ4FUEUAZOHCATXXO
│                       │       │                  │       CK/ 
│                       │       │                  ├ [26]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/43jowprav5di3vz4fueuazohcatxxo
│                       │       │                  │       ck 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-114583 
│                       │       │                  ├ [28]: https://nvd.nist.gov/vuln/detail/cve-2026-114583 
│                       │       │                  ├ [29]: https://security-tracker.debian.org/tracker/cve-2026
│                       │       │                  │       -114583 
│                       │       │                  ├ [30]: https://security.alpinelinux.org/vuln/cve-2026-114583 
│                       │       │                  ╰ [31]: https://www.cve.org/CVERecord?id=CVE-2026-114583 
│                       │       ├ PublishedDate   : 2026-10-22T21:17:16.543Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T13:17:35.597Z 
│                       ├ [115] ╭ VulnerabilityID : CVE-2026-115557 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.10-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115557 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:43f15b5687d54ed1b3c0e9a3635372c816b949835bfeb20ccf1c
│                       │       │                   bbabffab51c2 
│                       │       ├ Title           : python: Distrust compromised eMudhra intermediate
│                       │       │                   certificates in Python ssl module 
│                       │       ├ Description     : Python has added a denylist for known compromised
│                       │       │                   certificates to the "ssl" module to ensure user safety even
│                       │       │                    without certificate revocation configured. Known
│                       │       │                   compromised certificates will automatically be rejected
│                       │       │                   regardless of the SSLContext policy configuration. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-299 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 4 
│                       │       │                  ├ bitnami    : 4 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 3 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:
│                       │       │                  │         │            H/VI:H/VA:H/SC:H/SI:H/SA:H 
│                       │       │                  │         ╰ V40Score : 9.4 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 6.8 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       0/29 
│                       │       │                  ├ [1] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       4/5 
│                       │       │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-115557 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [6] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [9] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [10]: https://emudhra.we-have-a-problem.com/ 
│                       │       │                  ├ [11]: https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [12]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/21a50891ab4
│                       │       │                  │       be2e9955239e625ae2b40c6b1854d 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/36cd295f32f
│                       │       │                  │       c9ba19399e01abee91231440a41dd 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/48d9b2712cd
│                       │       │                  │       52206c7a5882d0fdca4863ed65e93 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/7dd8b4736a1
│                       │       │                  │       419750b94a388e6d158be15836fe6 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/98f0e4ed349
│                       │       │                  │       f370dc8a00366da1a9797e11c9ed5 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/a17d9ef5490
│                       │       │                  │       08133eadf20689b1f4787902efe5b 
│                       │       │                  ├ [19]: https://github.com/python/cpython/commit/af52b41afa4
│                       │       │                  │       330fb38583db553631baa2f122f90 
│                       │       │                  ├ [20]: https://github.com/python/cpython/commit/c7fd7edf7e0
│                       │       │                  │       d122a3973cf676fae21b6aaa650a8 
│                       │       │                  ├ [21]: https://github.com/python/cpython/commit/e2a9dd97ef9
│                       │       │                  │       571c710ac0afaa834c8879aebce78 
│                       │       │                  ├ [22]: https://github.com/python/cpython/commit/e4500d8a437
│                       │       │                  │       ee5b988a5410cb9b59d177aa01370 
│                       │       │                  ├ [23]: https://github.com/python/cpython/commit/e4f63e65a93
│                       │       │                  │       cf44c14274aa987e644b8c003625e 
│                       │       │                  ├ [24]: https://github.com/python/cpython/commit/e9bf2cf84ee
│                       │       │                  │       bf838a1edaa1c648c2b36345b99d3 
│                       │       │                  ├ [25]: https://github.com/python/cpython/issues/160040 
│                       │       │                  ├ [26]: https://github.com/python/cpython/pull/160042 
│                       │       │                  ├ [27]: https://linux.oracle.com/cve/CVE-2026-115557.html 
│                       │       │                  ├ [28]: https://linux.oracle.com/errata/ELSA-2026-98533.html 
│                       │       │                  ├ [29]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/FNAJMZV6XQYLVPABNINDMF3VF66AYL
│                       │       │                  │       W4/ 
│                       │       │                  ├ [30]: https://nvd.nist.gov/vuln/detail/CVE-2026-115557 
│                       │       │                  ├ [31]: https://ubuntu.com/security/notices/USN-9293-1 
│                       │       │                  ├ [32]: https://ubuntu.com/security/notices/USN-9531-1 
│                       │       │                  ╰ [33]: https://www.cve.org/CVERecord?id=CVE-2026-115557 
│                       │       ├ PublishedDate   : 2026-10-24T15:17:33.6Z 
│                       │       ╰ LastModifiedDate: 2026-11-02T15:17:15Z 
│                       ├ [116] ╭ VulnerabilityID : CVE-2026-116566 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-116566 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:21c5109a6130cd5de354ee5b930f9cb934c9aa99a18bdc5f9165
│                       │       │                   53e10646c1d3 
│                       │       ├ Title           : python: python: Security bypass via null byte truncation in
│                       │       │                    socket.getaddrinfo() 
│                       │       ├ Description     : socket.getaddrinfo() previously accepted null bytes within
│                       │       │                   *host* and *port* parameters which can cause the values to
│                       │       │                   be silently truncated. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-158 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ photon     : 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ╰ rocky      : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:A/AC:L/AT:P/PR:H/UI:P/VC:
│                       │       │                  │         │            H/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 5.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/2
│                       │       │                  │       9/4 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:104736 
│                       │       │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-116566 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2563615 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-116566 
│                       │       │                  ├ [7] : https://errata.almalinux.org/9/ALSA-2026-104736.html 
│                       │       │                  ├ [8] : https://errata.rockylinux.org/RLSA-2026:104736 
│                       │       │                  ├ [9] : https://github.com/python/cpython/commit/131a3a66c5f
│                       │       │                  │       400b588f9fd2732a5ed4e89623ee3 
│                       │       │                  ├ [10]: https://github.com/python/cpython/issues/160898 
│                       │       │                  ├ [11]: https://github.com/python/cpython/pull/160899 
│                       │       │                  ├ [12]: https://linux.oracle.com/cve/CVE-2026-116566.html 
│                       │       │                  ├ [13]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │       │                  ├ [14]: https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/HCHE62VYTPYI6WOPJQDWUBR4CINBPS
│                       │       │                  │       M7/ 
│                       │       │                  ├ [15]: https://nvd.nist.gov/vuln/detail/CVE-2026-116566 
│                       │       │                  ╰ [16]: https://www.cve.org/CVERecord?id=CVE-2026-116566 
│                       │       ├ PublishedDate   : 2026-10-29T18:17:24.667Z 
│                       │       ╰ LastModifiedDate: 2026-10-30T18:17:23.903Z 
│                       ├ [117] ╭ VulnerabilityID : CVE-2026-119170 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119170 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:aba3e1ea9d8e09daa0521d3365a131b749a3402e999c014e9f5e
│                       │       │                   61c9c7efad42 
│                       │       ├ Title           : python: python: Cryptographic bypass via improper FIPS
│                       │       │                   algorithm enforcement in hashlib 
│                       │       ├ Description     : There was a regression in how FIPS algorithms were enforced
│                       │       │                    for the hashlib module. Only users that are using OpenSSL
│                       │       │                   in FIPS mode are affected. Only Python 3.14.10 is affected,
│                       │       │                    all other Python versions are unaffected. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-693 
│                       │       ├ VendorSeverity   ╭ bitnami: 3 
│                       │       │                  ├ photon : 3 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 8.2 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:N 
│                       │       │                            ╰ V3Score : 5.9 
│                       │       ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/06
│                       │       │                  │      /30 
│                       │       │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-119170 
│                       │       │                  ├ [2]: https://github.com/python/cpython/issues/160923 
│                       │       │                  ├ [3]: https://github.com/python/cpython/pull/160984 
│                       │       │                  ├ [4]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/PXVTTOBPUMFJSSUXN6XCS7FC5DZOSZXK
│                       │       │                  │      / 
│                       │       │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-119170 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-119170 
│                       │       ├ PublishedDate   : 2026-11-06T15:17:12.073Z 
│                       │       ╰ LastModifiedDate: 2026-11-07T01:17:01.81Z 
│                       ├ [118] ╭ VulnerabilityID : CVE-2026-12345 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.9-r2 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-12345 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:f2ec7f9f27a6f65c3608130f441559acbf439aba426ccb9c5a75
│                       │       │                   6cc0d41b1880 
│                       │       ├ Title           : python: python: Arbitrary file deletion via race condition
│                       │       │                   during temporary directory cleanup 
│                       │       ├ Description     : The cleanup of tempfile.TemporaryDirectory is vulnerable to
│                       │       │                    a race condition. An attacker who can modify the tree
│                       │       │                   during cleanup can replace a directory with a symbolic
│                       │       │                   link, causing files outside of the temporary directory to
│                       │       │                   be deleted or have their permissions and file flags reset,
│                       │       │                   with the privileges of the process performing the cleanup.
│                       │       │                   Note that platforms where
│                       │       │                   shutil.rmtree.avoids_symlink_attacks is false, remain
│                       │       │                   affected, and file flags may still be reset outside of the
│                       │       │                   tree on all platforms. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-59 
│                       │       ├ VendorSeverity   ╭ alma       : 2 
│                       │       │                  ├ amazon     : 2 
│                       │       │                  ├ azure      : 1 
│                       │       │                  ├ bitnami    : 2 
│                       │       │                  ├ oracle-oval: 2 
│                       │       │                  ├ redhat     : 2 
│                       │       │                  ├ rocky      : 2 
│                       │       │                  ╰ ubuntu     : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 5.9 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I
│                       │       │                            │           :H/A:H 
│                       │       │                            ╰ V3Score : 6.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/09/2
│                       │       │                  │       9/40 
│                       │       │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:98615 
│                       │       │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-12345 
│                       │       │                  ├ [3] : https://bugzilla.redhat.com/2543492 
│                       │       │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2543492 
│                       │       │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │       │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-114583 
│                       │       │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-115557 
│                       │       │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │       │                  │       026-12345 
│                       │       │                  ├ [9] : https://errata.almalinux.org/10/ALSA-2026-98615.html 
│                       │       │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:98615 
│                       │       │                  ├ [11]: https://github.com/python/cpython/commit/0478b527881
│                       │       │                  │       17db4b831b3efd648f56b777628aa 
│                       │       │                  ├ [12]: https://github.com/python/cpython/commit/06ef3d43fda
│                       │       │                  │       f4da97af12fa694b4886092c4b970 
│                       │       │                  ├ [13]: https://github.com/python/cpython/commit/458e7134a5a
│                       │       │                  │       f7f86aee9d21b51cf499b41aa4420 
│                       │       │                  ├ [14]: https://github.com/python/cpython/commit/58ed0259cae
│                       │       │                  │       509a19138795df302fe60b544dc74 
│                       │       │                  ├ [15]: https://github.com/python/cpython/commit/5b3dd2a4e0b
│                       │       │                  │       8bf5e998dca62d12db78877c21f57 
│                       │       │                  ├ [16]: https://github.com/python/cpython/commit/5c20517a4fc
│                       │       │                  │       56683efe63a7751020db9573f538d 
│                       │       │                  ├ [17]: https://github.com/python/cpython/commit/8fa0152f7db
│                       │       │                  │       d65b6341a7b00a56227127dc2ec99 
│                       │       │                  ├ [18]: https://github.com/python/cpython/commit/aa17c688d2c
│                       │       │                  │       160969f2c8963f4454cdd139808e7 
│                       │       │                  ├ [19]: https://github.com/python/cpython/commit/ac0487e4206
│                       │       │                  │       0a39ce648e40f0a63e37391b2d816 
│                       │       │                  ├ [20]: https://github.com/python/cpython/commit/c39b52d00b4
│                       │       │                  │       2200aaadff679e2fe3f1006d57c58 
│                       │       │                  ├ [21]: https://github.com/python/cpython/commit/e1f3590f155
│                       │       │                  │       c6d66007e958c98c9d69316551993 
│                       │       │                  ├ [22]: https://github.com/python/cpython/commit/e82a65ade53
│                       │       │                  │       2d4204e9c507e462dbcce8815fb93 
│                       │       │                  ├ [23]: https://github.com/python/cpython/issues/157579 
│                       │       │                  ├ [24]: https://github.com/python/cpython/pull/157580 
│                       │       │                  ├ [25]: https://linux.oracle.com/cve/CVE-2026-12345.html 
│                       │       │                  ├ [26]: https://linux.oracle.com/errata/ELSA-2026-98615.html 
│                       │       │                  ├ [27]: https://nvd.nist.gov/vuln/detail/CVE-2026-12345 
│                       │       │                  ╰ [28]: https://www.cve.org/CVERecord?id=CVE-2026-12345 
│                       │       ├ PublishedDate   : 2026-09-29T18:17:14.707Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T01:17:36.28Z 
│                       ├ [119] ╭ VulnerabilityID : CVE-2026-124249 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124249 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:c4b268be6c24c448d3af2fff708e1a518c652efbb1932c05f128
│                       │       │                   d8a1c18e81ac 
│                       │       ├ Title           : python: Python: Unauthorized cross-domain cookie deletion
│                       │       │                   via expired Set-Cookie headers 
│                       │       ├ Description     : http.cookiejar.CookieJar deleted a stored cookie when a
│                       │       │                   response carried an
│                       │       │                   already expired Set-Cookie header for it, using the Domain
│                       │       │                   and Path
│                       │       │                   attributes from the header without consulting the cookie
│                       │       │                   policy. A server
│                       │       │                   could therefore delete cookies belonging to other domains
│                       │       │                   from a shared
│                       │       │                   cookie jar, such as the one used by urllib's
│                       │       │                   HTTPCookieProcessor. The fix
│                       │       │                   consults the cookie policy before an expired cookie may
│                       │       │                   delete an existing
│                       │       │                   one, as required by RFC 6265 section 5.3. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-346 
│                       │       ├ VendorSeverity   ╭ amazon: 2 
│                       │       │                  ╰ redhat: 2 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │       │                           │           L/A:N 
│                       │       │                           ╰ V3Score : 5.3 
│                       │       ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/11/0
│                       │       │                  │       9/24 
│                       │       │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124249 
│                       │       │                  ├ [2] : https://github.com/python/cpython/commit/4e9d037f1cf
│                       │       │                  │       c8e29efcb1f67bc668e06ff2b6643 
│                       │       │                  ├ [3] : https://github.com/python/cpython/commit/56d893d8d44
│                       │       │                  │       b75f2bd70d41d4a943346247d4603 
│                       │       │                  ├ [4] : https://github.com/python/cpython/commit/8eb3d2c1c41
│                       │       │                  │       ca7ce628554413981c1eb763a1494 
│                       │       │                  ├ [5] : https://github.com/python/cpython/commit/ac1d49f4fbb
│                       │       │                  │       33941475c5aa3cb663ab39d64cb73 
│                       │       │                  ├ [6] : https://github.com/python/cpython/commit/c43d8adf46d
│                       │       │                  │       7a73d9d8d4a671aa8d3f15467aca4 
│                       │       │                  ├ [7] : https://github.com/python/cpython/issues/161569 
│                       │       │                  ├ [8] : https://github.com/python/cpython/pull/161570 
│                       │       │                  ├ [9] : https://mail.python.org/archives/list/security-annou
│                       │       │                  │       nce@python.org/thread/Y6IKNZ2VZUS2L6CLQICSFUEMCLT7OL
│                       │       │                  │       TY/ 
│                       │       │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-124249 
│                       │       │                  ╰ [11]: https://www.cve.org/CVERecord?id=CVE-2026-124249 
│                       │       ├ PublishedDate   : 2026-11-09T15:17:14.963Z 
│                       │       ╰ LastModifiedDate: 2026-12-10T01:17:36.107Z 
│                       ├ [120] ╭ VulnerabilityID : CVE-2026-16052 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16052 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:041b6fe5c66a332fb555cb6c8b72aa10fb2903ce091425b70f15
│                       │       │                   0d54bcbcd683 
│                       │       ├ Title           : python: python: Cookie restriction bypass via unescaped
│                       │       │                   semicolons in http.cookies.Morsel 
│                       │       ├ Description     : The http.cookies.Morsel class allows separator semicolons
│                       │       │                   in attribute
│                       │       │                   values
│                       │       │                   and includes them verbatim in all output formats. An
│                       │       │                   attacker who can
│                       │       │                   control
│                       │       │                   these values could use this to relax the cookie's Domain or
│                       │       │                    SameSite
│                       │       │                   restrictions. 
│                       │       ├ Severity        : MEDIUM 
│                       │       ├ CweIDs           ─ [0]: CWE-74 
│                       │       ├ VendorSeverity   ╭ amazon : 2 
│                       │       │                  ├ bitnami: 1 
│                       │       │                  ╰ redhat : 2 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 2.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 4.3 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16052 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/161707 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/161711 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/IZL4QUFV7PKGT2JYSU2DCBMLTWYJDGKZ
│                       │       │                  │      / 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-16052 
│                       │       │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-16052 
│                       │       ├ PublishedDate   : 2026-11-12T17:17:44.237Z 
│                       │       ╰ LastModifiedDate: 2026-11-17T17:18:06.23Z 
│                       ├ [121] ╭ VulnerabilityID : CVE-2026-115559 
│                       │       ├ PkgID           : python3-pycache-pyc0@3.14.8-r0 
│                       │       ├ PkgName         : python3-pycache-pyc0 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.8-r0?arch=x
│                       │       │                  │       86_64&distro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : ada12408a183761f 
│                       │       ├ InstalledVersion: 3.14.8-r0 
│                       │       ├ FixedVersion    : 3.14.11-r0 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115559 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:186e1b04bdd620d75603ade5b395504031f51e95f6474974103e
│                       │       │                   1565d6fadfa8 
│                       │       ├ Title           : python: python: Response injection in imaplib via unpurged
│                       │       │                   buffer during STARTTLS 
│                       │       ├ Description     : IMAP4.starttls() wraps the socket in TLS but leaves
│                       │       │                   self._readbuf, imaplib's own read-ahead buffer, untouched.
│                       │       │                   Any plaintext bytes that arrived in the same recv() as the
│                       │       │                   tagged OK to STARTTLS are returned by readline() after the
│                       │       │                   handshake, so the client treats them as the first responses
│                       │       │                    on the protected channel. A network attacker who cannot
│                       │       │                   break TLS can append forged lines after the server's OK,
│                       │       │                   let the handshake complete with the real server and a valid
│                       │       │                    certificate, and have the client accept the forged
│                       │       │                   CAPABILITY and the forged tagged completion of the next
│                       │       │                   command. This is the STARTTLS command/response injection
│                       │       │                   class of CVE-2011-0411. 
│                       │       ├ Severity        : LOW 
│                       │       ├ CweIDs           ─ [0]: CWE-319 
│                       │       ├ VendorSeverity   ╭ amazon : 2 
│                       │       │                  ├ azure  : 2 
│                       │       │                  ├ bitnami: 2 
│                       │       │                  ╰ redhat : 1 
│                       │       ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:
│                       │       │                  │         │            N/VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │       │                  │         ╰ V40Score : 6.3 
│                       │       │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                       │       │                            │           :L/A:N 
│                       │       │                            ╰ V3Score : 3.7 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-115559 
│                       │       │                  ├ [1]: https://github.com/python/cpython/issues/160369 
│                       │       │                  ├ [2]: https://github.com/python/cpython/pull/160370 
│                       │       │                  ├ [3]: https://mail.python.org/archives/list/security-announ
│                       │       │                  │      ce@python.org/thread/LVAGFOFG26QVXEM6VXXPRMMOZBHM4CVB
│                       │       │                  │      / 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115559 
│                       │       │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-115559 
│                       │       ├ PublishedDate   : 2026-11-10T19:19:11.053Z 
│                       │       ╰ LastModifiedDate: 2026-11-16T19:17:26.107Z 
│                       ├ [122] ╭ VulnerabilityID : CVE-2026-140044 
│                       │       ├ PkgID           : ssl_client@1.38.0-r7 
│                       │       ├ PkgName         : ssl_client 
│                       │       ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r7?arch=x86_64&dist
│                       │       │                  │       ro=3.25.0_alpha20260805 
│                       │       │                  ╰ UID : 207fcb95ac5d81d1 
│                       │       ├ InstalledVersion: 1.38.0-r7 
│                       │       ├ FixedVersion    : 1.38.0-r9 
│                       │       ├ Status          : fixed 
│                       │       ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                       │       │                  │         489095da1010f5b0ac28f 
│                       │       │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                       │       │                            c7d178d228448d8a4bb0a 
│                       │       ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │       ├ DataSource       ╭ ID  : alpine 
│                       │       │                  ├ Name: Alpine Secdb 
│                       │       │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │       ├ Fingerprint     : sha256:4be9ca77e392fd621e2cebad4e914463c755a96007510c181bab
│                       │       │                   c778ed2f04f8 
│                       │       ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │       │                   HTTP daemon document root 
│                       │       ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │       │                    httpd without an explicit document root or
│                       │       │                   reduced-privilege user when HTTPD_OPTS is unset. In the
│                       │       │                   validated standard OpenRC boot path, the service runs as
│                       │       │                   UID/GID 0 with / as its working directory and listens on
│                       │       │                   port 80. Because BusyBox uses its current directory as the
│                       │       │                   default HTTP home, an unauthenticated network client can
│                       │       │                   retrieve URL-addressable files and special filesystem
│                       │       │                   objects that the root process can open. 
│                       │       ├ Severity        : HIGH 
│                       │       ├ CweIDs           ─ [0]: CWE-552 
│                       │       ├ VendorSeverity   ─ redhat: 3 
│                       │       ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:
│                       │       │                           │           N/A:N 
│                       │       │                           ╰ V3Score : 7.5 
│                       │       ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │       │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │       │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/0
│                       │       │                  │      6463674236653aa3ba0795479b04675c29e668c/main/busybox/
│                       │       │                  │      httpd.initd 
│                       │       │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit
│                       │       │                  │      /670c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │       │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │       │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64
│                       │       │                  │      /busybox-extras-openrc 
│                       │       │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │       ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │       ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ╰ [123] ╭ VulnerabilityID : CVE-2026-4738 
│                               ├ PkgID           : zlib@1.3.2-r1 
│                               ├ PkgName         : zlib 
│                               ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.25
│                               │                  │       .0_alpha20260805 
│                               │                  ╰ UID : 3169599ef260190d 
│                               ├ InstalledVersion: 1.3.2-r1 
│                               ├ FixedVersion    : 1.4-r0 
│                               ├ Status          : fixed 
│                               ├ Layer            ╭ Digest: sha256:77623dd71058ef7aa9ad89cc4d9752075b71ede95a4
│                               │                  │         489095da1010f5b0ac28f 
│                               │                  ╰ DiffID: sha256:b38a822c52d0dd5873ed17a4228883fd975ff11791e
│                               │                            c7d178d228448d8a4bb0a 
│                               ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                               ├ DataSource       ╭ ID  : alpine 
│                               │                  ├ Name: Alpine Secdb 
│                               │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                               ├ Fingerprint     : sha256:a30e2b4a8c13ebe82ca6f2f0c08c75c39634de121ee44eff0ed2
│                               │                   2ddc59286e6f 
│                               ├ Title           : Improper Restriction of Operations within the Bounds of a
│                               │                   Memory Buffe ... 
│                               ├ Description     : Improper Restriction of Operations within the Bounds of a
│                               │                   Memory Buffer vulnerability in OSGeo gdal
│                               │                   (frmts/zlib/contrib/infback9 modules). This vulnerability
│                               │                   is associated with program files inftree9.C‎.
│                               │                   
│                               │                   This issue affects gdal: before 3.11.0. 
│                               ├ Severity        : MEDIUM 
│                               ├ CweIDs           ─ [0]: CWE-119 
│                               ├ VendorSeverity   ╭ bitnami: 4 
│                               │                  ├ julia  : 4 
│                               │                  ╰ ubuntu : 2 
│                               ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:
│                               │                  │         │            H/VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU
│                               │                  │         │            :Y/R:U/V:C/RE:L/U:Amber 
│                               │                  │         ╰ V40Score : 9.4 
│                               │                  ╰ julia   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:
│                               │                            │            H/VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU
│                               │                            │            :Y/R:U/V:C/RE:L/U:Amber 
│                               │                            ╰ V40Score : 9.4 
│                               ├ References       ╭ [0]: https://github.com/OSGeo/gdal/pull/12244 
│                               │                  ├ [1]: https://github.com/advisories/GHSA-hp6p-5qh5-w9fj 
│                               │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-4738 
│                               │                  ├ [3]: https://ubuntu.com/security/notices/USN-9224-1 
│                               │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-4738 
│                               ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                               ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
