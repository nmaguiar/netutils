```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:build-lite (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-111480 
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
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-111484 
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
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-111878 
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
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-111952 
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
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-111954 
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
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-125700 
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
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-111481 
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
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-111950 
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
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-111951 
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
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-124333 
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
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-124334 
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
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-125701 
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
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-111480 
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
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-111484 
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
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-111878 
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
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-111952 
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
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-111954 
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
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-125700 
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
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-111481 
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
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-111950 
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
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-111951 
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
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-124333 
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
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-124334 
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
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-125701 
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
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-131917 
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
│                       │      ├ Title           : MIT krb5 (aka Kerberos 5) before 1.22.4 is vulnerable to a
│                       │      │                   ping-pong d ... 
│                       │      ├ Description     : MIT krb5 (aka Kerberos 5) before 1.22.4 is vulnerable to a
│                       │      │                   ping-pong denial of service attack against kadmind via the
│                       │      │                   password-change service. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-405 
│                       │      ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:19.547Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T16:18:06.45Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-131918 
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
│                       │      ├ Title           : In MIT krb5 (aka Kerberos 5) before 1.22.4, the KDC skips
│                       │      │                   the TGS auth ... 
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
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-347 
│                       │      ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:19.707Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T06:20:19.707Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-137717 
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
│                       │      ├ Title           : In MIT krb5 (aka Kerberos 5) 1.10 through 1.22.x before
│                       │      │                   1.22.4, an una ... 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) 1.10 through 1.22.x before
│                       │      │                   1.22.4, an unauthenticated attacker can crash the KDC by
│                       │      │                   exhausting its stack, by using many padata elements in an
│                       │      │                   AS-REQ. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-674 
│                       │      ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:23.5Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T16:18:12.8Z 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-138338 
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
│                       │      ├ Title           : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │      │                   1.22.4, an atta ... 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │      │                   1.22.4, an attacker can circumvent the account lockout
│                       │      │                   system by sending multiple pa-data elements in an AS-REQ. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-307 
│                       │      ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      ├ PublishedDate   : 2026-12-15T03:17:52.053Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T17:17:52.237Z 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-144713 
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
│                       │      ╰ LastModifiedDate: 2026-12-15T06:20:26.257Z 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-144714 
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
│                       │      ├ Title           : In MIT krb5 (aka Kerberos 5) before 1.22.4, an authenticated
│                       │      │                    attacker  ... 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) before 1.22.4, an authenticated
│                       │      │                    attacker can exhaust the memory resources of a KDC via a
│                       │      │                   single request, due to quadratic memory consumption in the
│                       │      │                   process of looking for an alternate cross-realm TGS
│                       │      │                   principal. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-789 
│                       │      ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:26.423Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T06:20:26.423Z 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-144716 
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
│                       │      ├ Title           : In MIT krb5 (aka Kerberos 5) 1.7 through 1.22.x before
│                       │      │                   1.22.4, an atta ... 
│                       │      ├ Description     : In MIT krb5 (aka Kerberos 5) 1.7 through 1.22.x before
│                       │      │                   1.22.4, an attacker in possession of a two-component
│                       │      │                   principal whose first component is a left substring of
│                       │      │                   "kiprop" can authenticate to kadmind's iprop service as any
│                       │      │                   client principal and obtain access to Kerberos database
│                       │      │                   contents, including key data encrypted in the database
│                       │      │                   master key. 
│                       │      ├ Severity        : UNKNOWN 
│                       │      ├ CweIDs           ─ [0]: CWE-289 
│                       │      ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │      ├ PublishedDate   : 2026-12-15T06:20:26.593Z 
│                       │      ╰ LastModifiedDate: 2026-12-15T06:20:26.593Z 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-111480 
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
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-111484 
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
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-111878 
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
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-111952 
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
│                       ├ [35] ╭ VulnerabilityID : CVE-2026-111954 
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
│                       ├ [36] ╭ VulnerabilityID : CVE-2026-125700 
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
│                       ├ [37] ╭ VulnerabilityID : CVE-2026-111481 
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
│                       ├ [38] ╭ VulnerabilityID : CVE-2026-111950 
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
│                       ├ [39] ╭ VulnerabilityID : CVE-2026-111951 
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
│                       ├ [40] ╭ VulnerabilityID : CVE-2026-124333 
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
│                       ├ [41] ╭ VulnerabilityID : CVE-2026-124334 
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
│                       ╰ [42] ╭ VulnerabilityID : CVE-2026-125701 
│                              ├ PkgID           : libcurl@8.23.0-r0 
│                              ├ PkgName         : libcurl 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                              │                  │       .25.0 
│                              │                  ╰ UID : f47dd287e80a9d1f 
│                              ├ InstalledVersion: 8.23.0-r0 
│                              ├ FixedVersion    : 8.24.0-r0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a
│                              │                  │         17d7fa86d0b4c5f1d84c 
│                              │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f9
│                              │                            0b9726c4af917db22a46 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:52c90503fb9989facc944760bfb20fdaaa0fa67517e8e3aa6119e
│                              │                   b4db64d92d2 
│                              ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                              ├ Description     : A flaw was found in curl. A malicious remote server can
│                              │                   improperly receive the user name and password configured for
│                              │                    a user's proxy server. This issue occurs when curl connects
│                              │                    to an HTTPS destination using the HTTP/3 protocol through
│                              │                   an HTTP/2 proxy. Consequently, an attacker controlling the
│                              │                   destination server can obtain proxy authentication
│                              │                   credentials, resulting in information disclosure. 
│                              ├ Severity        : LOW 
│                              ├ VendorSeverity   ─ redhat: 1 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                              │                           │           /A:H 
│                              │                           ╰ V3Score : 5.9 
│                              ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125701 
│                                                 ├ [1]: https://curl.se/docs/CVE-2026-125701.html 
│                                                 ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-125701 
│                                                 ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-125701 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
