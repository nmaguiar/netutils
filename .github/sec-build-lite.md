```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:build-lite (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-131917 
│                       │     ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │     ├ PkgName         : krb5-libs 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro=
│                       │     │                  │       3.25.0 
│                       │     │                  ╰ UID : 4a1c61d68d85b114 
│                       │     ├ InstalledVersion: 1.22.3-r0 
│                       │     ├ FixedVersion    : 1.22.4-r0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a1
│                       │     │                  │         7d7fa86d0b4c5f1d84c 
│                       │     │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f90
│                       │     │                            b9726c4af917db22a46 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-131917 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:d21567a34336c419bf586e5810f8f8ae8fb05204ed30b1d025afb8
│                       │     │                   3af2c753f2 
│                       │     ├ Title           : MIT krb5 (aka Kerberos 5) before 1.22.4 is vulnerable to a
│                       │     │                   ping-pong d ... 
│                       │     ├ Description     : MIT krb5 (aka Kerberos 5) before 1.22.4 is vulnerable to a
│                       │     │                   ping-pong denial of service attack against kadmind via the
│                       │     │                   password-change service. 
│                       │     ├ Severity        : UNKNOWN 
│                       │     ├ CweIDs           ─ [0]: CWE-405 
│                       │     ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │     ├ PublishedDate   : 2026-12-15T06:20:19.547Z 
│                       │     ╰ LastModifiedDate: 2026-12-15T06:20:19.547Z 
│                       ├ [1] ╭ VulnerabilityID : CVE-2026-131918 
│                       │     ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │     ├ PkgName         : krb5-libs 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro=
│                       │     │                  │       3.25.0 
│                       │     │                  ╰ UID : 4a1c61d68d85b114 
│                       │     ├ InstalledVersion: 1.22.3-r0 
│                       │     ├ FixedVersion    : 1.22.4-r0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a1
│                       │     │                  │         7d7fa86d0b4c5f1d84c 
│                       │     │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f90
│                       │     │                            b9726c4af917db22a46 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-131918 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:b845d3e8311bf466209c0c19cf4eb44b1a1d25769c521598e6ed82
│                       │     │                   c139bd8d6a 
│                       │     ├ Title           : In MIT krb5 (aka Kerberos 5) before 1.22.4, the KDC skips the
│                       │     │                    TGS auth ... 
│                       │     ├ Description     : In MIT krb5 (aka Kerberos 5) before 1.22.4, the KDC skips the
│                       │     │                    TGS authenticator checksum validation if the request cannot
│                       │     │                   be decoded by the KDC's simple ASN.1 DER decoder. Using this
│                       │     │                   flaw, an attacker who records a TGS request can cause the KDC
│                       │     │                    to issue tickets with parameters of the attacker's choosing
│                       │     │                   for the next few minutes. The attacker will not obtain the
│                       │     │                   issued tickets' session keys, and thus cannot authenticate to
│                       │     │                    application servers using them. An attacker could use this
│                       │     │                   vulnerability to falsify messages in the KDC log. An attacker
│                       │     │                    with privileges under the traditional S4U2Proxy
│                       │     │                   authorization model, but not the ok-to-auth-as-delegate
│                       │     │                   privilege, could use this attack to create false evidence
│                       │     │                   tickets. 
│                       │     ├ Severity        : UNKNOWN 
│                       │     ├ CweIDs           ─ [0]: CWE-347 
│                       │     ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │     ├ PublishedDate   : 2026-12-15T06:20:19.707Z 
│                       │     ╰ LastModifiedDate: 2026-12-15T06:20:19.707Z 
│                       ├ [2] ╭ VulnerabilityID : CVE-2026-137717 
│                       │     ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │     ├ PkgName         : krb5-libs 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro=
│                       │     │                  │       3.25.0 
│                       │     │                  ╰ UID : 4a1c61d68d85b114 
│                       │     ├ InstalledVersion: 1.22.3-r0 
│                       │     ├ FixedVersion    : 1.22.4-r0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a1
│                       │     │                  │         7d7fa86d0b4c5f1d84c 
│                       │     │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f90
│                       │     │                            b9726c4af917db22a46 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-137717 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:c7187b9f11037d57c6399ed5810d6a06fdd8325c45887bc7b1dc09
│                       │     │                   5308ddb6f1 
│                       │     ├ Title           : In MIT krb5 (aka Kerberos 5) 1.10 through 1.22.x before
│                       │     │                   1.22.4, an una ... 
│                       │     ├ Description     : In MIT krb5 (aka Kerberos 5) 1.10 through 1.22.x before
│                       │     │                   1.22.4, an unauthenticated attacker can crash the KDC by
│                       │     │                   exhausting its stack, by using many padata elements in an
│                       │     │                   AS-REQ. 
│                       │     ├ Severity        : UNKNOWN 
│                       │     ├ CweIDs           ─ [0]: CWE-674 
│                       │     ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │     ├ PublishedDate   : 2026-12-15T06:20:23.5Z 
│                       │     ╰ LastModifiedDate: 2026-12-15T06:20:23.5Z 
│                       ├ [3] ╭ VulnerabilityID : CVE-2026-138338 
│                       │     ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │     ├ PkgName         : krb5-libs 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro=
│                       │     │                  │       3.25.0 
│                       │     │                  ╰ UID : 4a1c61d68d85b114 
│                       │     ├ InstalledVersion: 1.22.3-r0 
│                       │     ├ FixedVersion    : 1.22.4-r0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a1
│                       │     │                  │         7d7fa86d0b4c5f1d84c 
│                       │     │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f90
│                       │     │                            b9726c4af917db22a46 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-138338 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:66b55ee2d2554581e90a905779912211f0840846605d9b9088bf62
│                       │     │                   b53e077239 
│                       │     ├ Title           : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │     │                   1.22.4, an atta ... 
│                       │     ├ Description     : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │     │                   1.22.4, an attacker can circumvent the account lockout system
│                       │     │                    by sending multiple pa-data elements in an AS-REQ. 
│                       │     ├ Severity        : UNKNOWN 
│                       │     ├ CweIDs           ─ [0]: CWE-307 
│                       │     ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │     ├ PublishedDate   : 2026-12-15T03:17:52.053Z 
│                       │     ╰ LastModifiedDate: 2026-12-15T03:17:52.053Z 
│                       ├ [4] ╭ VulnerabilityID : CVE-2026-144713 
│                       │     ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │     ├ PkgName         : krb5-libs 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro=
│                       │     │                  │       3.25.0 
│                       │     │                  ╰ UID : 4a1c61d68d85b114 
│                       │     ├ InstalledVersion: 1.22.3-r0 
│                       │     ├ FixedVersion    : 1.22.4-r0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a1
│                       │     │                  │         7d7fa86d0b4c5f1d84c 
│                       │     │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f90
│                       │     │                            b9726c4af917db22a46 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-144713 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:aedc7706b33e47039eeeedf715126c295722bcf94ad623de0a8aa7
│                       │     │                   a11343f7e9 
│                       │     ├ Title           : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │     │                   1.22.4, an atta ... 
│                       │     ├ Description     : In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before
│                       │     │                   1.22.4, an attacker with control of a Kerberos realm
│                       │     │                   connected to the local realm can issue tickets whose clients
│                       │     │                   improperly match rule-based auth_to_local configuration
│                       │     │                   directives intended to match principals in other realms. 
│                       │     ├ Severity        : UNKNOWN 
│                       │     ├ CweIDs           ─ [0]: CWE-863 
│                       │     ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │     ├ PublishedDate   : 2026-12-15T06:20:26.257Z 
│                       │     ╰ LastModifiedDate: 2026-12-15T06:20:26.257Z 
│                       ├ [5] ╭ VulnerabilityID : CVE-2026-144714 
│                       │     ├ PkgID           : krb5-libs@1.22.3-r0 
│                       │     ├ PkgName         : krb5-libs 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro=
│                       │     │                  │       3.25.0 
│                       │     │                  ╰ UID : 4a1c61d68d85b114 
│                       │     ├ InstalledVersion: 1.22.3-r0 
│                       │     ├ FixedVersion    : 1.22.4-r0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a1
│                       │     │                  │         7d7fa86d0b4c5f1d84c 
│                       │     │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f90
│                       │     │                            b9726c4af917db22a46 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-144714 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:b88eaa7c2657cd74b705d6809e4236ca5975a35396d890a756051d
│                       │     │                   b7347eeb97 
│                       │     ├ Title           : In MIT krb5 (aka Kerberos 5) before 1.22.4, an authenticated
│                       │     │                   attacker  ... 
│                       │     ├ Description     : In MIT krb5 (aka Kerberos 5) before 1.22.4, an authenticated
│                       │     │                   attacker can exhaust the memory resources of a KDC via a
│                       │     │                   single request, due to quadratic memory consumption in the
│                       │     │                   process of looking for an alternate cross-realm TGS
│                       │     │                   principal. 
│                       │     ├ Severity        : UNKNOWN 
│                       │     ├ CweIDs           ─ [0]: CWE-789 
│                       │     ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                       │     ├ PublishedDate   : 2026-12-15T06:20:26.423Z 
│                       │     ╰ LastModifiedDate: 2026-12-15T06:20:26.423Z 
│                       ╰ [6] ╭ VulnerabilityID : CVE-2026-144716 
│                             ├ PkgID           : krb5-libs@1.22.3-r0 
│                             ├ PkgName         : krb5-libs 
│                             ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/krb5-libs@1.22.3-r0?arch=x86_64&distro=
│                             │                  │       3.25.0 
│                             │                  ╰ UID : 4a1c61d68d85b114 
│                             ├ InstalledVersion: 1.22.3-r0 
│                             ├ FixedVersion    : 1.22.4-r0 
│                             ├ Status          : fixed 
│                             ├ Layer            ╭ Digest: sha256:cbdc61e9189adbc78b755d077a32835de81e3098458a1
│                             │                  │         7d7fa86d0b4c5f1d84c 
│                             │                  ╰ DiffID: sha256:f07e57c6757d57e6663883f71b3425a58847412619f90
│                             │                            b9726c4af917db22a46 
│                             ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-144716 
│                             ├ DataSource       ╭ ID  : alpine 
│                             │                  ├ Name: Alpine Secdb 
│                             │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                             ├ Fingerprint     : sha256:1623b160d8bb71539deb733bd271c914570916c713d87f4b32f3ac
│                             │                   361e7f6cd3 
│                             ├ Title           : In MIT krb5 (aka Kerberos 5) 1.7 through 1.22.x before
│                             │                   1.22.4, an atta ... 
│                             ├ Description     : In MIT krb5 (aka Kerberos 5) 1.7 through 1.22.x before
│                             │                   1.22.4, an attacker in possession of a two-component
│                             │                   principal whose first component is a left substring of
│                             │                   "kiprop" can authenticate to kadmind's iprop service as any
│                             │                   client principal and obtain access to Kerberos database
│                             │                   contents, including key data encrypted in the database master
│                             │                    key. 
│                             ├ Severity        : UNKNOWN 
│                             ├ CweIDs           ─ [0]: CWE-289 
│                             ├ References       ─ [0]: https://web.mit.edu/kerberos/krb5-1.22/ 
│                             ├ PublishedDate   : 2026-12-15T06:20:26.593Z 
│                             ╰ LastModifiedDate: 2026-12-15T06:20:26.593Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
