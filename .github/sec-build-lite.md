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
│                             ╰ LastModifiedDate: 2026-12-20T21:16:06.143Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
