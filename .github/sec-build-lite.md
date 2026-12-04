```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:build-lite (alpine 3.25.0_alpha20260805) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : busybox@1.38.0-r8 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r8?arch=x86_64&distro=3
│                       │      │                  │       .25.0_alpha20260805 
│                       │      │                  ╰ UID : 438ce47162e32041 
│                       │      ├ InstalledVersion: 1.38.0-r8 
│                       │      ├ FixedVersion    : 1.38.0-r9 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9427810251edc97c0804ce8f71e7bf5d97da3a747cc2aa8296cf3
│                       │      │                   6974b31d6d0 
│                       │      ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │      │                   HTTP daemon document root 
│                       │      ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │      │                   httpd without an explicit document root or reduced-privilege
│                       │      │                    user when HTTPD_OPTS is unset. In the validated standard
│                       │      │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                       │      │                   its working directory and listens on port 80. Because
│                       │      │                   BusyBox uses its current directory as the default HTTP home,
│                       │      │                    an unauthenticated network client can retrieve
│                       │      │                   URL-addressable files and special filesystem objects that
│                       │      │                   the root process can open. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-552 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │      │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │      │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/06
│                       │      │                  │      463674236653aa3ba0795479b04675c29e668c/main/busybox/ht
│                       │      │                  │      tpd.initd 
│                       │      │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/
│                       │      │                  │      670c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │      │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/
│                       │      │                  │      busybox-extras-openrc 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │      ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r8 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r8?arch=x86_64&di
│                       │      │                  │       stro=3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 395a14750067ba00 
│                       │      ├ InstalledVersion: 1.38.0-r8 
│                       │      ├ FixedVersion    : 1.38.0-r9 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ca6de5cc8c6eec97fef9b0b7a451c47d2e578bca00202eb8aad92
│                       │      │                   dde542eaca0 
│                       │      ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │      │                   HTTP daemon document root 
│                       │      ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │      │                   httpd without an explicit document root or reduced-privilege
│                       │      │                    user when HTTPD_OPTS is unset. In the validated standard
│                       │      │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                       │      │                   its working directory and listens on port 80. Because
│                       │      │                   BusyBox uses its current directory as the default HTTP home,
│                       │      │                    an unauthenticated network client can retrieve
│                       │      │                   URL-addressable files and special filesystem objects that
│                       │      │                   the root process can open. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-552 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │      │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │      │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/06
│                       │      │                  │      463674236653aa3ba0795479b04675c29e668c/main/busybox/ht
│                       │      │                  │      tpd.initd 
│                       │      │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/
│                       │      │                  │      670c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │      │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/
│                       │      │                  │      busybox-extras-openrc 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │      ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 51cd4ada20505d7a 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:356e8ee53b154348128b72f9f017cab5dc2e38a44404765fed20c
│                       │      │                   3020064adf8 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/734c6cd7444b
│                       │      │                  │      dbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c94e74a0d627
│                       │      │                  │      3109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/dec00b87a89e
│                       │      │                  │      8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 51cd4ada20505d7a 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6822ab412087e1557b548517c8340e89f725d68f388b16c36d1ee
│                       │      │                   8a576fffe5c 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-401 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/22291a6af12f
│                       │      │                  │      158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/ead311df1037
│                       │      │                  │      e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/f3acb0a33280
│                       │      │                  │      46741479482c51cec815839e1b05 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 51cd4ada20505d7a 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e3071440d003a48d675e8e078882dfa2f6677f970be2430886eb6
│                       │      │                   344638c84de 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-407 
│                       │      │                  ╰ [1]: CWE-400 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/14a9f9ad6e8a
│                       │      │                  │      17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/468c287cf451
│                       │      │                  │      a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/c37874e29c43
│                       │      │                  │      e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 51cd4ada20505d7a 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a8dcf9cbbb16318f1a4a0100edf5d860147c90aadf511ef8265ce
│                       │      │                   48c96e06ab7 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/1ad851363d5b
│                       │      │                  │      8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a7e57082ccb2
│                       │      │                  │      7330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/fecc9ee387f3
│                       │      │                  │      be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 51cd4ada20505d7a 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bc9de62f300da63a6c723afd248a4f39c4ba8498c13c48be05feb
│                       │      │                   a6516bd93ea 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/0486dfadfec5
│                       │      │                  │      58e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c57a5ccf0c06
│                       │      │                  │      0755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d
│                       │      │                  │      40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 51cd4ada20505d7a 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e5fbe00e79b2976efbc9831f30a5453e6eb0cbdf51ff1b03aa1c5
│                       │      │                   3e00958685b 
│                       │      ├ Title           : openssl: openssl: Message forgery via improper processing of
│                       │      │                    additional authenticated data in AES-SIV 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-345 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed02
│                       │      │                  │      e337ac260d45a583353edab40070 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625b
│                       │      │                  │      83643e4896115683cc12f39a8df6 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade1
│                       │      │                  │      2430eb6ada25224ba04261310c41 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro
│                       │      │                  │       =3.25.0_alpha20260805 
│                       │      │                  ╰ UID : 51cd4ada20505d7a 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8f026cb40627a0fc55ccf966a623e69dc5cd252488bb46506b5d7
│                       │      │                   c9bd44c37a3 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/05bfccf68184
│                       │      │                  │      665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/7a14b6e410c8
│                       │      │                  │      81365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/fead004f52d6
│                       │      │                  │      e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : ee21e776a3eadbef 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8d0a694be15fb9167eacc58d766275e25d995b86a4ee58decfa0d
│                       │      │                   12147da02ab 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/734c6cd7444b
│                       │      │                  │      dbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c94e74a0d627
│                       │      │                  │      3109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/dec00b87a89e
│                       │      │                  │      8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : ee21e776a3eadbef 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a39c6534523ad8d24bb65edd3f856d244c7f739d60c9602832591
│                       │      │                   174c2461008 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-401 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/22291a6af12f
│                       │      │                  │      158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/ead311df1037
│                       │      │                  │      e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/f3acb0a33280
│                       │      │                  │      46741479482c51cec815839e1b05 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : ee21e776a3eadbef 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:06d1d1b0e4e6911b60357b0f03034fc21d10f42b440cd5fd57a1d
│                       │      │                   916cf920eef 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-407 
│                       │      │                  ╰ [1]: CWE-400 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/14a9f9ad6e8a
│                       │      │                  │      17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/468c287cf451
│                       │      │                  │      a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/c37874e29c43
│                       │      │                  │      e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : ee21e776a3eadbef 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7cb84cf6eaa3cce5de9eb0e595194b626613a16cb368c8341db8d
│                       │      │                   ba856e5750a 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/1ad851363d5b
│                       │      │                  │      8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a7e57082ccb2
│                       │      │                  │      7330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/fecc9ee387f3
│                       │      │                  │      be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : ee21e776a3eadbef 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0357c556b8df5f948ab70adda4b62f6ecbbd9f521de0ebf9a10d9
│                       │      │                   b3d21ad76d4 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/0486dfadfec5
│                       │      │                  │      58e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c57a5ccf0c06
│                       │      │                  │      0755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d
│                       │      │                  │      40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : ee21e776a3eadbef 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ab57f16014268b7a71283fb88ae97c7281e536f11f68471e811d7
│                       │      │                   371f17a2293 
│                       │      ├ Title           : openssl: openssl: Message forgery via improper processing of
│                       │      │                    additional authenticated data in AES-SIV 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-345 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed02
│                       │      │                  │      e337ac260d45a583353edab40070 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625b
│                       │      │                  │      83643e4896115683cc12f39a8df6 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade1
│                       │      │                  │      2430eb6ada25224ba04261310c41 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : libssl3@3.5.9-r1 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : ee21e776a3eadbef 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:79090e7df1b1b114426aa861ea4d8f86a4f6d223cb2fdc0b6804a
│                       │      │                   b15c43c5992 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/05bfccf68184
│                       │      │                  │      665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/7a14b6e410c8
│                       │      │                  │      81365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/fead004f52d6
│                       │      │                  │      e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 380da1055ddae2eb 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4be9ef377947bcfe27b1cbf933e55410fbef6efc3fab8f4725902
│                       │      │                   29ba5936897 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/734c6cd7444b
│                       │      │                  │      dbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c94e74a0d627
│                       │      │                  │      3109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/dec00b87a89e
│                       │      │                  │      8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 380da1055ddae2eb 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6a4ddadcfb7b0ec1a93ff5b70152dbcb0bdb6fe71eac64e9eac36
│                       │      │                   a45168c01fb 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-401 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/22291a6af12f
│                       │      │                  │      158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/ead311df1037
│                       │      │                  │      e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/f3acb0a33280
│                       │      │                  │      46741479482c51cec815839e1b05 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 380da1055ddae2eb 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:850e368e00e8c00d21de1518154ae8fa0939e1478757499da532c
│                       │      │                   c639babf58f 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-407 
│                       │      │                  ╰ [1]: CWE-400 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/14a9f9ad6e8a
│                       │      │                  │      17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/468c287cf451
│                       │      │                  │      a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/c37874e29c43
│                       │      │                  │      e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 380da1055ddae2eb 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4ef362b8abd53110baa4e2bab03c44bc9880d3cbdf7b72ca05faa
│                       │      │                   2dd55b043fb 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/1ad851363d5b
│                       │      │                  │      8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a7e57082ccb2
│                       │      │                  │      7330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/fecc9ee387f3
│                       │      │                  │      be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [5]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [7]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [8]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 380da1055ddae2eb 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:95acadc7f158cf9af758d61b6bed4e840ed9c30dcfbed076b20f4
│                       │      │                   be6546fb247 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/0486dfadfec5
│                       │      │                  │      58e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c57a5ccf0c06
│                       │      │                  │      0755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d
│                       │      │                  │      40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 380da1055ddae2eb 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:620cc2ad1084f81744c7702001ac8002fe0991275b1e619ad46ae
│                       │      │                   7ac6682968f 
│                       │      ├ Title           : openssl: openssl: Message forgery via improper processing of
│                       │      │                    additional authenticated data in AES-SIV 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-345 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed02
│                       │      │                  │      e337ac260d45a583353edab40070 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625b
│                       │      │                  │      83643e4896115683cc12f39a8df6 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade1
│                       │      │                  │      2430eb6ada25224ba04261310c41 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : openssl@3.5.9-r1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.
│                       │      │                  │       25.0_alpha20260805 
│                       │      │                  ╰ UID : 380da1055ddae2eb 
│                       │      ├ InstalledVersion: 3.5.9-r1 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                       │      │                  │         4e01469cdc8f840a6f91 
│                       │      │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                       │      │                            c5fa88b9b1f363fbfa3e 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b569ed876001fc396bcd7af963e35da090cb70e7336612866bdb4
│                       │      │                   e6095e63cf0 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/05bfccf68184
│                       │      │                  │      665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/7a14b6e410c8
│                       │      │                  │      81365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/fead004f52d6
│                       │      │                  │      e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ╰ [23] ╭ VulnerabilityID : CVE-2026-140044 
│                              ├ PkgID           : ssl_client@1.38.0-r8 
│                              ├ PkgName         : ssl_client 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r8?arch=x86_64&distr
│                              │                  │       o=3.25.0_alpha20260805 
│                              │                  ╰ UID : 6b4366108456c2d9 
│                              ├ InstalledVersion: 1.38.0-r8 
│                              ├ FixedVersion    : 1.38.0-r9 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:4dddc8704abc0a1b7c62403a2537a66ada3b710d19d6
│                              │                  │         4e01469cdc8f840a6f91 
│                              │                  ╰ DiffID: sha256:bb0ab30bfb0622f6970846ec41ccd33aab345050ffe7
│                              │                            c5fa88b9b1f363fbfa3e 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:6e88cd0bf8e6f4ccbecfb73d4d6d68aa3db39cec639f4db33650f
│                              │                   4ac8fd0bda6 
│                              ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                              │                   HTTP daemon document root 
│                              ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                              │                   httpd without an explicit document root or reduced-privilege
│                              │                    user when HTTPD_OPTS is unset. In the validated standard
│                              │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                              │                   its working directory and listens on port 80. Because
│                              │                   BusyBox uses its current directory as the default HTTP home,
│                              │                    an unauthenticated network client can retrieve
│                              │                   URL-addressable files and special filesystem objects that
│                              │                   the root process can open. 
│                              ├ Severity        : HIGH 
│                              ├ CweIDs           ─ [0]: CWE-552 
│                              ├ VendorSeverity   ─ redhat: 3 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 7.5 
│                              ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                              │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                              │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/06
│                              │                  │      463674236653aa3ba0795479b04675c29e668c/main/busybox/ht
│                              │                  │      tpd.initd 
│                              │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/
│                              │                  │      670c4c332e98ff2e88db95867c088c82161d1cf5 
│                              │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                              │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/
│                              │                  │      busybox-extras-openrc 
│                              │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                              ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                              ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
