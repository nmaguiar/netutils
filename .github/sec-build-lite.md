```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:build-lite (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-115791 
│                       │      ├ PkgID           : pyc@3.14.10-r1 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.10-r1?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 51829f5530421222 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115791 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ac96b90aa7addc0c0357b179ec6ce880f82082f0d2189985a28c8
│                       │      │                   24b53e8aa73 
│                       │      ├ Title           : When tarfile or zipfile command line interface (CLI) is used
│                       │      │                    to  decom ... 
│                       │      ├ Description     : When tarfile or zipfile command line interface (CLI) is used
│                       │      │                    to
│                       │      │                   
│                       │      │                   decompress an archive, a Python script shadowing the stdlib
│                       │      │                   can be
│                       │      │                   created. Then if an error occurs during decompressing the
│                       │      │                   next file,
│                       │      │                   the newly created Python script is executed. This is
│                       │      │                   especially true
│                       │      │                   if the created Python is called traceback.py. The problem is
│                       │      │                    that
│                       │      │                   Python adds the current directory to sys.path when python -m
│                       │      │                    MODULE is
│                       │      │                   run, and the archive is also decompressed in the current
│                       │      │                   directory.
│                       │      │                   The fix removes sys.path[0] in gzip, tarfile and zipfile
│                       │      │                   command line
│                       │      │                   interface to prevent shadowing standard library modules from
│                       │      │                    extracted
│                       │      │                   files. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-829 
│                       │      ├ VendorSeverity   ╭ amazon : 3 
│                       │      │                  ╰ bitnami: 2 
│                       │      ├ CVSS             ─ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:A/VC:H
│                       │      │                            │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                            ╰ V40Score : 5.3 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/10/30 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/161705 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/161706 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/ZKKA4Q7B35JEHSDIJNZ6TYKRDQJUHDAG/
│                       │      │                  │      [m 
│                       │      │                  ╰ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115791 
│                       │      ├ PublishedDate   : 2026-11-10T17:17:22.853Z 
│                       │      ╰ LastModifiedDate: 2026-11-11T05:19:25.817Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-107784 
│                       │      ├ PkgID           : pyc@3.14.10-r1 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.10-r1?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 51829f5530421222 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107784 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b93a747ddd8c300c48d8f4bd0a923544327b9b4d0e0db086e9258
│                       │      │                   fcdecf8b32f 
│                       │      ├ Title           : python: python: Arbitrary file write via tarfile path
│                       │      │                   traversal on Windows 
│                       │      ├ Description     : On Windows, the tarfile "tar" and "data" extraction filters
│                       │      │                   did not reject member names or link targets that have a
│                       │      │                   drive but no root, such as "C:foo". When extracting to a
│                       │      │                   relative destination, such a member was written to the
│                       │      │                   current working directory of that drive instead of the
│                       │      │                   destination, and a symbolic link with such a target pointed
│                       │      │                   outside the destination. The filters now refuse these member
│                       │      │                    names and link targets with AbsolutePathError and
│                       │      │                   AbsoluteLinkError. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-22 
│                       │      │                  ╰ [1]: CWE-59 
│                       │      ├ VendorSeverity   ╭ bitnami: 2 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/23/18 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107784 
│                       │      │                  ├ [2]: https://github.com/python/cpython/issues/161323 
│                       │      │                  ├ [3]: https://github.com/python/cpython/pull/161334 
│                       │      │                  ├ [4]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/ANUOLPP6MFFJ45RT6XG2BRGZPFHMGDAS/
│                       │      │                  │      [m 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107784 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107784 
│                       │      ├ PublishedDate   : 2026-11-23T16:17:25.513Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T16:17:53.107Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-116566 
│                       │      ├ PkgID           : pyc@3.14.10-r1 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.10-r1?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 51829f5530421222 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-116566 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5f7ad7f20bf375315658831045af9fcecb692af5d8aae104e4362
│                       │      │                   84bb2fc42e9 
│                       │      ├ Title           : python: python: Security bypass via null byte truncation in
│                       │      │                   socket.getaddrinfo() 
│                       │      ├ Description     : socket.getaddrinfo() previously accepted null bytes within
│                       │      │                   *host* and *port* parameters which can cause the values to
│                       │      │                   be silently truncated. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-158 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:A/AC:L/AT:P/PR:H/UI:P/VC:H
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 5.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/29/4 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:104736 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:99691 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-116566 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2559388 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2563615 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-116566 
│                       │      │                  ├ [9] : https://errata.almalinux.org/8/ALSA-2026-99691.html 
│                       │      │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:104736 
│                       │      │                  ├ [11]: https://github.com/python/cpython/commit/131a3a66c5f4
│                       │      │                  │       00b588f9fd2732a5ed4e89623ee3 
│                       │      │                  ├ [12]: https://github.com/python/cpython/issues/160898 
│                       │      │                  ├ [13]: https://github.com/python/cpython/pull/160899 
│                       │      │                  ├ [14]: https://linux.oracle.com/cve/CVE-2026-116566.html 
│                       │      │                  ├ [15]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │      │                  ├ [16]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/HCHE62VYTPYI6WOPJQDWUBR4CINBPSM7
│                       │      │                  │       / 
│                       │      │                  ├ [17]: https://nvd.nist.gov/vuln/detail/CVE-2026-116566 
│                       │      │                  ╰ [18]: https://www.cve.org/CVERecord?id=CVE-2026-116566 
│                       │      ├ PublishedDate   : 2026-10-29T18:17:24.667Z 
│                       │      ╰ LastModifiedDate: 2026-10-30T18:17:23.903Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-119170 
│                       │      ├ PkgID           : pyc@3.14.10-r1 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.10-r1?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 51829f5530421222 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119170 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:67aa5473366e96adf33c91d74b7ec86f6273528bf267d31a442a0
│                       │      │                   e3206930b74 
│                       │      ├ Title           : python: python: Cryptographic bypass via improper FIPS
│                       │      │                   algorithm enforcement in hashlib 
│                       │      ├ Description     : There was a regression in how FIPS algorithms were enforced
│                       │      │                   for the hashlib module. Only users that are using OpenSSL in
│                       │      │                    FIPS mode are affected. Only Python 3.14.10 is affected,
│                       │      │                   all other Python versions are unaffected. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-693 
│                       │      ├ VendorSeverity   ╭ bitnami: 3 
│                       │      │                  ├ photon : 3 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 8.2 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/06/30 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-119170 
│                       │      │                  ├ [2]: https://github.com/python/cpython/issues/160923 
│                       │      │                  ├ [3]: https://github.com/python/cpython/pull/160984 
│                       │      │                  ├ [4]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/PXVTTOBPUMFJSSUXN6XCS7FC5DZOSZXK/
│                       │      │                  │      [m 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-119170 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-119170 
│                       │      ├ PublishedDate   : 2026-11-06T15:17:12.073Z 
│                       │      ╰ LastModifiedDate: 2026-11-07T01:17:01.81Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-124249 
│                       │      ├ PkgID           : pyc@3.14.10-r1 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.10-r1?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 51829f5530421222 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124249 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:85938fd0231b5cc8b69c40973fea26296b622ce3716a2a14836da
│                       │      │                   5dc13fd5884 
│                       │      ├ Title           : python: Python: Unauthorized cross-domain cookie deletion
│                       │      │                   via expired Set-Cookie headers 
│                       │      ├ Description     : http.cookiejar.CookieJar deleted a stored cookie when a
│                       │      │                   response carried an
│                       │      │                   already expired Set-Cookie header for it, using the Domain
│                       │      │                   and Path
│                       │      │                   attributes from the header without consulting the cookie
│                       │      │                   policy. A server
│                       │      │                   could therefore delete cookies belonging to other domains
│                       │      │                   from a shared
│                       │      │                   cookie jar, such as the one used by urllib's
│                       │      │                   HTTPCookieProcessor. The fix
│                       │      │                   consults the cookie policy before an expired cookie may
│                       │      │                   delete an existing
│                       │      │                   one, as required by RFC 6265 section 5.3. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-346 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/11/09
│                       │      │                  │       /24 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124249 
│                       │      │                  ├ [2] : https://github.com/python/cpython/commit/4e9d037f1cfc
│                       │      │                  │       8e29efcb1f67bc668e06ff2b6643 
│                       │      │                  ├ [3] : https://github.com/python/cpython/commit/56d893d8d44b
│                       │      │                  │       75f2bd70d41d4a943346247d4603 
│                       │      │                  ├ [4] : https://github.com/python/cpython/commit/8eb3d2c1c41c
│                       │      │                  │       a7ce628554413981c1eb763a1494 
│                       │      │                  ├ [5] : https://github.com/python/cpython/commit/ac1d49f4fbb3
│                       │      │                  │       3941475c5aa3cb663ab39d64cb73 
│                       │      │                  ├ [6] : https://github.com/python/cpython/commit/c43d8adf46d7
│                       │      │                  │       a73d9d8d4a671aa8d3f15467aca4 
│                       │      │                  ├ [7] : https://github.com/python/cpython/issues/161569 
│                       │      │                  ├ [8] : https://github.com/python/cpython/pull/161570 
│                       │      │                  ├ [9] : https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/Y6IKNZ2VZUS2L6CLQICSFUEMCLT7OLTY
│                       │      │                  │       / 
│                       │      │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-124249 
│                       │      │                  ╰ [11]: https://www.cve.org/CVERecord?id=CVE-2026-124249 
│                       │      ├ PublishedDate   : 2026-11-09T15:17:14.963Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T01:17:36.107Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-16052 
│                       │      ├ PkgID           : pyc@3.14.10-r1 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.10-r1?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 51829f5530421222 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16052 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3abeb25ab304995a99c89ab116d37b36144c643f034451acc65c2
│                       │      │                   82c7365cf69 
│                       │      ├ Title           : python: python: Cookie restriction bypass via unescaped
│                       │      │                   semicolons in http.cookies.Morsel 
│                       │      ├ Description     : The http.cookies.Morsel class allows separator semicolons in
│                       │      │                    attribute
│                       │      │                   values
│                       │      │                   and includes them verbatim in all output formats. An
│                       │      │                   attacker who can
│                       │      │                   control
│                       │      │                   these values could use this to relax the cookie's Domain or
│                       │      │                   SameSite
│                       │      │                   restrictions. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-74 
│                       │      ├ VendorSeverity   ╭ amazon : 2 
│                       │      │                  ├ bitnami: 1 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 2.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 4.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16052 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/161707 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/161711 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/IZL4QUFV7PKGT2JYSU2DCBMLTWYJDGKZ/
│                       │      │                  │      [m 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-16052 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-16052 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:44.237Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T17:18:06.23Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-115559 
│                       │      ├ PkgID           : pyc@3.14.10-r1 
│                       │      ├ PkgName         : pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/pyc@3.14.10-r1?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 51829f5530421222 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115559 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0257b11190a38c2ca1ccbc3597bfa0dc744e08a80218f142fc42f
│                       │      │                   f1161402500 
│                       │      ├ Title           : python: python: Response injection in imaplib via unpurged
│                       │      │                   buffer during STARTTLS 
│                       │      ├ Description     : IMAP4.starttls() wraps the socket in TLS but leaves
│                       │      │                   self._readbuf, imaplib's own read-ahead buffer, untouched.
│                       │      │                   Any plaintext bytes that arrived in the same recv() as the
│                       │      │                   tagged OK to STARTTLS are returned by readline() after the
│                       │      │                   handshake, so the client treats them as the first responses
│                       │      │                   on the protected channel. A network attacker who cannot
│                       │      │                   break TLS can append forged lines after the server's OK, let
│                       │      │                    the handshake complete with the real server and a valid
│                       │      │                   certificate, and have the client accept the forged
│                       │      │                   CAPABILITY and the forged tagged completion of the next
│                       │      │                   command. This is the STARTTLS command/response injection
│                       │      │                   class of CVE-2011-0411. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-319 
│                       │      ├ VendorSeverity   ╭ amazon : 2 
│                       │      │                  ├ azure  : 2 
│                       │      │                  ├ bitnami: 2 
│                       │      │                  ╰ redhat : 1 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-115559 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/160369 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/160370 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/LVAGFOFG26QVXEM6VXXPRMMOZBHM4CVB/
│                       │      │                  │      [m 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115559 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-115559 
│                       │      ├ PublishedDate   : 2026-11-10T19:19:11.053Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:26.107Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-115791 
│                       │      ├ PkgID           : python3@3.14.10-r1 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.10-r1?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 5db8f0b987d13307 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115791 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b0abb708a4c9f115e4ebbd0e5d25e3595572c4bf05d893d6e7ba9
│                       │      │                   bec4ea6019a 
│                       │      ├ Title           : When tarfile or zipfile command line interface (CLI) is used
│                       │      │                    to  decom ... 
│                       │      ├ Description     : When tarfile or zipfile command line interface (CLI) is used
│                       │      │                    to
│                       │      │                   
│                       │      │                   decompress an archive, a Python script shadowing the stdlib
│                       │      │                   can be
│                       │      │                   created. Then if an error occurs during decompressing the
│                       │      │                   next file,
│                       │      │                   the newly created Python script is executed. This is
│                       │      │                   especially true
│                       │      │                   if the created Python is called traceback.py. The problem is
│                       │      │                    that
│                       │      │                   Python adds the current directory to sys.path when python -m
│                       │      │                    MODULE is
│                       │      │                   run, and the archive is also decompressed in the current
│                       │      │                   directory.
│                       │      │                   The fix removes sys.path[0] in gzip, tarfile and zipfile
│                       │      │                   command line
│                       │      │                   interface to prevent shadowing standard library modules from
│                       │      │                    extracted
│                       │      │                   files. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-829 
│                       │      ├ VendorSeverity   ╭ amazon : 3 
│                       │      │                  ╰ bitnami: 2 
│                       │      ├ CVSS             ─ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:A/VC:H
│                       │      │                            │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                            ╰ V40Score : 5.3 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/10/30 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/161705 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/161706 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/ZKKA4Q7B35JEHSDIJNZ6TYKRDQJUHDAG/
│                       │      │                  │      [m 
│                       │      │                  ╰ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115791 
│                       │      ├ PublishedDate   : 2026-11-10T17:17:22.853Z 
│                       │      ╰ LastModifiedDate: 2026-11-11T05:19:25.817Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-107784 
│                       │      ├ PkgID           : python3@3.14.10-r1 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.10-r1?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 5db8f0b987d13307 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107784 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e942128f83faedfb4fa957008e9136c9619db0c57cc869ea66903
│                       │      │                   920f059bf56 
│                       │      ├ Title           : python: python: Arbitrary file write via tarfile path
│                       │      │                   traversal on Windows 
│                       │      ├ Description     : On Windows, the tarfile "tar" and "data" extraction filters
│                       │      │                   did not reject member names or link targets that have a
│                       │      │                   drive but no root, such as "C:foo". When extracting to a
│                       │      │                   relative destination, such a member was written to the
│                       │      │                   current working directory of that drive instead of the
│                       │      │                   destination, and a symbolic link with such a target pointed
│                       │      │                   outside the destination. The filters now refuse these member
│                       │      │                    names and link targets with AbsolutePathError and
│                       │      │                   AbsoluteLinkError. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-22 
│                       │      │                  ╰ [1]: CWE-59 
│                       │      ├ VendorSeverity   ╭ bitnami: 2 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/23/18 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107784 
│                       │      │                  ├ [2]: https://github.com/python/cpython/issues/161323 
│                       │      │                  ├ [3]: https://github.com/python/cpython/pull/161334 
│                       │      │                  ├ [4]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/ANUOLPP6MFFJ45RT6XG2BRGZPFHMGDAS/
│                       │      │                  │      [m 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107784 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107784 
│                       │      ├ PublishedDate   : 2026-11-23T16:17:25.513Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T16:17:53.107Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-116566 
│                       │      ├ PkgID           : python3@3.14.10-r1 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.10-r1?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 5db8f0b987d13307 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-116566 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c89050d2780a205ccb8f60614c0888c948be48d62d30174ccfaa6
│                       │      │                   9ad59dbc0cd 
│                       │      ├ Title           : python: python: Security bypass via null byte truncation in
│                       │      │                   socket.getaddrinfo() 
│                       │      ├ Description     : socket.getaddrinfo() previously accepted null bytes within
│                       │      │                   *host* and *port* parameters which can cause the values to
│                       │      │                   be silently truncated. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-158 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:A/AC:L/AT:P/PR:H/UI:P/VC:H
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 5.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/29/4 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:104736 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:99691 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-116566 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2559388 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2563615 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-116566 
│                       │      │                  ├ [9] : https://errata.almalinux.org/8/ALSA-2026-99691.html 
│                       │      │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:104736 
│                       │      │                  ├ [11]: https://github.com/python/cpython/commit/131a3a66c5f4
│                       │      │                  │       00b588f9fd2732a5ed4e89623ee3 
│                       │      │                  ├ [12]: https://github.com/python/cpython/issues/160898 
│                       │      │                  ├ [13]: https://github.com/python/cpython/pull/160899 
│                       │      │                  ├ [14]: https://linux.oracle.com/cve/CVE-2026-116566.html 
│                       │      │                  ├ [15]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │      │                  ├ [16]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/HCHE62VYTPYI6WOPJQDWUBR4CINBPSM7
│                       │      │                  │       / 
│                       │      │                  ├ [17]: https://nvd.nist.gov/vuln/detail/CVE-2026-116566 
│                       │      │                  ╰ [18]: https://www.cve.org/CVERecord?id=CVE-2026-116566 
│                       │      ├ PublishedDate   : 2026-10-29T18:17:24.667Z 
│                       │      ╰ LastModifiedDate: 2026-10-30T18:17:23.903Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-119170 
│                       │      ├ PkgID           : python3@3.14.10-r1 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.10-r1?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 5db8f0b987d13307 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119170 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:259099249d40c2580fba341e7460c5c2b9f4e6b577f0b2dfc6b93
│                       │      │                   a06a1633a9e 
│                       │      ├ Title           : python: python: Cryptographic bypass via improper FIPS
│                       │      │                   algorithm enforcement in hashlib 
│                       │      ├ Description     : There was a regression in how FIPS algorithms were enforced
│                       │      │                   for the hashlib module. Only users that are using OpenSSL in
│                       │      │                    FIPS mode are affected. Only Python 3.14.10 is affected,
│                       │      │                   all other Python versions are unaffected. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-693 
│                       │      ├ VendorSeverity   ╭ bitnami: 3 
│                       │      │                  ├ photon : 3 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 8.2 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/06/30 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-119170 
│                       │      │                  ├ [2]: https://github.com/python/cpython/issues/160923 
│                       │      │                  ├ [3]: https://github.com/python/cpython/pull/160984 
│                       │      │                  ├ [4]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/PXVTTOBPUMFJSSUXN6XCS7FC5DZOSZXK/
│                       │      │                  │      [m 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-119170 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-119170 
│                       │      ├ PublishedDate   : 2026-11-06T15:17:12.073Z 
│                       │      ╰ LastModifiedDate: 2026-11-07T01:17:01.81Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-124249 
│                       │      ├ PkgID           : python3@3.14.10-r1 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.10-r1?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 5db8f0b987d13307 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124249 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6e4aadd97f311be034ed29dafa04a603571ced4045536ba408eb0
│                       │      │                   044740e00bc 
│                       │      ├ Title           : python: Python: Unauthorized cross-domain cookie deletion
│                       │      │                   via expired Set-Cookie headers 
│                       │      ├ Description     : http.cookiejar.CookieJar deleted a stored cookie when a
│                       │      │                   response carried an
│                       │      │                   already expired Set-Cookie header for it, using the Domain
│                       │      │                   and Path
│                       │      │                   attributes from the header without consulting the cookie
│                       │      │                   policy. A server
│                       │      │                   could therefore delete cookies belonging to other domains
│                       │      │                   from a shared
│                       │      │                   cookie jar, such as the one used by urllib's
│                       │      │                   HTTPCookieProcessor. The fix
│                       │      │                   consults the cookie policy before an expired cookie may
│                       │      │                   delete an existing
│                       │      │                   one, as required by RFC 6265 section 5.3. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-346 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/11/09
│                       │      │                  │       /24 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124249 
│                       │      │                  ├ [2] : https://github.com/python/cpython/commit/4e9d037f1cfc
│                       │      │                  │       8e29efcb1f67bc668e06ff2b6643 
│                       │      │                  ├ [3] : https://github.com/python/cpython/commit/56d893d8d44b
│                       │      │                  │       75f2bd70d41d4a943346247d4603 
│                       │      │                  ├ [4] : https://github.com/python/cpython/commit/8eb3d2c1c41c
│                       │      │                  │       a7ce628554413981c1eb763a1494 
│                       │      │                  ├ [5] : https://github.com/python/cpython/commit/ac1d49f4fbb3
│                       │      │                  │       3941475c5aa3cb663ab39d64cb73 
│                       │      │                  ├ [6] : https://github.com/python/cpython/commit/c43d8adf46d7
│                       │      │                  │       a73d9d8d4a671aa8d3f15467aca4 
│                       │      │                  ├ [7] : https://github.com/python/cpython/issues/161569 
│                       │      │                  ├ [8] : https://github.com/python/cpython/pull/161570 
│                       │      │                  ├ [9] : https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/Y6IKNZ2VZUS2L6CLQICSFUEMCLT7OLTY
│                       │      │                  │       / 
│                       │      │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-124249 
│                       │      │                  ╰ [11]: https://www.cve.org/CVERecord?id=CVE-2026-124249 
│                       │      ├ PublishedDate   : 2026-11-09T15:17:14.963Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T01:17:36.107Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-16052 
│                       │      ├ PkgID           : python3@3.14.10-r1 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.10-r1?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 5db8f0b987d13307 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16052 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6c4585156542482d28e3e73aaa6eb3ecbdc9335cb90ae0804f10a
│                       │      │                   0722b8a295d 
│                       │      ├ Title           : python: python: Cookie restriction bypass via unescaped
│                       │      │                   semicolons in http.cookies.Morsel 
│                       │      ├ Description     : The http.cookies.Morsel class allows separator semicolons in
│                       │      │                    attribute
│                       │      │                   values
│                       │      │                   and includes them verbatim in all output formats. An
│                       │      │                   attacker who can
│                       │      │                   control
│                       │      │                   these values could use this to relax the cookie's Domain or
│                       │      │                   SameSite
│                       │      │                   restrictions. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-74 
│                       │      ├ VendorSeverity   ╭ amazon : 2 
│                       │      │                  ├ bitnami: 1 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 2.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 4.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16052 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/161707 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/161711 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/IZL4QUFV7PKGT2JYSU2DCBMLTWYJDGKZ/
│                       │      │                  │      [m 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-16052 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-16052 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:44.237Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T17:18:06.23Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-115559 
│                       │      ├ PkgID           : python3@3.14.10-r1 
│                       │      ├ PkgName         : python3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3@3.14.10-r1?arch=x86_64&distro=
│                       │      │                  │       3.25.0 
│                       │      │                  ╰ UID : 5db8f0b987d13307 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115559 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:582d196a16d5b9ae528ba700b02d9beaaca4552a667e200efb621
│                       │      │                   28cd13481bb 
│                       │      ├ Title           : python: python: Response injection in imaplib via unpurged
│                       │      │                   buffer during STARTTLS 
│                       │      ├ Description     : IMAP4.starttls() wraps the socket in TLS but leaves
│                       │      │                   self._readbuf, imaplib's own read-ahead buffer, untouched.
│                       │      │                   Any plaintext bytes that arrived in the same recv() as the
│                       │      │                   tagged OK to STARTTLS are returned by readline() after the
│                       │      │                   handshake, so the client treats them as the first responses
│                       │      │                   on the protected channel. A network attacker who cannot
│                       │      │                   break TLS can append forged lines after the server's OK, let
│                       │      │                    the handshake complete with the real server and a valid
│                       │      │                   certificate, and have the client accept the forged
│                       │      │                   CAPABILITY and the forged tagged completion of the next
│                       │      │                   command. This is the STARTTLS command/response injection
│                       │      │                   class of CVE-2011-0411. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-319 
│                       │      ├ VendorSeverity   ╭ amazon : 2 
│                       │      │                  ├ azure  : 2 
│                       │      │                  ├ bitnami: 2 
│                       │      │                  ╰ redhat : 1 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-115559 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/160369 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/160370 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/LVAGFOFG26QVXEM6VXXPRMMOZBHM4CVB/
│                       │      │                  │      [m 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115559 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-115559 
│                       │      ├ PublishedDate   : 2026-11-10T19:19:11.053Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:26.107Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-115791 
│                       │      ├ PkgID           : python3-pyc@3.14.10-r1 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.10-r1?arch=x86_64&dis
│                       │      │                  │       tro=3.25.0 
│                       │      │                  ╰ UID : 8288d112110d851b 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115791 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:86abf20e0b735b845ee2137de1c6664eacb65b00f38b9289251d2
│                       │      │                   218019b1032 
│                       │      ├ Title           : When tarfile or zipfile command line interface (CLI) is used
│                       │      │                    to  decom ... 
│                       │      ├ Description     : When tarfile or zipfile command line interface (CLI) is used
│                       │      │                    to
│                       │      │                   
│                       │      │                   decompress an archive, a Python script shadowing the stdlib
│                       │      │                   can be
│                       │      │                   created. Then if an error occurs during decompressing the
│                       │      │                   next file,
│                       │      │                   the newly created Python script is executed. This is
│                       │      │                   especially true
│                       │      │                   if the created Python is called traceback.py. The problem is
│                       │      │                    that
│                       │      │                   Python adds the current directory to sys.path when python -m
│                       │      │                    MODULE is
│                       │      │                   run, and the archive is also decompressed in the current
│                       │      │                   directory.
│                       │      │                   The fix removes sys.path[0] in gzip, tarfile and zipfile
│                       │      │                   command line
│                       │      │                   interface to prevent shadowing standard library modules from
│                       │      │                    extracted
│                       │      │                   files. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-829 
│                       │      ├ VendorSeverity   ╭ amazon : 3 
│                       │      │                  ╰ bitnami: 2 
│                       │      ├ CVSS             ─ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:A/VC:H
│                       │      │                            │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                            ╰ V40Score : 5.3 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/10/30 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/161705 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/161706 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/ZKKA4Q7B35JEHSDIJNZ6TYKRDQJUHDAG/
│                       │      │                  │      [m 
│                       │      │                  ╰ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115791 
│                       │      ├ PublishedDate   : 2026-11-10T17:17:22.853Z 
│                       │      ╰ LastModifiedDate: 2026-11-11T05:19:25.817Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-107784 
│                       │      ├ PkgID           : python3-pyc@3.14.10-r1 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.10-r1?arch=x86_64&dis
│                       │      │                  │       tro=3.25.0 
│                       │      │                  ╰ UID : 8288d112110d851b 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107784 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2c25778a87fdfa19d068e6a9ef5a9d4e0afe3e133790b97fe62f7
│                       │      │                   470859c31d1 
│                       │      ├ Title           : python: python: Arbitrary file write via tarfile path
│                       │      │                   traversal on Windows 
│                       │      ├ Description     : On Windows, the tarfile "tar" and "data" extraction filters
│                       │      │                   did not reject member names or link targets that have a
│                       │      │                   drive but no root, such as "C:foo". When extracting to a
│                       │      │                   relative destination, such a member was written to the
│                       │      │                   current working directory of that drive instead of the
│                       │      │                   destination, and a symbolic link with such a target pointed
│                       │      │                   outside the destination. The filters now refuse these member
│                       │      │                    names and link targets with AbsolutePathError and
│                       │      │                   AbsoluteLinkError. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-22 
│                       │      │                  ╰ [1]: CWE-59 
│                       │      ├ VendorSeverity   ╭ bitnami: 2 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/23/18 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107784 
│                       │      │                  ├ [2]: https://github.com/python/cpython/issues/161323 
│                       │      │                  ├ [3]: https://github.com/python/cpython/pull/161334 
│                       │      │                  ├ [4]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/ANUOLPP6MFFJ45RT6XG2BRGZPFHMGDAS/
│                       │      │                  │      [m 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107784 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107784 
│                       │      ├ PublishedDate   : 2026-11-23T16:17:25.513Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T16:17:53.107Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-116566 
│                       │      ├ PkgID           : python3-pyc@3.14.10-r1 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.10-r1?arch=x86_64&dis
│                       │      │                  │       tro=3.25.0 
│                       │      │                  ╰ UID : 8288d112110d851b 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-116566 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:82ed523ac5293d2f7c9ee743d491c2dfcff9ca02f216bf12f41b7
│                       │      │                   f36f840a595 
│                       │      ├ Title           : python: python: Security bypass via null byte truncation in
│                       │      │                   socket.getaddrinfo() 
│                       │      ├ Description     : socket.getaddrinfo() previously accepted null bytes within
│                       │      │                   *host* and *port* parameters which can cause the values to
│                       │      │                   be silently truncated. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-158 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:A/AC:L/AT:P/PR:H/UI:P/VC:H
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 5.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/29/4 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:104736 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:99691 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-116566 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2559388 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2563615 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-116566 
│                       │      │                  ├ [9] : https://errata.almalinux.org/8/ALSA-2026-99691.html 
│                       │      │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:104736 
│                       │      │                  ├ [11]: https://github.com/python/cpython/commit/131a3a66c5f4
│                       │      │                  │       00b588f9fd2732a5ed4e89623ee3 
│                       │      │                  ├ [12]: https://github.com/python/cpython/issues/160898 
│                       │      │                  ├ [13]: https://github.com/python/cpython/pull/160899 
│                       │      │                  ├ [14]: https://linux.oracle.com/cve/CVE-2026-116566.html 
│                       │      │                  ├ [15]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │      │                  ├ [16]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/HCHE62VYTPYI6WOPJQDWUBR4CINBPSM7
│                       │      │                  │       / 
│                       │      │                  ├ [17]: https://nvd.nist.gov/vuln/detail/CVE-2026-116566 
│                       │      │                  ╰ [18]: https://www.cve.org/CVERecord?id=CVE-2026-116566 
│                       │      ├ PublishedDate   : 2026-10-29T18:17:24.667Z 
│                       │      ╰ LastModifiedDate: 2026-10-30T18:17:23.903Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-119170 
│                       │      ├ PkgID           : python3-pyc@3.14.10-r1 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.10-r1?arch=x86_64&dis
│                       │      │                  │       tro=3.25.0 
│                       │      │                  ╰ UID : 8288d112110d851b 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119170 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:037e2234f280d6da30c17a7c4368600ed614428490d39c2d8b404
│                       │      │                   b6cf7825c65 
│                       │      ├ Title           : python: python: Cryptographic bypass via improper FIPS
│                       │      │                   algorithm enforcement in hashlib 
│                       │      ├ Description     : There was a regression in how FIPS algorithms were enforced
│                       │      │                   for the hashlib module. Only users that are using OpenSSL in
│                       │      │                    FIPS mode are affected. Only Python 3.14.10 is affected,
│                       │      │                   all other Python versions are unaffected. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-693 
│                       │      ├ VendorSeverity   ╭ bitnami: 3 
│                       │      │                  ├ photon : 3 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 8.2 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/06/30 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-119170 
│                       │      │                  ├ [2]: https://github.com/python/cpython/issues/160923 
│                       │      │                  ├ [3]: https://github.com/python/cpython/pull/160984 
│                       │      │                  ├ [4]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/PXVTTOBPUMFJSSUXN6XCS7FC5DZOSZXK/
│                       │      │                  │      [m 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-119170 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-119170 
│                       │      ├ PublishedDate   : 2026-11-06T15:17:12.073Z 
│                       │      ╰ LastModifiedDate: 2026-11-07T01:17:01.81Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-124249 
│                       │      ├ PkgID           : python3-pyc@3.14.10-r1 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.10-r1?arch=x86_64&dis
│                       │      │                  │       tro=3.25.0 
│                       │      │                  ╰ UID : 8288d112110d851b 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124249 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:99f38877fa44dc882bac82c0c8d6628ddf93a84dbdd7fdff8ce23
│                       │      │                   cbc5fa539e9 
│                       │      ├ Title           : python: Python: Unauthorized cross-domain cookie deletion
│                       │      │                   via expired Set-Cookie headers 
│                       │      ├ Description     : http.cookiejar.CookieJar deleted a stored cookie when a
│                       │      │                   response carried an
│                       │      │                   already expired Set-Cookie header for it, using the Domain
│                       │      │                   and Path
│                       │      │                   attributes from the header without consulting the cookie
│                       │      │                   policy. A server
│                       │      │                   could therefore delete cookies belonging to other domains
│                       │      │                   from a shared
│                       │      │                   cookie jar, such as the one used by urllib's
│                       │      │                   HTTPCookieProcessor. The fix
│                       │      │                   consults the cookie policy before an expired cookie may
│                       │      │                   delete an existing
│                       │      │                   one, as required by RFC 6265 section 5.3. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-346 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/11/09
│                       │      │                  │       /24 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124249 
│                       │      │                  ├ [2] : https://github.com/python/cpython/commit/4e9d037f1cfc
│                       │      │                  │       8e29efcb1f67bc668e06ff2b6643 
│                       │      │                  ├ [3] : https://github.com/python/cpython/commit/56d893d8d44b
│                       │      │                  │       75f2bd70d41d4a943346247d4603 
│                       │      │                  ├ [4] : https://github.com/python/cpython/commit/8eb3d2c1c41c
│                       │      │                  │       a7ce628554413981c1eb763a1494 
│                       │      │                  ├ [5] : https://github.com/python/cpython/commit/ac1d49f4fbb3
│                       │      │                  │       3941475c5aa3cb663ab39d64cb73 
│                       │      │                  ├ [6] : https://github.com/python/cpython/commit/c43d8adf46d7
│                       │      │                  │       a73d9d8d4a671aa8d3f15467aca4 
│                       │      │                  ├ [7] : https://github.com/python/cpython/issues/161569 
│                       │      │                  ├ [8] : https://github.com/python/cpython/pull/161570 
│                       │      │                  ├ [9] : https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/Y6IKNZ2VZUS2L6CLQICSFUEMCLT7OLTY
│                       │      │                  │       / 
│                       │      │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-124249 
│                       │      │                  ╰ [11]: https://www.cve.org/CVERecord?id=CVE-2026-124249 
│                       │      ├ PublishedDate   : 2026-11-09T15:17:14.963Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T01:17:36.107Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-16052 
│                       │      ├ PkgID           : python3-pyc@3.14.10-r1 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.10-r1?arch=x86_64&dis
│                       │      │                  │       tro=3.25.0 
│                       │      │                  ╰ UID : 8288d112110d851b 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16052 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:de42ab64c91538eff0f4890bdf236b1d66ca3194976f71a25097d
│                       │      │                   5322461d8d0 
│                       │      ├ Title           : python: python: Cookie restriction bypass via unescaped
│                       │      │                   semicolons in http.cookies.Morsel 
│                       │      ├ Description     : The http.cookies.Morsel class allows separator semicolons in
│                       │      │                    attribute
│                       │      │                   values
│                       │      │                   and includes them verbatim in all output formats. An
│                       │      │                   attacker who can
│                       │      │                   control
│                       │      │                   these values could use this to relax the cookie's Domain or
│                       │      │                   SameSite
│                       │      │                   restrictions. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-74 
│                       │      ├ VendorSeverity   ╭ amazon : 2 
│                       │      │                  ├ bitnami: 1 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 2.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 4.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16052 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/161707 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/161711 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/IZL4QUFV7PKGT2JYSU2DCBMLTWYJDGKZ/
│                       │      │                  │      [m 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-16052 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-16052 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:44.237Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T17:18:06.23Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-115559 
│                       │      ├ PkgID           : python3-pyc@3.14.10-r1 
│                       │      ├ PkgName         : python3-pyc 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pyc@3.14.10-r1?arch=x86_64&dis
│                       │      │                  │       tro=3.25.0 
│                       │      │                  ╰ UID : 8288d112110d851b 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115559 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8ab03ed925fe8c55a9d199245bb2995b08ee66353b41dae12c7db
│                       │      │                   fd7f921a60e 
│                       │      ├ Title           : python: python: Response injection in imaplib via unpurged
│                       │      │                   buffer during STARTTLS 
│                       │      ├ Description     : IMAP4.starttls() wraps the socket in TLS but leaves
│                       │      │                   self._readbuf, imaplib's own read-ahead buffer, untouched.
│                       │      │                   Any plaintext bytes that arrived in the same recv() as the
│                       │      │                   tagged OK to STARTTLS are returned by readline() after the
│                       │      │                   handshake, so the client treats them as the first responses
│                       │      │                   on the protected channel. A network attacker who cannot
│                       │      │                   break TLS can append forged lines after the server's OK, let
│                       │      │                    the handshake complete with the real server and a valid
│                       │      │                   certificate, and have the client accept the forged
│                       │      │                   CAPABILITY and the forged tagged completion of the next
│                       │      │                   command. This is the STARTTLS command/response injection
│                       │      │                   class of CVE-2011-0411. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-319 
│                       │      ├ VendorSeverity   ╭ amazon : 2 
│                       │      │                  ├ azure  : 2 
│                       │      │                  ├ bitnami: 2 
│                       │      │                  ╰ redhat : 1 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-115559 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/160369 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/160370 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/LVAGFOFG26QVXEM6VXXPRMMOZBHM4CVB/
│                       │      │                  │      [m 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115559 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-115559 
│                       │      ├ PublishedDate   : 2026-11-10T19:19:11.053Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:26.107Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-115791 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.10-r1 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.10-r1?arch=x
│                       │      │                  │       86_64&distro=3.25.0 
│                       │      │                  ╰ UID : d70336e952a26304 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115791 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:d108bc8c0a8da8fead1e6785af0c7025bb1867b58159e8d633df3
│                       │      │                   22993a657d8 
│                       │      ├ Title           : When tarfile or zipfile command line interface (CLI) is used
│                       │      │                    to  decom ... 
│                       │      ├ Description     : When tarfile or zipfile command line interface (CLI) is used
│                       │      │                    to
│                       │      │                   
│                       │      │                   decompress an archive, a Python script shadowing the stdlib
│                       │      │                   can be
│                       │      │                   created. Then if an error occurs during decompressing the
│                       │      │                   next file,
│                       │      │                   the newly created Python script is executed. This is
│                       │      │                   especially true
│                       │      │                   if the created Python is called traceback.py. The problem is
│                       │      │                    that
│                       │      │                   Python adds the current directory to sys.path when python -m
│                       │      │                    MODULE is
│                       │      │                   run, and the archive is also decompressed in the current
│                       │      │                   directory.
│                       │      │                   The fix removes sys.path[0] in gzip, tarfile and zipfile
│                       │      │                   command line
│                       │      │                   interface to prevent shadowing standard library modules from
│                       │      │                    extracted
│                       │      │                   files. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-829 
│                       │      ├ VendorSeverity   ╭ amazon : 3 
│                       │      │                  ╰ bitnami: 2 
│                       │      ├ CVSS             ─ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:A/VC:H
│                       │      │                            │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                            ╰ V40Score : 5.3 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/10/30 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/161705 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/161706 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/ZKKA4Q7B35JEHSDIJNZ6TYKRDQJUHDAG/
│                       │      │                  │      [m 
│                       │      │                  ╰ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115791 
│                       │      ├ PublishedDate   : 2026-11-10T17:17:22.853Z 
│                       │      ╰ LastModifiedDate: 2026-11-11T05:19:25.817Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-107784 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.10-r1 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.10-r1?arch=x
│                       │      │                  │       86_64&distro=3.25.0 
│                       │      │                  ╰ UID : d70336e952a26304 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107784 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4736bdb5f4e9ce13073768ffd179c7b6c97b2532d18c52158df19
│                       │      │                   0d925c5fa93 
│                       │      ├ Title           : python: python: Arbitrary file write via tarfile path
│                       │      │                   traversal on Windows 
│                       │      ├ Description     : On Windows, the tarfile "tar" and "data" extraction filters
│                       │      │                   did not reject member names or link targets that have a
│                       │      │                   drive but no root, such as "C:foo". When extracting to a
│                       │      │                   relative destination, such a member was written to the
│                       │      │                   current working directory of that drive instead of the
│                       │      │                   destination, and a symbolic link with such a target pointed
│                       │      │                   outside the destination. The filters now refuse these member
│                       │      │                    names and link targets with AbsolutePathError and
│                       │      │                   AbsoluteLinkError. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-22 
│                       │      │                  ╰ [1]: CWE-59 
│                       │      ├ VendorSeverity   ╭ bitnami: 2 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 6.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/23/18 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107784 
│                       │      │                  ├ [2]: https://github.com/python/cpython/issues/161323 
│                       │      │                  ├ [3]: https://github.com/python/cpython/pull/161334 
│                       │      │                  ├ [4]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/ANUOLPP6MFFJ45RT6XG2BRGZPFHMGDAS/
│                       │      │                  │      [m 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107784 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107784 
│                       │      ├ PublishedDate   : 2026-11-23T16:17:25.513Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T16:17:53.107Z 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-116566 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.10-r1 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.10-r1?arch=x
│                       │      │                  │       86_64&distro=3.25.0 
│                       │      │                  ╰ UID : d70336e952a26304 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-116566 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f6901141ffa1920418f22eff0f1a1427856e4946e5ce42feab804
│                       │      │                   b564eae2025 
│                       │      ├ Title           : python: python: Security bypass via null byte truncation in
│                       │      │                   socket.getaddrinfo() 
│                       │      ├ Description     : socket.getaddrinfo() previously accepted null bytes within
│                       │      │                   *host* and *port* parameters which can cause the values to
│                       │      │                   be silently truncated. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-158 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ bitnami    : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ rocky      : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:A/AC:L/AT:P/PR:H/UI:P/VC:H
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 5.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/10/29/4 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:104736 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:99691 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-116566 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2559388 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2563615 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/show_bug.cgi?id=2563615 
│                       │      │                  ├ [7] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [8] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-116566 
│                       │      │                  ├ [9] : https://errata.almalinux.org/8/ALSA-2026-99691.html 
│                       │      │                  ├ [10]: https://errata.rockylinux.org/RLSA-2026:104736 
│                       │      │                  ├ [11]: https://github.com/python/cpython/commit/131a3a66c5f4
│                       │      │                  │       00b588f9fd2732a5ed4e89623ee3 
│                       │      │                  ├ [12]: https://github.com/python/cpython/issues/160898 
│                       │      │                  ├ [13]: https://github.com/python/cpython/pull/160899 
│                       │      │                  ├ [14]: https://linux.oracle.com/cve/CVE-2026-116566.html 
│                       │      │                  ├ [15]: https://linux.oracle.com/errata/ELSA-2026-99691.html 
│                       │      │                  ├ [16]: https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/HCHE62VYTPYI6WOPJQDWUBR4CINBPSM7
│                       │      │                  │       / 
│                       │      │                  ├ [17]: https://nvd.nist.gov/vuln/detail/CVE-2026-116566 
│                       │      │                  ╰ [18]: https://www.cve.org/CVERecord?id=CVE-2026-116566 
│                       │      ├ PublishedDate   : 2026-10-29T18:17:24.667Z 
│                       │      ╰ LastModifiedDate: 2026-10-30T18:17:23.903Z 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-119170 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.10-r1 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.10-r1?arch=x
│                       │      │                  │       86_64&distro=3.25.0 
│                       │      │                  ╰ UID : d70336e952a26304 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-119170 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bcee2b3c026f56078c3bbae157bb1214d080ed8f992cfa55311aa
│                       │      │                   2ad105b8f60 
│                       │      ├ Title           : python: python: Cryptographic bypass via improper FIPS
│                       │      │                   algorithm enforcement in hashlib 
│                       │      ├ Description     : There was a regression in how FIPS algorithms were enforced
│                       │      │                   for the hashlib module. Only users that are using OpenSSL in
│                       │      │                    FIPS mode are affected. Only Python 3.14.10 is affected,
│                       │      │                   all other Python versions are unaffected. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-693 
│                       │      ├ VendorSeverity   ╭ bitnami: 3 
│                       │      │                  ├ photon : 3 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                       │      │                  │         │            /VI:H/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 8.2 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                       │      │                            │           H/A:N 
│                       │      │                            ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/11/06/30 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-119170 
│                       │      │                  ├ [2]: https://github.com/python/cpython/issues/160923 
│                       │      │                  ├ [3]: https://github.com/python/cpython/pull/160984 
│                       │      │                  ├ [4]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/PXVTTOBPUMFJSSUXN6XCS7FC5DZOSZXK/
│                       │      │                  │      [m 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-119170 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-119170 
│                       │      ├ PublishedDate   : 2026-11-06T15:17:12.073Z 
│                       │      ╰ LastModifiedDate: 2026-11-07T01:17:01.81Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-124249 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.10-r1 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.10-r1?arch=x
│                       │      │                  │       86_64&distro=3.25.0 
│                       │      │                  ╰ UID : d70336e952a26304 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124249 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8d5c4f5521df157bdca6404c7cad8efd23d4f5320f9f32b089200
│                       │      │                   8264d887f97 
│                       │      ├ Title           : python: Python: Unauthorized cross-domain cookie deletion
│                       │      │                   via expired Set-Cookie headers 
│                       │      ├ Description     : http.cookiejar.CookieJar deleted a stored cookie when a
│                       │      │                   response carried an
│                       │      │                   already expired Set-Cookie header for it, using the Domain
│                       │      │                   and Path
│                       │      │                   attributes from the header without consulting the cookie
│                       │      │                   policy. A server
│                       │      │                   could therefore delete cookies belonging to other domains
│                       │      │                   from a shared
│                       │      │                   cookie jar, such as the one used by urllib's
│                       │      │                   HTTPCookieProcessor. The fix
│                       │      │                   consults the cookie policy before an expired cookie may
│                       │      │                   delete an existing
│                       │      │                   one, as required by RFC 6265 section 5.3. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-346 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ╰ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/11/09
│                       │      │                  │       /24 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124249 
│                       │      │                  ├ [2] : https://github.com/python/cpython/commit/4e9d037f1cfc
│                       │      │                  │       8e29efcb1f67bc668e06ff2b6643 
│                       │      │                  ├ [3] : https://github.com/python/cpython/commit/56d893d8d44b
│                       │      │                  │       75f2bd70d41d4a943346247d4603 
│                       │      │                  ├ [4] : https://github.com/python/cpython/commit/8eb3d2c1c41c
│                       │      │                  │       a7ce628554413981c1eb763a1494 
│                       │      │                  ├ [5] : https://github.com/python/cpython/commit/ac1d49f4fbb3
│                       │      │                  │       3941475c5aa3cb663ab39d64cb73 
│                       │      │                  ├ [6] : https://github.com/python/cpython/commit/c43d8adf46d7
│                       │      │                  │       a73d9d8d4a671aa8d3f15467aca4 
│                       │      │                  ├ [7] : https://github.com/python/cpython/issues/161569 
│                       │      │                  ├ [8] : https://github.com/python/cpython/pull/161570 
│                       │      │                  ├ [9] : https://mail.python.org/archives/list/security-announ
│                       │      │                  │       ce@python.org/thread/Y6IKNZ2VZUS2L6CLQICSFUEMCLT7OLTY
│                       │      │                  │       / 
│                       │      │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-124249 
│                       │      │                  ╰ [11]: https://www.cve.org/CVERecord?id=CVE-2026-124249 
│                       │      ├ PublishedDate   : 2026-11-09T15:17:14.963Z 
│                       │      ╰ LastModifiedDate: 2026-12-10T01:17:36.107Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-16052 
│                       │      ├ PkgID           : python3-pycache-pyc0@3.14.10-r1 
│                       │      ├ PkgName         : python3-pycache-pyc0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.10-r1?arch=x
│                       │      │                  │       86_64&distro=3.25.0 
│                       │      │                  ╰ UID : d70336e952a26304 
│                       │      ├ InstalledVersion: 3.14.10-r1 
│                       │      ├ FixedVersion    : 3.14.11-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                       │      │                  │         46af54987b0f41b354ec 
│                       │      │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                       │      │                            220fcd2cbe4db64efc28 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16052 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6f1a4aa6ddeb087a7303c65e0ae2ef95ecea19e8194a877d6d1fb
│                       │      │                   595f07616db 
│                       │      ├ Title           : python: python: Cookie restriction bypass via unescaped
│                       │      │                   semicolons in http.cookies.Morsel 
│                       │      ├ Description     : The http.cookies.Morsel class allows separator semicolons in
│                       │      │                    attribute
│                       │      │                   values
│                       │      │                   and includes them verbatim in all output formats. An
│                       │      │                   attacker who can
│                       │      │                   control
│                       │      │                   these values could use this to relax the cookie's Domain or
│                       │      │                   SameSite
│                       │      │                   restrictions. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-74 
│                       │      ├ VendorSeverity   ╭ amazon : 2 
│                       │      │                  ├ bitnami: 1 
│                       │      │                  ╰ redhat : 2 
│                       │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:N
│                       │      │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                       │      │                  │         ╰ V40Score : 2.3 
│                       │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:
│                       │      │                            │           L/A:N 
│                       │      │                            ╰ V3Score : 4.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16052 
│                       │      │                  ├ [1]: https://github.com/python/cpython/issues/161707 
│                       │      │                  ├ [2]: https://github.com/python/cpython/pull/161711 
│                       │      │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                       │      │                  │      e@python.org/thread/IZL4QUFV7PKGT2JYSU2DCBMLTWYJDGKZ/
│                       │      │                  │      [m 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-16052 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-16052 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:44.237Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T17:18:06.23Z 
│                       ╰ [27] ╭ VulnerabilityID : CVE-2026-115559 
│                              ├ PkgID           : python3-pycache-pyc0@3.14.10-r1 
│                              ├ PkgName         : python3-pycache-pyc0 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/python3-pycache-pyc0@3.14.10-r1?arch=x
│                              │                  │       86_64&distro=3.25.0 
│                              │                  ╰ UID : d70336e952a26304 
│                              ├ InstalledVersion: 3.14.10-r1 
│                              ├ FixedVersion    : 3.14.11-r0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:9244267642cadfd3c52d8d949a7af2a9041295edd07e
│                              │                  │         46af54987b0f41b354ec 
│                              │                  ╰ DiffID: sha256:8fe5d7c975a9bb28af579aa35f747b30b0d999ada834
│                              │                            220fcd2cbe4db64efc28 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-115559 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:c968cec975d9ee45276ab78bad695448ccd08b46cbc85f5b61e49
│                              │                   d8bc453b859 
│                              ├ Title           : python: python: Response injection in imaplib via unpurged
│                              │                   buffer during STARTTLS 
│                              ├ Description     : IMAP4.starttls() wraps the socket in TLS but leaves
│                              │                   self._readbuf, imaplib's own read-ahead buffer, untouched.
│                              │                   Any plaintext bytes that arrived in the same recv() as the
│                              │                   tagged OK to STARTTLS are returned by readline() after the
│                              │                   handshake, so the client treats them as the first responses
│                              │                   on the protected channel. A network attacker who cannot
│                              │                   break TLS can append forged lines after the server's OK, let
│                              │                    the handshake complete with the real server and a valid
│                              │                   certificate, and have the client accept the forged
│                              │                   CAPABILITY and the forged tagged completion of the next
│                              │                   command. This is the STARTTLS command/response injection
│                              │                   class of CVE-2011-0411. 
│                              ├ Severity        : LOW 
│                              ├ CweIDs           ─ [0]: CWE-319 
│                              ├ VendorSeverity   ╭ amazon : 2 
│                              │                  ├ azure  : 2 
│                              │                  ├ bitnami: 2 
│                              │                  ╰ redhat : 1 
│                              ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N
│                              │                  │         │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                              │                  │         ╰ V40Score : 6.3 
│                              │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                              │                            │           L/A:N 
│                              │                            ╰ V3Score : 3.7 
│                              ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-115559 
│                              │                  ├ [1]: https://github.com/python/cpython/issues/160369 
│                              │                  ├ [2]: https://github.com/python/cpython/pull/160370 
│                              │                  ├ [3]: https://mail.python.org/archives/list/security-announc
│                              │                  │      e@python.org/thread/LVAGFOFG26QVXEM6VXXPRMMOZBHM4CVB/
│                              │                  │      [m 
│                              │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-115559 
│                              │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-115559 
│                              ├ PublishedDate   : 2026-11-10T19:19:11.053Z 
│                              ╰ LastModifiedDate: 2026-11-16T19:17:26.107Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
