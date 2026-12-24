```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:build-lite (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ─ [0] ╭ VulnerabilityID : CVE-2026-155441 
│                             ├ PkgID           : krb5-libs@1.22.4-r0 
│                             ├ PkgName         : krb5-libs 
│                             ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.4-r0?arch=x86_64&distro=
│                             │                  │       3.25.0 
│                             │                  ╰ UID : ab40ac3e21b93e42 
│                             ├ InstalledVersion: 1.22.4-r0 
│                             ├ FixedVersion    : 1.22.5-r0 
│                             ├ Status          : fixed 
│                             ├ Layer            ╭ Digest: sha256:ee56d00f0fce4e94e01a328df81df09480dfeaca0d090
│                             │                  │         29e24bf13925973f6ae 
│                             │                  ╰ DiffID: sha256:34a164f0ae5a69d4873d56971acdb491653198bbaae89
│                             │                            ab64fa1ef4bd9fa0432 
│                             ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-155441 
│                             ├ DataSource       ╭ ID  : alpine 
│                             │                  ├ Name: Alpine Secdb 
│                             │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                             ├ Fingerprint     : sha256:36df55c1452404028fd0d3e5b9f882c90cfb5e4af27f83d23c6cbb
│                             │                   00e957b2c0 
│                             ├ Title           : In MIT krb5 (aka Kerberos 5) 1.22.4, an authenticated
│                             │                   attacker ca ... 
│                             ├ Description     : In MIT krb5 (aka Kerberos 5) 1.22.4, an authenticated
│                             │                   attacker can cause kadmind to free an invalid pointer during
│                             │                   a password-change request. 
│                             ├ Severity        : UNKNOWN 
│                             ├ CweIDs           ─ [0]: CWE-590 
│                             ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/12/18/8 
│                             │                  ├ [1]: https://github.com/krb5/krb5/commit/7481bbaa80b6865b5af
│                             │                  │      2bf6cae57bc06020826bd 
│                             │                  ├ [2]: https://web.mit.edu/kerberos/ 
│                             │                  ├ [3]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                             │                  ╰ [4]: https://web.mit.edu/kerberos/krb5-1.22/krb5-1.22.5.html 
│                             ├ PublishedDate   : 2026-12-20T21:16:06.143Z 
│                             ╰ LastModifiedDate: 2026-12-23T19:18:09.807Z 
╰ [1] ╭ Target         : Java 
      ├ Class          : lang-pkgs 
      ├ Type           : jar 
      ├ Packages        
      ╰ Vulnerabilities ─ [0] ╭ VulnerabilityID : CVE-2026-142242 
                              ├ VendorIDs        ─ [0]: GHSA-j78m-9g88-c867 
                              ├ PkgName         : io.jsonwebtoken:jjwt-impl 
                              ├ PkgPath         : openaf/openaf.jar 
                              ├ PkgIdentifier    ╭ PURL: pkg:maven/io.jsonwebtoken/jjwt-impl@0.13.0 
                              │                  ╰ UID : fb75cc968ac3dc0d 
                              ├ InstalledVersion: 0.13.0 
                              ├ Status          : affected 
                              ├ Layer            ╭ Digest: sha256:ee56d00f0fce4e94e01a328df81df09480dfeaca0d090
                              │                  │         29e24bf13925973f6ae 
                              │                  ╰ DiffID: sha256:34a164f0ae5a69d4873d56971acdb491653198bbaae89
                              │                            ab64fa1ef4bd9fa0432 
                              ├ SeveritySource  : ghsa 
                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-142242 
                              ├ DataSource       ╭ ID  : ghsa 
                              │                  ├ Name: GitHub Security Advisory Maven 
                              │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
                              │                          osystem%3Amaven 
                              ├ Fingerprint     : sha256:b7f1063ec4b04c15a92e2c8794adcae3e69ab7405be9c609868422
                              │                   387c04f758 
                              ├ Title           : JWT vulnerable to memory exhaustion through unbounded JWE
                              │                   decompression 
                              ├ Description     : JJWT through 0.13.0 contains an unbounded decompression
                              │                   vulnerability in DefaultJwtParser that allows unauthenticated
                              │                    remote attackers to exhaust memory by submitting highly
                              │                   compressible JWEs. Attackers who know the recipient's public
                              │                   key can craft small DEF or GZIP compressed JWEs using
                              │                   RSA-OAEP, RSA1_5 or ECDH-ES that inflate to hundreds of
                              │                   megabytes, causing OutOfMemoryError and denial of service. 
                              ├ Severity        : HIGH 
                              ├ CweIDs           ─ [0]: CWE-409 
                              ├ VendorSeverity   ─ ghsa: 3 
                              ├ CVSS             ─ ghsa ╭ V3Vector : CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H 
                              │                         ├ V40Vector: CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:
                              │                         │            N/VA:H/SC:N/SI:N/SA:N 
                              │                         ├ V3Score  : 5.9 
                              │                         ╰ V40Score : 8.2 
                              ├ References       ╭ [0]: https://github.com/jwtk/jjwt 
                              │                  ├ [1]: https://github.com/jwtk/jjwt/blob/0.13.0/impl/src/main/
                              │                  │      java/io/jsonwebtoken/impl/DefaultJwtParser.java#L567-L5
                              │                  │      91 
                              │                  ├ [2]: https://github.com/jwtk/jjwt/blob/0.13.0/impl/src/main/
                              │                  │      java/io/jsonwebtoken/impl/compression/AbstractCompressi
                              │                  │      onAlgorithm.java#L153-L168 
                              │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-142242 
                              │                  ╰ [4]: https://www.vulncheck.com/advisories/jjwt-through-0.13.
                              │                         0-memory-exhaustion-via-unbounded-jwe-payload-decompres
                              │                         sion 
                              ├ PublishedDate   : 2026-12-02T17:17:48.28Z 
                              ╰ LastModifiedDate: 2026-12-04T16:29:40.94Z 
```
