```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:build-lite (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3d525cc1d9c66d20b1ef33c0fbdd9ab52c337152475aade9c49b8
│                       │      │                   312017969f0 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a7c43fe09ad18b21ddc26f71c5d29e2d845986d93ed54ad051aca
│                       │      │                   e45260f5316 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7299a4dca4889ce333a677b5c8366a17da63b34816eac67b1e302
│                       │      │                   353c6f74172 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e8563575d18347f25d50b5e930819d5ac93a9d39f1833dc4bdfde
│                       │      │                   3386589a879 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                       │      │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                       │      │                  │      53495.html 
│                       │      │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                       │      │                  │      ec026adc311092 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091817.html 
│                       │      │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091818.html 
│                       │      │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                       │      │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250828/e7f90492/attachment.htm 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:031ce11d90eab0ad596096853116b8ec03df37255f1479caab666
│                       │      │                   cf0d5030b7b 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:63e5d6ebdd01deae71808f6e8b86909f211c393ff374a34dbe7d6
│                       │      │                   0c505a7c1f8 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:23c836a39df6be64e192681466479bf4c9372d9ed60dfe5621562
│                       │      │                   d88afee54a9 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f765a3022b8fd48c68f3de12a06c57cb24525080b3472e1e75c92
│                       │      │                   7de26cd4619 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                       │      │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                       │      │                  │      53495.html 
│                       │      │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                       │      │                  │      ec026adc311092 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091817.html 
│                       │      │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091818.html 
│                       │      │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                       │      │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250828/e7f90492/attachment.htm 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7f2b147ed1ba0d376c2ddba6aaa8d99ba8f8b571eb6f073817c61
│                       │      │                   c37bf46363d 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : A flaw was found in curl. Calling the curl_easy_pause
│                       │      │                   function from within an application callback triggers a
│                       │      │                   use-after-free (UAF) condition, where the system attempts to
│                       │      │                    access memory that has already been released. An attacker
│                       │      │                   capable of influencing application callback execution could
│                       │      │                   exploit this issue to crash the application, causing a
│                       │      │                   denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111480 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111480.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111480 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111480 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:79f9834be4854b427ab4cf3dd545b2951ec054d009d0f9b78abd2
│                       │      │                   09e2b19492a 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : A flaw was found in curl. When verifying security
│                       │      │                   certificates using Apple SecTrust, curl defers Online
│                       │      │                   Certificate Status Protocol (OCSP) staple evaluation
│                       │      │                   entirely to the system framework without conducting its own
│                       │      │                   validation checks. A remote server or network attacker can
│                       │      │                   exploit this weakness by serving unverified, stale, or
│                       │      │                   forged certificate status information during connection
│                       │      │                   setup. This flaw allows the connection to succeed despite
│                       │      │                   invalid status data, leading to improper certificate
│                       │      │                   validation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111484 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111484.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111484 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111484 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:af3b42d9a6ed7814b57fbcf2e39afd410e271887da47fa32f70f9
│                       │      │                   f2552586f4e 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A flaw was found in curl. When tearing down a network
│                       │      │                   connection that uses an OpenSSL provider via the multi
│                       │      │                   interface, curl can access memory after it has been freed. A
│                       │      │                    remote attacker could exploit this Use-After-Free (UAF)
│                       │      │                   memory corruption vulnerability to crash the application,
│                       │      │                   resulting in a denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111878 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111878.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111878 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111878 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:55c43193a4f0653264cc20a3e2939592f1688439690b2eb05c810
│                       │      │                   bfc6f4608c0 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : A flaw was found in curl. An attacker could cause a denial
│                       │      │                   of service (DoS) or potentially execute arbitrary code when
│                       │      │                   an application shuts down reusable secure network
│                       │      │                   connections. This issue occurs when libcurl improperly
│                       │      │                   manages memory context references for reusable Transport
│                       │      │                   Layer Security (TLS) connections configured with OpenSSL.
│                       │      │                   When a transfer handle is destroyed prematurely, the active
│                       │      │                   connection retains a pointer to freed memory, resulting in a
│                       │      │                    use-after-free condition upon connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111952 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111952.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111952 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111952 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:567ae14f69ed444b8e5cc7b72be760a4de1d2641fcb867abf751b
│                       │      │                   481b11b3028 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : A flaw was found in curl. When curl reuses a session handle
│                       │      │                   after a redirected request fails, it does not properly clear
│                       │      │                    the internal request state. A subsequent transfer using a
│                       │      │                   non-HTTP protocol on the reused handle can trigger a read of
│                       │      │                    previously freed memory. A remote attacker could exploit
│                       │      │                   this issue to cause an application crash, leading to a
│                       │      │                   denial of service, or potentially expose sensitive memory
│                       │      │                   contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111954 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111954.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111954 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111954 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8ca8d914a1f174792138fd683ee4b64bc2153d6b365c60cdd8656
│                       │      │                   b1e5684be13 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw was found in curl. When performing email transfers
│                       │      │                   over Simple Mail Transfer Protocol (SMTP) or Internet
│                       │      │                   Message Access Protocol (IMAP), clearing the header list and
│                       │      │                    subsequently duplicating the session handle causes curl to
│                       │      │                   access previously freed memory. An attacker could exploit
│                       │      │                   this vulnerability to crash the application, resulting in a
│                       │      │                   denial of service (DoS), or potentially access unauthorized
│                       │      │                   memory contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125700 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-125700.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-125700 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-125700 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:db0c556c3abbbd2d31c9ff345d4cd01c7bfd9a41700e494c58ccb
│                       │      │                   30961aa6d4e 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : A flaw was found in curl. A remote HTTP (Hypertext Transfer
│                       │      │                   Protocol) server can supply an excessively long cookie name
│                       │      │                   and value, causing curl to save a record in its cookie
│                       │      │                   storage file that exceeds line-length parsing limits.
│                       │      │                   Consequently, subsequent curl operations reading from that
│                       │      │                   cookie storage file prematurely stop parsing and ignore all
│                       │      │                   remaining valid cookies. This can result in unexpected
│                       │      │                   session or authentication failures for applications that
│                       │      │                   rely on saved cookies. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111481 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111481.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111481 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111481 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f6d2bba513d85d494da3bb1e99974ebe031bf7d593d841c62d7ba
│                       │      │                   f6270e3fa81 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : A flaw was found in curl. When establishing secure
│                       │      │                   connections, curl may improperly reuse a Transport Layer
│                       │      │                   Security (TLS) session created for one URL scheme when
│                       │      │                   connecting to the same hostname and port using a different
│                       │      │                   scheme. An unauthenticated remote attacker could exploit
│                       │      │                   this flaw by triggering requests across different protocols,
│                       │      │                    leading to connection failures and a denial of service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111950 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111950.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111950 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111950 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:dc02e982707477bdd31f656655d5ad98dee9427e80c473a512ef5
│                       │      │                   d05601ba6f3 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : A flaw was found in curl. When curl is instructed to save
│                       │      │                   downloads using server-provided filenames, a malicious
│                       │      │                   remote server can supply crafted HTTP response headers. This
│                       │      │                    flaw allows the server to trigger the unintended truncation
│                       │      │                    of existing local files, resulting in data loss. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111951 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111951.html 
│                       │                         ├ [2]: https://github.com/curl/curl-www/pull/660 
│                       │                         ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-111951 
│                       │                         ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-111951 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bdc84b21c6f982aff5d44d1e942d7af4f9621ec97027329bdad30
│                       │      │                   6f2b7469a93 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124333 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-124333.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124333 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124333 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c8694af04a306ac76fcfb88ad174eda02423663b37efb927319ae
│                       │      │                   4922c2889cf 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : A flaw was found in curl. An on-path attacker (a network
│                       │      │                   attacker positioned between the client and server) can
│                       │      │                   truncate a Secure Copy Protocol (SCP) file upload when curl
│                       │      │                   uses the libssh2 backend. By prematurely terminating the
│                       │      │                   transfer stream, the attacker causes curl to incorrectly
│                       │      │                   report a successful upload, leading to undetected incomplete
│                       │      │                    file transfers. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124334 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-124334.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124334 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124334 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:73043673a65f776aea65c7f8ea54c86b62ddb9707d217b3271d59
│                       │      │                   c2aac9c9d7c 
│                       │      ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                       │      ├ Description     : A flaw was found in curl. A malicious remote server can
│                       │      │                   improperly receive the user name and password configured for
│                       │      │                    a user's proxy server. This issue occurs when curl connects
│                       │      │                    to an HTTPS destination using the HTTP/3 protocol through
│                       │      │                   an HTTP/2 proxy. Consequently, an attacker controlling the
│                       │      │                   destination server can obtain proxy authentication
│                       │      │                   credentials, resulting in information disclosure. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ─ redhat: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125701 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-125701.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-125701 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-125701 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7b52c16743dd56cc6e3dc649dd95718c77f3b5c62cec6ec3c4ef0
│                       │      │                   79bf6c05c48 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : A flaw was found in curl. Calling the curl_easy_pause
│                       │      │                   function from within an application callback triggers a
│                       │      │                   use-after-free (UAF) condition, where the system attempts to
│                       │      │                    access memory that has already been released. An attacker
│                       │      │                   capable of influencing application callback execution could
│                       │      │                   exploit this issue to crash the application, causing a
│                       │      │                   denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111480 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111480.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111480 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111480 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7994f5cb9e6750e4002af418e99d6814fd416182f50d9ca20b0fb
│                       │      │                   e78432fcc50 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : A flaw was found in curl. When verifying security
│                       │      │                   certificates using Apple SecTrust, curl defers Online
│                       │      │                   Certificate Status Protocol (OCSP) staple evaluation
│                       │      │                   entirely to the system framework without conducting its own
│                       │      │                   validation checks. A remote server or network attacker can
│                       │      │                   exploit this weakness by serving unverified, stale, or
│                       │      │                   forged certificate status information during connection
│                       │      │                   setup. This flaw allows the connection to succeed despite
│                       │      │                   invalid status data, leading to improper certificate
│                       │      │                   validation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111484 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111484.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111484 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111484 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ac0ac274c3b5c5546a9f86aa22e802f8e0d10341c5aac0a11da48
│                       │      │                   af65bae65a9 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A flaw was found in curl. When tearing down a network
│                       │      │                   connection that uses an OpenSSL provider via the multi
│                       │      │                   interface, curl can access memory after it has been freed. A
│                       │      │                    remote attacker could exploit this Use-After-Free (UAF)
│                       │      │                   memory corruption vulnerability to crash the application,
│                       │      │                   resulting in a denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111878 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111878.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111878 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111878 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ee200ca6f8f734469b18898af0b31e91ae7a95583b7e0286b7812
│                       │      │                   9dd8df5d71f 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : A flaw was found in curl. An attacker could cause a denial
│                       │      │                   of service (DoS) or potentially execute arbitrary code when
│                       │      │                   an application shuts down reusable secure network
│                       │      │                   connections. This issue occurs when libcurl improperly
│                       │      │                   manages memory context references for reusable Transport
│                       │      │                   Layer Security (TLS) connections configured with OpenSSL.
│                       │      │                   When a transfer handle is destroyed prematurely, the active
│                       │      │                   connection retains a pointer to freed memory, resulting in a
│                       │      │                    use-after-free condition upon connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111952 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111952.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111952 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111952 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:24835a30d0bb17fc996e639f50461c1d8f417d20bb34907aa872b
│                       │      │                   30b20e6b9a3 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : A flaw was found in curl. When curl reuses a session handle
│                       │      │                   after a redirected request fails, it does not properly clear
│                       │      │                    the internal request state. A subsequent transfer using a
│                       │      │                   non-HTTP protocol on the reused handle can trigger a read of
│                       │      │                    previously freed memory. A remote attacker could exploit
│                       │      │                   this issue to cause an application crash, leading to a
│                       │      │                   denial of service, or potentially expose sensitive memory
│                       │      │                   contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111954 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111954.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111954 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111954 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5b3a4dabe8cbcf23e857419c42b1d67ff70413fd8a52c4a2dd947
│                       │      │                   8b84daf5341 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw was found in curl. When performing email transfers
│                       │      │                   over Simple Mail Transfer Protocol (SMTP) or Internet
│                       │      │                   Message Access Protocol (IMAP), clearing the header list and
│                       │      │                    subsequently duplicating the session handle causes curl to
│                       │      │                   access previously freed memory. An attacker could exploit
│                       │      │                   this vulnerability to crash the application, resulting in a
│                       │      │                   denial of service (DoS), or potentially access unauthorized
│                       │      │                   memory contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125700 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-125700.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-125700 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-125700 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ca3f07f60ce48d1c2e7e4c4f318442e41b745c39e5ee16b1e9808
│                       │      │                   4b63d7305b4 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : A flaw was found in curl. A remote HTTP (Hypertext Transfer
│                       │      │                   Protocol) server can supply an excessively long cookie name
│                       │      │                   and value, causing curl to save a record in its cookie
│                       │      │                   storage file that exceeds line-length parsing limits.
│                       │      │                   Consequently, subsequent curl operations reading from that
│                       │      │                   cookie storage file prematurely stop parsing and ignore all
│                       │      │                   remaining valid cookies. This can result in unexpected
│                       │      │                   session or authentication failures for applications that
│                       │      │                   rely on saved cookies. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111481 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111481.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111481 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111481 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:57115c6c42989d7daafee249dc0bd8585fec0a9c69297da47840b
│                       │      │                   276dc795fd6 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : A flaw was found in curl. When establishing secure
│                       │      │                   connections, curl may improperly reuse a Transport Layer
│                       │      │                   Security (TLS) session created for one URL scheme when
│                       │      │                   connecting to the same hostname and port using a different
│                       │      │                   scheme. An unauthenticated remote attacker could exploit
│                       │      │                   this flaw by triggering requests across different protocols,
│                       │      │                    leading to connection failures and a denial of service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111950 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111950.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111950 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111950 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:14d30cfad5729b8df62cf3097bd7f81b32fc4541b59e729986928
│                       │      │                   123c2b0f899 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : A flaw was found in curl. When curl is instructed to save
│                       │      │                   downloads using server-provided filenames, a malicious
│                       │      │                   remote server can supply crafted HTTP response headers. This
│                       │      │                    flaw allows the server to trigger the unintended truncation
│                       │      │                    of existing local files, resulting in data loss. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111951 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111951.html 
│                       │                         ├ [2]: https://github.com/curl/curl-www/pull/660 
│                       │                         ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-111951 
│                       │                         ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-111951 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fc522d15efd865ca6ac3b0eb792a44ce49dc69b2641c3f9b84b19
│                       │      │                   ea8a8d22d82 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124333 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-124333.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124333 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124333 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b75438f428c5c1aed1d3bd5de247c3150f755981c6e7f2d7095b8
│                       │      │                   e90eed39329 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : A flaw was found in curl. An on-path attacker (a network
│                       │      │                   attacker positioned between the client and server) can
│                       │      │                   truncate a Secure Copy Protocol (SCP) file upload when curl
│                       │      │                   uses the libssh2 backend. By prematurely terminating the
│                       │      │                   transfer stream, the attacker causes curl to incorrectly
│                       │      │                   report a successful upload, leading to undetected incomplete
│                       │      │                    file transfers. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124334 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-124334.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124334 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124334 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : curl-doc@8.23.0-r0 
│                       │      ├ PkgName         : curl-doc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl-doc@8.23.0-r0?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 8a3c885dec0e4b2c 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cd4482782debec86cd744e40e6171c9abb059717e9dddb90568e0
│                       │      │                   ea13088450c 
│                       │      ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                       │      ├ Description     : A flaw was found in curl. A malicious remote server can
│                       │      │                   improperly receive the user name and password configured for
│                       │      │                    a user's proxy server. This issue occurs when curl connects
│                       │      │                    to an HTTPS destination using the HTTP/3 protocol through
│                       │      │                   an HTTP/2 proxy. Consequently, an attacker controlling the
│                       │      │                   destination server can obtain proxy authentication
│                       │      │                   credentials, resulting in information disclosure. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ─ redhat: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125701 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-125701.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-125701 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-125701 
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-137717 
│                       │      ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0 
│                       │      │                  ╰ UID : 4a1c61d68d85b114 
│                       │      ├ InstalledVersion: 1.22.3-r0 
│                       │      ├ FixedVersion    : 1.22.4-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-137717 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c7187b9f11037d57c6399ed5810d6a06fdd8325c45887bc7b1dc0
│                       │      │                   95308ddb6f1 
│                       │      ├ Title           : krb5: krb5: Denial of Service via KDC stack exhaustion 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) 1.10 through 1.22.x before
│                       │      │                   1.22.4, an unauthenticated attacker can crash the KDC by
│                       │      │                   exhausting its stack, by using many padata elements in an
│                       │      │                   AS-REQ. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-674 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-137717 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-137717 
│                       │      │                  ├ [2]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-137717 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:23.5Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T16:18:12.8Z 
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-131917 
│                       │      ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0 
│                       │      │                  ╰ UID : 4a1c61d68d85b114 
│                       │      ├ InstalledVersion: 1.22.3-r0 
│                       │      ├ FixedVersion    : 1.22.4-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-131917 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:d21567a34336c419bf586e5810f8f8ae8fb05204ed30b1d025afb
│                       │      │                   83af2c753f2 
│                       │      ├ Title           : krb5: krb5: Denial of Service via password-change service
│                       │      │                   ping-pong loop 
│                       │      ├ Description     : MIT krb5 (aka Kerberos 5) before 1.22.4 is vulnerable to a
│                       │      │                   ping-pong denial of service attack against kadmind via the
│                       │      │                   password-change service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-405 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-131917 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-131917 
│                       │      │                  ├ [2]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-131917 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:19.547Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T16:18:06.45Z 
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-131918 
│                       │      ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0 
│                       │      │                  ╰ UID : 4a1c61d68d85b114 
│                       │      ├ InstalledVersion: 1.22.3-r0 
│                       │      ├ FixedVersion    : 1.22.4-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-131918 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b845d3e8311bf466209c0c19cf4eb44b1a1d25769c521598e6ed8
│                       │      │                   2c139bd8d6a 
│                       │      ├ Title           : krb5: krb5: Unauthorized ticket parameter modification via
│                       │      │                   skipped authenticator checksum validation 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) before 1.22.4, the KDC skips
│                       │      │                   the TGS authenticator checksum validation if the request
│                       │      │                   cannot be decoded by the KDC's simple ASN.1 DER decoder.
│                       │      │                   Using this flaw, an attacker who records a TGS request can
│                       │      │                   cause the KDC to issue tickets with parameters of the
│                       │      │                   attacker's choosing for the next few minutes. The attacker
│                       │      │                   will not obtain the issued tickets' session keys, and thus
│                       │      │                   cannot authenticate to application servers using them. An
│                       │      │                   attacker could use this vulnerability to falsify messages in
│                       │      │                    the KDC log. An attacker with privileges under the
│                       │      │                   traditional S4U2Proxy authorization model, but not the
│                       │      │                   ok-to-auth-as-delegate privilege, could use this attack to
│                       │      │                   create false evidence tickets. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-347 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-131918 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-131918 
│                       │      │                  ├ [2]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-131918 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:19.707Z 
│                       │      ╰ LastModifiedDate: 2026-12-17T19:18:09.06Z 
│                       ├ [35] ╭ VulnerabilityID : CVE-2026-138338 
│                       │      ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0 
│                       │      │                  ╰ UID : 4a1c61d68d85b114 
│                       │      ├ InstalledVersion: 1.22.3-r0 
│                       │      ├ FixedVersion    : 1.22.4-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-138338 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:66b55ee2d2554581e90a905779912211f0840846605d9b9088bf6
│                       │      │                   2b53e077239 
│                       │      ├ Title           : krb5: krb5: Account lockout bypass via multiple PA-DATA
│                       │      │                   elements 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │      │                   1.22.4, an attacker can circumvent the account lockout
│                       │      │                   system by sending multiple pa-data elements in an AS-REQ. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-307 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-138338 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-138338 
│                       │      │                  ├ [2]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-138338 
│                       │      ├ PublishedDate   : 2026-12-15T03:17:52.053Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T17:17:52.237Z 
│                       ├ [36] ╭ VulnerabilityID : CVE-2026-144714 
│                       │      ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0 
│                       │      │                  ╰ UID : 4a1c61d68d85b114 
│                       │      ├ InstalledVersion: 1.22.3-r0 
│                       │      ├ FixedVersion    : 1.22.4-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-144714 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b88eaa7c2657cd74b705d6809e4236ca5975a35396d890a756051
│                       │      │                   db7347eeb97 
│                       │      ├ Title           : krb5: krb5: Denial of service via excessive memory
│                       │      │                   consumption during cross-realm principal lookup 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) before 1.22.4, an authenticated
│                       │      │                    attacker can exhaust the memory resources of a KDC via a
│                       │      │                   single request, due to quadratic memory consumption in the
│                       │      │                   process of looking for an alternate cross-realm TGS
│                       │      │                   principal. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-789 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-144714 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-144714 
│                       │      │                  ├ [2]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-144714 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:26.423Z 
│                       │      ╰ LastModifiedDate: 2026-12-17T19:18:16.957Z 
│                       ├ [37] ╭ VulnerabilityID : CVE-2026-144716 
│                       │      ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0 
│                       │      │                  ╰ UID : 4a1c61d68d85b114 
│                       │      ├ InstalledVersion: 1.22.3-r0 
│                       │      ├ FixedVersion    : 1.22.4-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-144716 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1623b160d8bb71539deb733bd271c914570916c713d87f4b32f3a
│                       │      │                   c361e7f6cd3 
│                       │      ├ Title           : krb5: krb5: Information disclosure via principal
│                       │      │                   impersonation in iprop service 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) 1.7 through 1.22.x before
│                       │      │                   1.22.4, an attacker in possession of a two-component
│                       │      │                   principal whose first component is a left substring of
│                       │      │                   "kiprop" can authenticate to kadmind's iprop service as any
│                       │      │                   client principal and obtain access to Kerberos database
│                       │      │                   contents, including key data encrypted in the database
│                       │      │                   master key. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-289 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-144716 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-144716 
│                       │      │                  ├ [2]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-144716 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:26.593Z 
│                       │      ╰ LastModifiedDate: 2026-12-17T20:18:11.09Z 
│                       ├ [38] ╭ VulnerabilityID : CVE-2026-144713 
│                       │      ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │      ├ PkgName         : krb5-libs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro
│                       │      │                  │       =3.25.0 
│                       │      │                  ╰ UID : 4a1c61d68d85b114 
│                       │      ├ InstalledVersion: 1.22.3-r0 
│                       │      ├ FixedVersion    : 1.22.4-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-144713 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:aedc7706b33e47039eeeedf715126c295722bcf94ad623de0a8aa
│                       │      │                   7a11343f7e9 
│                       │      ├ Title           : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │      │                   1.22.4, an atta ... 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │      │                   1.22.4, an attacker with control of a Kerberos realm
│                       │      │                   connected to the local realm can issue tickets whose clients
│                       │      │                    improperly match rule-based auth_to_local configuration
│                       │      │                   directives intended to match principals in other realms. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-863 
│                       │      ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:26.257Z 
│                       │      ╰ LastModifiedDate: 2026-12-16T21:21:31.643Z 
│                       ├ [39] ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b37d363689882e9deea3af551f0e23ead318efe02aca5a0702cd2
│                       │      │                   3b11f11668b 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : A flaw was found in curl. Calling the curl_easy_pause
│                       │      │                   function from within an application callback triggers a
│                       │      │                   use-after-free (UAF) condition, where the system attempts to
│                       │      │                    access memory that has already been released. An attacker
│                       │      │                   capable of influencing application callback execution could
│                       │      │                   exploit this issue to crash the application, causing a
│                       │      │                   denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111480 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111480.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111480 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111480 
│                       ├ [40] ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:83ab36ab5d7b66c639bb645851924ffa962bd45795946b22869ab
│                       │      │                   c75dbf71004 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : A flaw was found in curl. When verifying security
│                       │      │                   certificates using Apple SecTrust, curl defers Online
│                       │      │                   Certificate Status Protocol (OCSP) staple evaluation
│                       │      │                   entirely to the system framework without conducting its own
│                       │      │                   validation checks. A remote server or network attacker can
│                       │      │                   exploit this weakness by serving unverified, stale, or
│                       │      │                   forged certificate status information during connection
│                       │      │                   setup. This flaw allows the connection to succeed despite
│                       │      │                   invalid status data, leading to improper certificate
│                       │      │                   validation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111484 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111484.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111484 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111484 
│                       ├ [41] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3fff5674eca8f314e039edc2a1c04dd360e664cf15f169c9515db
│                       │      │                   16fb671efd8 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A flaw was found in curl. When tearing down a network
│                       │      │                   connection that uses an OpenSSL provider via the multi
│                       │      │                   interface, curl can access memory after it has been freed. A
│                       │      │                    remote attacker could exploit this Use-After-Free (UAF)
│                       │      │                   memory corruption vulnerability to crash the application,
│                       │      │                   resulting in a denial of service. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111878 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111878.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111878 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111878 
│                       ├ [42] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6ec2636ca72a2f887dd6e995219dc1a3dac9cc88f92b3d7113232
│                       │      │                   f56f4eb0cdc 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : A flaw was found in curl. An attacker could cause a denial
│                       │      │                   of service (DoS) or potentially execute arbitrary code when
│                       │      │                   an application shuts down reusable secure network
│                       │      │                   connections. This issue occurs when libcurl improperly
│                       │      │                   manages memory context references for reusable Transport
│                       │      │                   Layer Security (TLS) connections configured with OpenSSL.
│                       │      │                   When a transfer handle is destroyed prematurely, the active
│                       │      │                   connection retains a pointer to freed memory, resulting in a
│                       │      │                    use-after-free condition upon connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111952 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111952.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111952 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111952 
│                       ├ [43] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a188c2137a65488c07fa38ed9fe91d7b62bd5445d6d1213d8a6b9
│                       │      │                   c58be11c901 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : A flaw was found in curl. When curl reuses a session handle
│                       │      │                   after a redirected request fails, it does not properly clear
│                       │      │                    the internal request state. A subsequent transfer using a
│                       │      │                   non-HTTP protocol on the reused handle can trigger a read of
│                       │      │                    previously freed memory. A remote attacker could exploit
│                       │      │                   this issue to cause an application crash, leading to a
│                       │      │                   denial of service, or potentially expose sensitive memory
│                       │      │                   contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111954 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111954.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111954 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111954 
│                       ├ [44] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6ea1719b6ebc9e9e0996c80018818f38accbfa91801096933f1f3
│                       │      │                   c2f47a15a46 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw was found in curl. When performing email transfers
│                       │      │                   over Simple Mail Transfer Protocol (SMTP) or Internet
│                       │      │                   Message Access Protocol (IMAP), clearing the header list and
│                       │      │                    subsequently duplicating the session handle causes curl to
│                       │      │                   access previously freed memory. An attacker could exploit
│                       │      │                   this vulnerability to crash the application, resulting in a
│                       │      │                   denial of service (DoS), or potentially access unauthorized
│                       │      │                   memory contents. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125700 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-125700.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-125700 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-125700 
│                       ├ [45] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2f49c58277fea0e55ac551aa327ab1020ce13d567af5e6158267a
│                       │      │                   d98e2093589 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : A flaw was found in curl. A remote HTTP (Hypertext Transfer
│                       │      │                   Protocol) server can supply an excessively long cookie name
│                       │      │                   and value, causing curl to save a record in its cookie
│                       │      │                   storage file that exceeds line-length parsing limits.
│                       │      │                   Consequently, subsequent curl operations reading from that
│                       │      │                   cookie storage file prematurely stop parsing and ignore all
│                       │      │                   remaining valid cookies. This can result in unexpected
│                       │      │                   session or authentication failures for applications that
│                       │      │                   rely on saved cookies. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111481 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111481.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111481 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111481 
│                       ├ [46] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:132f85a395c067253b0f6a53e537e8ff5b0ad300c9f3c27ca5f34
│                       │      │                   7ba27e2eba9 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : A flaw was found in curl. When establishing secure
│                       │      │                   connections, curl may improperly reuse a Transport Layer
│                       │      │                   Security (TLS) session created for one URL scheme when
│                       │      │                   connecting to the same hostname and port using a different
│                       │      │                   scheme. An unauthenticated remote attacker could exploit
│                       │      │                   this flaw by triggering requests across different protocols,
│                       │      │                    leading to connection failures and a denial of service
│                       │      │                   (DoS). 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111950 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111950.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-111950 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-111950 
│                       ├ [47] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:94da38f654700b55d8f11b239a29aaebcfe685a929fb97ba34582
│                       │      │                   ab7971bf424 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : A flaw was found in curl. When curl is instructed to save
│                       │      │                   downloads using server-provided filenames, a malicious
│                       │      │                   remote server can supply crafted HTTP response headers. This
│                       │      │                    flaw allows the server to trigger the unintended truncation
│                       │      │                    of existing local files, resulting in data loss. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111951 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-111951.html 
│                       │                         ├ [2]: https://github.com/curl/curl-www/pull/660 
│                       │                         ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-111951 
│                       │                         ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-111951 
│                       ├ [48] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ffeb641e68f1ebd1ee5003df76ca64f69cce2e4d3058cb50be439
│                       │      │                   79ce828a9b0 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124333 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-124333.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124333 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124333 
│                       ├ [49] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:90a2bd7b4b05bbdc3b16e9834f0b6cdccdab796857deb01fc22ff
│                       │      │                   285bf04204a 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : A flaw was found in curl. An on-path attacker (a network
│                       │      │                   attacker positioned between the client and server) can
│                       │      │                   truncate a Secure Copy Protocol (SCP) file upload when curl
│                       │      │                   uses the libssh2 backend. By prematurely terminating the
│                       │      │                   transfer stream, the attacker causes curl to incorrectly
│                       │      │                   report a successful upload, leading to undetected incomplete
│                       │      │                    file transfers. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124334 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-124334.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124334 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124334 
│                       ├ [50] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:52c90503fb9989facc944760bfb20fdaaa0fa67517e8e3aa6119e
│                       │      │                   b4db64d92d2 
│                       │      ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                       │      ├ Description     : A flaw was found in curl. A malicious remote server can
│                       │      │                   improperly receive the user name and password configured for
│                       │      │                    a user's proxy server. This issue occurs when curl connects
│                       │      │                    to an HTTPS destination using the HTTP/3 protocol through
│                       │      │                   an HTTP/2 proxy. Consequently, an attacker controlling the
│                       │      │                   destination server can obtain proxy authentication
│                       │      │                   credentials, resulting in information disclosure. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ─ redhat: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125701 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-125701.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-125701 
│                       │                         ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-125701 
│                       ├ [51] ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f42919a69eef9cf7d391e3cc6d95e693bd62ad37375d47a3aaf74
│                       │      │                   dca30da3e9a 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [52] ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cf51cec3b990de63edfb1ab17dbc7ab87f2e4226451a75999fccd
│                       │      │                   a6cc1680686 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [53] ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a63d0499284ec9ab66a30e32f8994db9b15ee497ab91a313f770e
│                       │      │                   7bab784a581 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [54] ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f51f38d14090b129fbf52951ed487927c0ffb7ec2a61430829f01
│                       │      │                   2505e8d4eef 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                       │      │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                       │      │                  │      53495.html 
│                       │      │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                       │      │                  │      ec026adc311092 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091817.html 
│                       │      │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091818.html 
│                       │      │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                       │      │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250828/e7f90492/attachment.htm 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [55] ╭ VulnerabilityID : CVE-2026-152830 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152830 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:078b488d19f3cff06ff3a2ac93e62a746c732007ca62ca4d7f2e6
│                       │      │                   78cfcefafdc 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [56] ╭ VulnerabilityID : CVE-2026-152831 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152831 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5c14575d34c98b9bbd071550a312b5d33fb4704f60b775fa09f7a
│                       │      │                   ece9b1b09c5 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [57] ╭ VulnerabilityID : CVE-2026-152832 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152832 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:506c9b7332022fd35bf12a6c58c4a0292c4d2d09a00facdfdb8b5
│                       │      │                   1d5b1fb2ddb 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [58] ╭ VulnerabilityID : CVE-2026-152833 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152833 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8563045717d4e70a44487deaf4ff7ab875eff31570bd9654fd18f
│                       │      │                   da3bac00f55 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [59] ╭ VulnerabilityID : CVE-2026-152834 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152834 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:41534a75cff5349242cfff7a41afe6ae35fbf780b184434ba11e4
│                       │      │                   840399b8c4a 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [60] ╭ VulnerabilityID : CVE-2026-152835 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152835 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7c54ba4e036ed3407f04503cf6b51555316f6808fc73aff1253c3
│                       │      │                   73e9af71f74 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [61] ╭ VulnerabilityID : CVE-2026-152836 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152836 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6aa6c538d707a3bb0c03add6205b59a3fa8fb622977cc0c8c8f08
│                       │      │                   79adab0f59e 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [62] ╭ VulnerabilityID : CVE-2026-152837 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152837 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:99cc526158568be4af501f7f1e7fcaa06c8fc5205246bcf26bbb4
│                       │      │                   21d19641340 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [63] ╭ VulnerabilityID : CVE-2026-152838 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152838 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:16a634cb73718898c0e7d3ce4dfb622a4207a1e22b3c89a466164
│                       │      │                   5a728fc6665 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [64] ╭ VulnerabilityID : CVE-2026-152839 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152839 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:407f5ca9be2e24c327012388ec16980f2559dbb79046ec2af3b05
│                       │      │                   55f61c90145 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [65] ╭ VulnerabilityID : CVE-2026-152840 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152840 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1ed77eca32a3611d0c199910a507a83b1618902d38ef70237a794
│                       │      │                   2935e309a4b 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [66] ╭ VulnerabilityID : CVE-2026-152841 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152841 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9b2f9cbbe63d30d250ba9aa3f99dbe6b78f39406ba62b1f383a7c
│                       │      │                   15d213422b7 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [67] ╭ VulnerabilityID : CVE-2026-152842 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152842 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4eeec46c3dafa8d5ccff8dd60c40243fcb2c5146aefc479da63e5
│                       │      │                   27fcb29e27f 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [68] ╭ VulnerabilityID : CVE-2026-152843 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152843 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:638f04f4f7307ae11d8478939e831d0608dac72bdb6ab175a0620
│                       │      │                   e667c6d1113 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [69] ╭ VulnerabilityID : CVE-2026-152844 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152844 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7b71c1b336e03f4ba0954f963dd4e0ffeddb407c3883ddcaad41f
│                       │      │                   b04c5a2a8f3 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [70] ╭ VulnerabilityID : CVE-2026-152845 
│                       │      ├ PkgID           : tshark@4.6.10-r1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/tshark@4.6.10-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0 
│                       │      │                  ╰ UID : d5139e189d8be9fa 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152845 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:67f296d7128e4da6b48920147883251da95503bbdccce9adc2e1c
│                       │      │                   43c7724eb6f 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [71] ╭ VulnerabilityID : CVE-2026-152830 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152830 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ed31ab63b3c06523596f018d3d3b159b97f99333999deb084f725
│                       │      │                   541045ba2e5 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [72] ╭ VulnerabilityID : CVE-2026-152831 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152831 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:86bea69a2e7b0ea37d53d55a384119d32f671e7a88f632b3a95bf
│                       │      │                   4a3c60ad76f 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [73] ╭ VulnerabilityID : CVE-2026-152832 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152832 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:99971264bbfc51c363551913626fd8ec4c98d306eac70a4ade5eb
│                       │      │                   d66775332d3 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [74] ╭ VulnerabilityID : CVE-2026-152833 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152833 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:89dbd64d8b418ea3d3174c5f3702d962d8314c89bcc837cb157b0
│                       │      │                   8d187684180 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [75] ╭ VulnerabilityID : CVE-2026-152834 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152834 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e4b14f8e2e6084e8eb44105e4ccb224393012e35db0397c13db52
│                       │      │                   04b69ade9c6 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [76] ╭ VulnerabilityID : CVE-2026-152835 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152835 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8425eec61af0b83f5996139d7df4d122fe4b0a2d7b7d892e7a116
│                       │      │                   aacf921f4e8 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [77] ╭ VulnerabilityID : CVE-2026-152836 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152836 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1b8df8673b9a2683f3439983ad6778d1afdce53d575bf9326e251
│                       │      │                   bf3a3c8772f 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [78] ╭ VulnerabilityID : CVE-2026-152837 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152837 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:630e0507de863296c1497afef29b74e0c4187d29ba035330d33f0
│                       │      │                   9c6189c9dfb 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [79] ╭ VulnerabilityID : CVE-2026-152838 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152838 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0d4d30d2c3ca68dd11c2d4f0c354391b92d29039e116cfeb366ae
│                       │      │                   bac9bd0ce38 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [80] ╭ VulnerabilityID : CVE-2026-152839 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152839 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:94df3f389ae9a708cf715a2ef9d573be61bdca284ac2159909290
│                       │      │                   0a764c318db 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [81] ╭ VulnerabilityID : CVE-2026-152840 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152840 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8f17ecdfea7e8a144fb3c584b404bcd878447391773423ea519c3
│                       │      │                   7c65d99c74f 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [82] ╭ VulnerabilityID : CVE-2026-152841 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152841 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7af47bd31f1ef1a1fb4ff56a110adc532d3e9a92ad7f5824c958d
│                       │      │                   bf7855a060d 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [83] ╭ VulnerabilityID : CVE-2026-152842 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152842 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1fe52485692ed5aa4cc920965c91aeec3bc280d534501f591362d
│                       │      │                   3d23a9b8d82 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [84] ╭ VulnerabilityID : CVE-2026-152843 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152843 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:002b7c66224ff686daedcbf4653bcbbf6e8553be497000da16018
│                       │      │                   65f93bf9525 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [85] ╭ VulnerabilityID : CVE-2026-152844 
│                       │      ├ PkgID           : wireshark-common@4.6.10-r1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                       │      │                  │       &distro=3.25.0 
│                       │      │                  ╰ UID : b940500714e145e2 
│                       │      ├ InstalledVersion: 4.6.10-r1 
│                       │      ├ FixedVersion    : 4.6.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                       │      │                  │         17d7fa86d0b4c5f1d84c 
│                       │      │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                       │      │                            0b9726c4af917db22a46 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152844 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:603e309de6c8a08438124ff60f6ec960e3510f80f0176f40038cb
│                       │      │                   a26b5bdb88d 
│                       │      ├ Title           : Title Not Available 
│                       │      ├ Description     : Description Not Available 
│                       │      ╰ Severity        : UNKNOWN 
│                       ╰ [86] ╭ VulnerabilityID : CVE-2026-152845 
│                              ├ PkgID           : wireshark-common@4.6.10-r1 
│                              ├ PkgName         : wireshark-common 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/wireshark-common@4.6.10-r1?arch=x86_64
│                              │                  │       &distro=3.25.0 
│                              │                  ╰ UID : b940500714e145e2 
│                              ├ InstalledVersion: 4.6.10-r1 
│                              ├ FixedVersion    : 4.6.11-r0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                              │                  │         17d7fa86d0b4c5f1d84c 
│                              │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                              │                            0b9726c4af917db22a46 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-152845 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:84512f98009a6d505ce887cab17c66d6c05ffbece6638cf336fe8
│                              │                   92d60751100 
│                              ├ Title           : Title Not Available 
│                              ├ Description     : Description Not Available 
│                              ╰ Severity        : UNKNOWN 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
