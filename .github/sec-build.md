```yaml
╭ [0] ╭ Target         : nmaguiar/netutils:build (ubuntu 26.10) 
│     ├ Class          : os-pkgs 
│     ├ Type           : ubuntu 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-102473 
│                       │      ├ PkgID           : dash@0.5.12-12ubuntu3 
│                       │      ├ PkgName         : dash 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dash@0.5.12-12ubuntu3?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : db5312db4f972f4f 
│                       │      ├ InstalledVersion: 0.5.12-12ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102473 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:be4ff41e63813579e0727bd0c1143577d969740a5bd7a976bdc3d
│                       │      │                   f80ee8c38a3 
│                       │      ├ Title           : dash: dash: Super-polynomial backtracking in pmatch when
│                       │      │                   libc fnmatch is disabled 
│                       │      ├ Description     : A flaw was found in dash. When built without libc fnmatch,
│                       │      │                   the internal pmatch() matcher implements * by unbounded
│                       │      │                   recursion over candidate positions. A local user who can
│                       │      │                   plant filenames, or otherwise feed that matcher, can make a
│                       │      │                   short multi-star pattern such as *.*.*.*.*.tar.gz consume
│                       │      │                   excessive CPU. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-1333 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-102473 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2543005 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-102473 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-102473 
│                       │      ├ PublishedDate   : 2026-09-29T10:17:10.383Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T17:17:31.79Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-102474 
│                       │      ├ PkgID           : dash@0.5.12-12ubuntu3 
│                       │      ├ PkgName         : dash 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dash@0.5.12-12ubuntu3?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : db5312db4f972f4f 
│                       │      ├ InstalledVersion: 0.5.12-12ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-102474 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f340df0d13d35778fb1d8ea9f73c5542db02a753565b768921686
│                       │      │                   7a22905032c 
│                       │      ├ Title           : dash: dash: Heap out-of-bounds write in conv_escape via
│                       │      │                   undersized Unicode escape reservation 
│                       │      ├ Description     : A flaw was found in dash. The printf builtin reserves four
│                       │      │                   bytes before converting a Unicode \u or \U escape, but the
│                       │      │                   multi-byte token can need five or six bytes. A local user
│                       │      │                   who can supply such an escape to dash printf or echo %b,
│                       │      │                   including through dash -c and a positional argument, can
│                       │      │                   write one or two bytes past that reservation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-102474 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2543004 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-102474 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-102474 
│                       │      ├ PublishedDate   : 2026-09-29T10:17:10.707Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T17:17:31.94Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-19617 
│                       │      ├ PkgID           : dmsetup@2:1.02.205-2ubuntu4 
│                       │      ├ PkgName         : dmsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/dmsetup@1.02.205-2ubuntu4?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 33e5b49887fe1320 
│                       │      ├ InstalledVersion: 2:1.02.205-2ubuntu4 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-19617 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:85ffa350ad10cb87fba6563c45ee6d532d5bff0a86d72a0647e09
│                       │      │                   08741e6bb43 
│                       │      ├ Title           : libdm: lvm2: libdm: Denial of Service via uncontrolled
│                       │      │                   recursion in config parser 
│                       │      ├ Description     : A flaw was found in libdm. A local attacker could craft a
│                       │      │                   malicious Logical Volume Manager (LVM) metadata
│                       │      │                   configuration with deeply nested structures. This could lead
│                       │      │                    to uncontrolled recursion in the libdm configuration file
│                       │      │                   parser, exhausting the stack and causing any LVM command
│                       │      │                   reading the metadata to crash. This vulnerability results in
│                       │      │                    a Denial of Service (DoS) for affected systems. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:73989 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-19617 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2514626 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-19617 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-19617 
│                       │      ├ PublishedDate   : 2026-08-14T06:17:14.41Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T11:17:17.687Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-86469 
│                       │      ├ PkgID           : gir1.2-girepository-3.0@2.90.0-1 
│                       │      ├ PkgName         : gir1.2-girepository-3.0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/gir1.2-girepository-3.0@2.90.0-1?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : b13b4cf5ac20b257 
│                       │      ├ InstalledVersion: 2.90.0-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86469 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:87b2e3748b343462a9c860804893463ad7726b2af8987605f143a
│                       │      │                   87ad2198065 
│                       │      ├ Title           : glib2: TOCTOU Symlink Race in
│                       │      │                   `G_FILE_CREATE_REPLACE_DESTINATION` Fallback Path 
│                       │      ├ Description     : A flaw was found in GLib2. When g_file_replace() is used
│                       │      │                   with G_FILE_CREATE_REPLACE_DESTINATION and creating the
│                       │      │                   .goutputstream-XXXXXX temporary file fails, the library
│                       │      │                   unlinks the destination and recreates it without exclusive
│                       │      │                   creation or symlink protection. A local attacker who can
│                       │      │                   write to the destination directory can win that race and
│                       │      │                   redirect the write to another file. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86469 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2473839 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/glib/-/blob/main/gio/gl
│                       │      │                  │      ocalfileoutputstream.c 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/glib/-/work_items/4044 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-86469 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-86469 
│                       │      ├ PublishedDate   : 2026-09-07T16:17:30.713Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T22:18:57.87Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-86469 
│                       │      ├ PkgID           : gir1.2-glib-2.0@2.90.0-1 
│                       │      ├ PkgName         : gir1.2-glib-2.0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/gir1.2-glib-2.0@2.90.0-1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9a887a61a427a24e 
│                       │      ├ InstalledVersion: 2.90.0-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86469 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:94ee049c99ef89a22080fc8d6a4a35c03e334c708cd676ac9c10b
│                       │      │                   854316d0efb 
│                       │      ├ Title           : glib2: TOCTOU Symlink Race in
│                       │      │                   `G_FILE_CREATE_REPLACE_DESTINATION` Fallback Path 
│                       │      ├ Description     : A flaw was found in GLib2. When g_file_replace() is used
│                       │      │                   with G_FILE_CREATE_REPLACE_DESTINATION and creating the
│                       │      │                   .goutputstream-XXXXXX temporary file fails, the library
│                       │      │                   unlinks the destination and recreates it without exclusive
│                       │      │                   creation or symlink protection. A local attacker who can
│                       │      │                   write to the destination directory can win that race and
│                       │      │                   redirect the write to another file. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86469 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2473839 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/glib/-/blob/main/gio/gl
│                       │      │                  │      ocalfileoutputstream.c 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/glib/-/work_items/4044 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-86469 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-86469 
│                       │      ├ PublishedDate   : 2026-09-07T16:17:30.713Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T22:18:57.87Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2024-52949 
│                       │      ├ PkgID           : iptraf-ng@1:1.2.2-1 
│                       │      ├ PkgName         : iptraf-ng 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/iptraf-ng@1.2.2-1?arch=amd64&distro=ub
│                       │      │                  │       untu-26.10&epoch=1 
│                       │      │                  ╰ UID : f9d24607c16f1ac3 
│                       │      ├ InstalledVersion: 1:1.2.2-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2024-52949 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:a7632298b90257b698e52bac442b80d81b0bd1e24b78988193734
│                       │      │                   2008d3ad106 
│                       │      ├ Title           : iptraf-ng: buffer overflow via ifaces.c 
│                       │      ├ Description     : iptraf-ng 1.2.1 has a stack-based buffer overflow. In
│                       │      │                   src/ifaces.c, the strcpy function consistently fails to
│                       │      │                   control the size, and it is consequently possible to
│                       │      │                   overflow memory on the stack. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-120 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ cbl-mariner: 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.6 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2025:7064 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2024-52949 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2332702 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/show_bug.cgi?id=2332702 
│                       │      │                  ├ [4] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [5] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       24-52949 
│                       │      │                  ├ [6] : https://errata.almalinux.org/9/ALSA-2025-7064.html 
│                       │      │                  ├ [7] : https://errata.rockylinux.org/RLSA-2025:7064 
│                       │      │                  ├ [8] : https://github.com/iptraf-ng/iptraf-ng/releases/tag/v
│                       │      │                  │       1.2.1 
│                       │      │                  ├ [9] : https://linux.oracle.com/cve/CVE-2024-52949.html 
│                       │      │                  ├ [10]: https://linux.oracle.com/errata/ELSA-2025-7064.html 
│                       │      │                  ├ [11]: https://nvd.nist.gov/vuln/detail/CVE-2024-52949 
│                       │      │                  ├ [12]: https://www.cve.org/CVERecord?id=CVE-2024-52949 
│                       │      │                  ╰ [13]: https://www.gruppotim.it/it/footer/red-team.html 
│                       │      ├ PublishedDate   : 2024-12-16T22:15:06.863Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T08:07:55.18Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-10846 
│                       │      ├ PkgID           : ldnsutils@1.9.2-1ubuntu1 
│                       │      ├ PkgName         : ldnsutils 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/ldnsutils@1.9.2-1ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 15c9a115df6ba973 
│                       │      ├ InstalledVersion: 1.9.2-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-10846 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3a74684a4e97aaf862ae802390706f1055b008ecde3ead0e847bd
│                       │      │                   29ce26e23b2 
│                       │      ├ Title           : ldns: ldns: Off-path poisoning attacks due to insufficient
│                       │      │                   query-response matching 
│                       │      ├ Description     : NLnet Labs ldns 1.2.0 up to and including versions 1.9.0,
│                       │      │                   when used in applications as (stub) resolver over UDP, lacks
│                       │      │                    matching the query destination address and port with the
│                       │      │                   response source address and port. Furthermore not the query
│                       │      │                   ID, neither the question of the query is matched with that
│                       │      │                   of the response. This makes applications, that use ldns for
│                       │      │                   (stub) resolver functionality over UDP, vulnerable for
│                       │      │                   off-path poisoning attacks. The drill tool, which is shipped
│                       │      │                    with ldns, suffers from this vulnerability. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-346 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 3 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/06/10/2 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:49520 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:50108 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-10846 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2487437 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2487437 
│                       │      │                  ├ [6] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-10846 
│                       │      │                  ├ [8] : https://errata.almalinux.org/8/ALSA-2026-49520.html 
│                       │      │                  ├ [9] : https://errata.rockylinux.org/RLSA-2026:50108 
│                       │      │                  ├ [10]: https://linux.oracle.com/cve/CVE-2026-10846.html 
│                       │      │                  ├ [11]: https://linux.oracle.com/errata/ELSA-2026-50108-0.html 
│                       │      │                  ├ [12]: https://nvd.nist.gov/vuln/detail/CVE-2026-10846 
│                       │      │                  ├ [13]: https://ubuntu.com/security/notices/USN-8449-1 
│                       │      │                  ├ [14]: https://www.cve.org/CVERecord?id=CVE-2026-10846 
│                       │      │                  ╰ [15]: https://www.nlnetlabs.nl/downloads/ldns/CVE-2026-1084
│                       │      │                          6.txt 
│                       │      ├ PublishedDate   : 2026-06-10T07:16:24.443Z 
│                       │      ╰ LastModifiedDate: 2026-07-23T09:10:00.113Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2025-59529 
│                       │      ├ PkgID           : libavahi-client3@0.8-18ubuntu1.1 
│                       │      ├ PkgName         : libavahi-client3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libavahi-client3@0.8-18ubuntu1.1?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : f2fc1c742d7d5d88 
│                       │      ├ InstalledVersion: 0.8-18ubuntu1.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-59529 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:248f824f05cda56609c7992716a603943867155433cc9bfc9c2c1
│                       │      │                   35d9d80ec8c 
│                       │      ├ Title           : avahi: simple clients denial-of-service 
│                       │      ├ Description     : Avahi is a system which facilitates service discovery on a
│                       │      │                   local network via the mDNS/DNS-SD protocol suite. In
│                       │      │                   versions up to and including 0.9-rc5, the simple protocol
│                       │      │                   server ignores the documented client limit and accepts
│                       │      │                   unlimited connections, allowing for easy local DoS. Although
│                       │      │                    `CLIENTS_MAX` is defined, `server_work()` unconditionally
│                       │      │                   `accept()`s and `client_new()` always appends the new client
│                       │      │                    and increments `n_clients`. There is no check against the
│                       │      │                   limit. When client cannot be accepted as a result of maximal
│                       │      │                    socket number of avahi-daemon, it logs unconditionally
│                       │      │                   error per each connection. Unprivileged local users can
│                       │      │                   exhaust daemon memory and file descriptors, causing a denial
│                       │      │                    of service system-wide for mDNS/DNS-SD. Exhausting local
│                       │      │                   file descriptors causes increased system load caused by
│                       │      │                   logging errors of each of request. Overloading prevents
│                       │      │                   glibc calls using nss-mdns plugins to resolve `*.local.`
│                       │      │                   names and link-local addresses. As of time of publication,
│                       │      │                   no known patched versions are available, but a candidate fix
│                       │      │                    is available in pull request 808, and some workarounds are
│                       │      │                   available. Simple clients are offered for nss-mdns package
│                       │      │                   functionality. It is not possible to disable the unix socket
│                       │      │                    `/run/avahi-daemon/socket`, but resolution requests
│                       │      │                   received via DBus are not affected directly. Tools
│                       │      │                   avahi-resolve, avahi-resolve-address and
│                       │      │                   avahi-resolve-host-name are not affected, they use DBus
│                       │      │                   interface. It is possible to change permissions of unix
│                       │      │                   socket after avahi-daemon is started. But avahi-daemon does
│                       │      │                   not provide any configuration for it. Additional access
│                       │      │                   restrictions like SELinux can also prevent unwanted tools to
│                       │      │                    access the socket and keep resolution working for trusted
│                       │      │                   users. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-400 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2025/12/19/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2025-59529 
│                       │      │                  ├ [2]: https://github.com/avahi/avahi/pull/808 
│                       │      │                  ├ [3]: https://github.com/avahi/avahi/pull/975 
│                       │      │                  ├ [4]: https://github.com/avahi/avahi/security/advisories/GHS
│                       │      │                  │      A-73wf-3xmj-x82q 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2025-59529 
│                       │      │                  ├ [6]: https://www.cve.org/CVERecord?id=CVE-2025-59529 
│                       │      │                  ╰ [7]: https://zeropath.com/blog/avahi-simple-protocol-server
│                       │      │                         -dos-cve-2025-59529 
│                       │      ├ PublishedDate   : 2025-12-18T21:15:53.637Z 
│                       │      ╰ LastModifiedDate: 2026-10-23T20:17:19.563Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2025-59529 
│                       │      ├ PkgID           : libavahi-common-data@0.8-18ubuntu1.1 
│                       │      ├ PkgName         : libavahi-common-data 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libavahi-common-data@0.8-18ubuntu1.1?a
│                       │      │                  │       rch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : f43a0a4fd28b4c11 
│                       │      ├ InstalledVersion: 0.8-18ubuntu1.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-59529 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:060c88b6a3520c2e18cea243d4e9c943ba24c828e2c173674c472
│                       │      │                   852682ec37b 
│                       │      ├ Title           : avahi: simple clients denial-of-service 
│                       │      ├ Description     : Avahi is a system which facilitates service discovery on a
│                       │      │                   local network via the mDNS/DNS-SD protocol suite. In
│                       │      │                   versions up to and including 0.9-rc5, the simple protocol
│                       │      │                   server ignores the documented client limit and accepts
│                       │      │                   unlimited connections, allowing for easy local DoS. Although
│                       │      │                    `CLIENTS_MAX` is defined, `server_work()` unconditionally
│                       │      │                   `accept()`s and `client_new()` always appends the new client
│                       │      │                    and increments `n_clients`. There is no check against the
│                       │      │                   limit. When client cannot be accepted as a result of maximal
│                       │      │                    socket number of avahi-daemon, it logs unconditionally
│                       │      │                   error per each connection. Unprivileged local users can
│                       │      │                   exhaust daemon memory and file descriptors, causing a denial
│                       │      │                    of service system-wide for mDNS/DNS-SD. Exhausting local
│                       │      │                   file descriptors causes increased system load caused by
│                       │      │                   logging errors of each of request. Overloading prevents
│                       │      │                   glibc calls using nss-mdns plugins to resolve `*.local.`
│                       │      │                   names and link-local addresses. As of time of publication,
│                       │      │                   no known patched versions are available, but a candidate fix
│                       │      │                    is available in pull request 808, and some workarounds are
│                       │      │                   available. Simple clients are offered for nss-mdns package
│                       │      │                   functionality. It is not possible to disable the unix socket
│                       │      │                    `/run/avahi-daemon/socket`, but resolution requests
│                       │      │                   received via DBus are not affected directly. Tools
│                       │      │                   avahi-resolve, avahi-resolve-address and
│                       │      │                   avahi-resolve-host-name are not affected, they use DBus
│                       │      │                   interface. It is possible to change permissions of unix
│                       │      │                   socket after avahi-daemon is started. But avahi-daemon does
│                       │      │                   not provide any configuration for it. Additional access
│                       │      │                   restrictions like SELinux can also prevent unwanted tools to
│                       │      │                    access the socket and keep resolution working for trusted
│                       │      │                   users. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-400 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2025/12/19/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2025-59529 
│                       │      │                  ├ [2]: https://github.com/avahi/avahi/pull/808 
│                       │      │                  ├ [3]: https://github.com/avahi/avahi/pull/975 
│                       │      │                  ├ [4]: https://github.com/avahi/avahi/security/advisories/GHS
│                       │      │                  │      A-73wf-3xmj-x82q 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2025-59529 
│                       │      │                  ├ [6]: https://www.cve.org/CVERecord?id=CVE-2025-59529 
│                       │      │                  ╰ [7]: https://zeropath.com/blog/avahi-simple-protocol-server
│                       │      │                         -dos-cve-2025-59529 
│                       │      ├ PublishedDate   : 2025-12-18T21:15:53.637Z 
│                       │      ╰ LastModifiedDate: 2026-10-23T20:17:19.563Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2025-59529 
│                       │      ├ PkgID           : libavahi-common3@0.8-18ubuntu1.1 
│                       │      ├ PkgName         : libavahi-common3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libavahi-common3@0.8-18ubuntu1.1?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 73145b8badf0e858 
│                       │      ├ InstalledVersion: 0.8-18ubuntu1.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-59529 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:4ff909977d48a23b3d1f9dffc0807349ed2281d1ec130f69db101
│                       │      │                   59aa5652cd1 
│                       │      ├ Title           : avahi: simple clients denial-of-service 
│                       │      ├ Description     : Avahi is a system which facilitates service discovery on a
│                       │      │                   local network via the mDNS/DNS-SD protocol suite. In
│                       │      │                   versions up to and including 0.9-rc5, the simple protocol
│                       │      │                   server ignores the documented client limit and accepts
│                       │      │                   unlimited connections, allowing for easy local DoS. Although
│                       │      │                    `CLIENTS_MAX` is defined, `server_work()` unconditionally
│                       │      │                   `accept()`s and `client_new()` always appends the new client
│                       │      │                    and increments `n_clients`. There is no check against the
│                       │      │                   limit. When client cannot be accepted as a result of maximal
│                       │      │                    socket number of avahi-daemon, it logs unconditionally
│                       │      │                   error per each connection. Unprivileged local users can
│                       │      │                   exhaust daemon memory and file descriptors, causing a denial
│                       │      │                    of service system-wide for mDNS/DNS-SD. Exhausting local
│                       │      │                   file descriptors causes increased system load caused by
│                       │      │                   logging errors of each of request. Overloading prevents
│                       │      │                   glibc calls using nss-mdns plugins to resolve `*.local.`
│                       │      │                   names and link-local addresses. As of time of publication,
│                       │      │                   no known patched versions are available, but a candidate fix
│                       │      │                    is available in pull request 808, and some workarounds are
│                       │      │                   available. Simple clients are offered for nss-mdns package
│                       │      │                   functionality. It is not possible to disable the unix socket
│                       │      │                    `/run/avahi-daemon/socket`, but resolution requests
│                       │      │                   received via DBus are not affected directly. Tools
│                       │      │                   avahi-resolve, avahi-resolve-address and
│                       │      │                   avahi-resolve-host-name are not affected, they use DBus
│                       │      │                   interface. It is possible to change permissions of unix
│                       │      │                   socket after avahi-daemon is started. But avahi-daemon does
│                       │      │                   not provide any configuration for it. Additional access
│                       │      │                   restrictions like SELinux can also prevent unwanted tools to
│                       │      │                    access the socket and keep resolution working for trusted
│                       │      │                   users. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-400 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2025/12/19/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2025-59529 
│                       │      │                  ├ [2]: https://github.com/avahi/avahi/pull/808 
│                       │      │                  ├ [3]: https://github.com/avahi/avahi/pull/975 
│                       │      │                  ├ [4]: https://github.com/avahi/avahi/security/advisories/GHS
│                       │      │                  │      A-73wf-3xmj-x82q 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2025-59529 
│                       │      │                  ├ [6]: https://www.cve.org/CVERecord?id=CVE-2025-59529 
│                       │      │                  ╰ [7]: https://zeropath.com/blog/avahi-simple-protocol-server
│                       │      │                         -dos-cve-2025-59529 
│                       │      ├ PublishedDate   : 2025-12-18T21:15:53.637Z 
│                       │      ╰ LastModifiedDate: 2026-10-23T20:17:19.563Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc-bin@2.44-1ubuntu2.1 
│                       │      ├ PkgName         : libc-bin 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc-bin@2.44-1ubuntu2.1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : eeab38a80cd1a963 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:a76af7f0002118c4fead0184dd3c4641ca4ff7e2bbe875d909b3f
│                       │      │                   5b55780e73a 
│                       │      ├ Title           : glibc: glibc: Denial of Service via out-of-bounds read in
│                       │      │                   CP949 character conversion 
│                       │      ├ Description     : Converting crafted CP949 input to UTF-8 character encoding
│                       │      │                   and ignoring invalid characters, in the GNU C Library
│                       │      │                   version 2.1 or later may result in the converter reading
│                       │      │                   past the end of the input buffer, causing the calling
│                       │      │                   application to crash.
│                       │      │                   
│                       │      │                   When the CP949 decoder encounters an invalid input byte
│                       │      │                   sequence like '\xa2\xe8' it ends up advancing the pointer
│                       │      │                   tracking the read buffer position twice.  If //IGNORE is set
│                       │      │                    on the destination encoding and this sequence is at the end
│                       │      │                    of the input buffer, the decoder may then end up reading
│                       │      │                   past the bounds of the input buffer.  To exploit this, the
│                       │      │                   target iconv function needs to set //IGNORE on the
│                       │      │                   destination of the conversion and the input and encoding
│                       │      │                   needs to be attacker controlled. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-126 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121757 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-121757 
│                       │      │                  ├ [2]: https://sourceware.org/bugzilla/show_bug.cgi?id=35016 
│                       │      │                  ├ [3]: https://sourceware.org/git/?p=glibc.git;a=blob_plain;f
│                       │      │                  │      =advisories/GLIBC-SA-2026-0029 
│                       │      │                  ├ [4]: https://www.cve.org/CVERecord?id=CVE-2026-121757 
│                       │      │                  ╰ [5]: https://www.openwall.com/lists/oss-security/2026/11/17
│                       │      │                         /32 
│                       │      ├ PublishedDate   : 2026-11-17T23:17:45.723Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:22:17.953Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc-gconv-modules-extra@2.44-1ubuntu2.1 
│                       │      ├ PkgName         : libc-gconv-modules-extra 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc-gconv-modules-extra@2.44-1ubuntu2
│                       │      │                  │       .1?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3eb0f6445f842d2f 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:75a288a654d1fe6d41143c08624620a4eed924326798e1fda591d
│                       │      │                   425741595c2 
│                       │      ├ Title           : glibc: glibc: Denial of Service via out-of-bounds read in
│                       │      │                   CP949 character conversion 
│                       │      ├ Description     : Converting crafted CP949 input to UTF-8 character encoding
│                       │      │                   and ignoring invalid characters, in the GNU C Library
│                       │      │                   version 2.1 or later may result in the converter reading
│                       │      │                   past the end of the input buffer, causing the calling
│                       │      │                   application to crash.
│                       │      │                   
│                       │      │                   When the CP949 decoder encounters an invalid input byte
│                       │      │                   sequence like '\xa2\xe8' it ends up advancing the pointer
│                       │      │                   tracking the read buffer position twice.  If //IGNORE is set
│                       │      │                    on the destination encoding and this sequence is at the end
│                       │      │                    of the input buffer, the decoder may then end up reading
│                       │      │                   past the bounds of the input buffer.  To exploit this, the
│                       │      │                   target iconv function needs to set //IGNORE on the
│                       │      │                   destination of the conversion and the input and encoding
│                       │      │                   needs to be attacker controlled. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-126 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121757 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-121757 
│                       │      │                  ├ [2]: https://sourceware.org/bugzilla/show_bug.cgi?id=35016 
│                       │      │                  ├ [3]: https://sourceware.org/git/?p=glibc.git;a=blob_plain;f
│                       │      │                  │      =advisories/GLIBC-SA-2026-0029 
│                       │      │                  ├ [4]: https://www.cve.org/CVERecord?id=CVE-2026-121757 
│                       │      │                  ╰ [5]: https://www.openwall.com/lists/oss-security/2026/11/17
│                       │      │                         /32 
│                       │      ├ PublishedDate   : 2026-11-17T23:17:45.723Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:22:17.953Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : libc6@2.44-1ubuntu2.1 
│                       │      ├ PkgName         : libc6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libc6@2.44-1ubuntu2.1?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : ba80b5396e4b04d5 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0183860237135140178624e23b04203b3fc69aa5545e800fc0c0e
│                       │      │                   d75e4d576bf 
│                       │      ├ Title           : glibc: glibc: Denial of Service via out-of-bounds read in
│                       │      │                   CP949 character conversion 
│                       │      ├ Description     : Converting crafted CP949 input to UTF-8 character encoding
│                       │      │                   and ignoring invalid characters, in the GNU C Library
│                       │      │                   version 2.1 or later may result in the converter reading
│                       │      │                   past the end of the input buffer, causing the calling
│                       │      │                   application to crash.
│                       │      │                   
│                       │      │                   When the CP949 decoder encounters an invalid input byte
│                       │      │                   sequence like '\xa2\xe8' it ends up advancing the pointer
│                       │      │                   tracking the read buffer position twice.  If //IGNORE is set
│                       │      │                    on the destination encoding and this sequence is at the end
│                       │      │                    of the input buffer, the decoder may then end up reading
│                       │      │                   past the bounds of the input buffer.  To exploit this, the
│                       │      │                   target iconv function needs to set //IGNORE on the
│                       │      │                   destination of the conversion and the input and encoding
│                       │      │                   needs to be attacker controlled. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-126 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121757 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-121757 
│                       │      │                  ├ [2]: https://sourceware.org/bugzilla/show_bug.cgi?id=35016 
│                       │      │                  ├ [3]: https://sourceware.org/git/?p=glibc.git;a=blob_plain;f
│                       │      │                  │      =advisories/GLIBC-SA-2026-0029 
│                       │      │                  ├ [4]: https://www.cve.org/CVERecord?id=CVE-2026-121757 
│                       │      │                  ╰ [5]: https://www.openwall.com/lists/oss-security/2026/11/17
│                       │      │                         /32 
│                       │      ├ PublishedDate   : 2026-11-17T23:17:45.723Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:22:17.953Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2017-7475 
│                       │      ├ PkgID           : libcairo-gobject2@1.18.4-3 
│                       │      ├ PkgName         : libcairo-gobject2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libcairo-gobject2@1.18.4-3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8c2e784e44c8bde6 
│                       │      ├ InstalledVersion: 1.18.4-3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2017-7475 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3a2c7c7f9ef593d2d4eef5f3348e732667a6678f90558b26eeec2
│                       │      │                   fc12d7c71ea 
│                       │      ├ Title           : cairo: NULL pointer dereference with a crafted font file 
│                       │      ├ Description     : Cairo version 1.15.4 is vulnerable to a NULL pointer
│                       │      │                   dereference related to the FT_Load_Glyph and FT_Render_Glyph
│                       │      │                    resulting in an application crash. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ ghsa            : 2 
│                       │      │                  ├ nvd             : 2 
│                       │      │                  ├ redhat          : 1 
│                       │      │                  ├ ruby-advisory-db: 2 
│                       │      │                  ╰ ubuntu          : 1 
│                       │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ├ nvd    ╭ V2Vector: AV:N/AC:M/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 4.3 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.3 
│                       │      ├ References       ╭ [0]: http://seclists.org/oss-sec/2017/q2/151 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2017-7475 
│                       │      │                  ├ [2]: https://bugs.freedesktop.org/show_bug.cgi?id=100763 
│                       │      │                  ├ [3]: https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2017-7
│                       │      │                  │      475 
│                       │      │                  ├ [4]: https://github.com/rcairo/rcairo 
│                       │      │                  ├ [5]: https://github.com/rubysec/ruby-advisory-db/blob/maste
│                       │      │                  │      r/gems/cairo/CVE-2017-7475.yml 
│                       │      │                  ├ [6]: https://lists.apache.org/thread.html/rf9fa47ab66495c78
│                       │      │                  │      bb4120b0754dd9531ca2ff0430f6685ac9b07772@%3Cdev.mina.a
│                       │      │                  │      pache.org%3E 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2017-7475 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2017-7475 
│                       │      ├ PublishedDate   : 2017-05-19T20:29:00.207Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T01:24:25.357Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2018-18064 
│                       │      ├ PkgID           : libcairo-gobject2@1.18.4-3 
│                       │      ├ PkgName         : libcairo-gobject2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libcairo-gobject2@1.18.4-3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8c2e784e44c8bde6 
│                       │      ├ InstalledVersion: 1.18.4-3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2018-18064 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3ce216880c686f7357d075be54b5628af16eec7a77ca7dadf30be
│                       │      │                   8a6a54685d7 
│                       │      ├ Title           : cairo: Stack-based buffer overflow via parsing of crafted
│                       │      │                   WebKitGTK+ document 
│                       │      ├ Description     : cairo through 1.15.14 has an out-of-bounds stack-memory
│                       │      │                   write during processing of a crafted document by WebKitGTK+
│                       │      │                   because of the interaction between
│                       │      │                   cairo-rectangular-scan-converter.c (the generate and
│                       │      │                   render_rows functions) and cairo-image-compositor.c (the
│                       │      │                   _cairo_image_spans_and_zero function). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ julia : 2 
│                       │      │                  ├ nvd   : 2 
│                       │      │                  ├ photon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ├ nvd    ╭ V2Vector: AV:N/AC:M/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 4.3 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.0/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 6.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2018-18064 
│                       │      │                  ├ [1]: https://gitlab.freedesktop.org/cairo/cairo/issues/341 
│                       │      │                  ├ [2]: https://lists.apache.org/thread.html/rf9fa47ab66495c78
│                       │      │                  │      bb4120b0754dd9531ca2ff0430f6685ac9b07772@%3Cdev.mina.a
│                       │      │                  │      pache.org%3E 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2018-18064 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2018-18064 
│                       │      ├ PublishedDate   : 2018-10-08T18:29:00.27Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T01:46:43.463Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2017-7475 
│                       │      ├ PkgID           : libcairo2@1.18.4-3 
│                       │      ├ PkgName         : libcairo2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libcairo2@1.18.4-3?arch=amd64&distro=u
│                       │      │                  │       buntu-26.10 
│                       │      │                  ╰ UID : 91be0b3c9a0c650 
│                       │      ├ InstalledVersion: 1.18.4-3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2017-7475 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f060b555c8b1e3e1dd952bca723930e5931de64cc0d1db652ac6e
│                       │      │                   c846d705e98 
│                       │      ├ Title           : cairo: NULL pointer dereference with a crafted font file 
│                       │      ├ Description     : Cairo version 1.15.4 is vulnerable to a NULL pointer
│                       │      │                   dereference related to the FT_Load_Glyph and FT_Render_Glyph
│                       │      │                    resulting in an application crash. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ ghsa            : 2 
│                       │      │                  ├ nvd             : 2 
│                       │      │                  ├ redhat          : 1 
│                       │      │                  ├ ruby-advisory-db: 2 
│                       │      │                  ╰ ubuntu          : 1 
│                       │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ├ nvd    ╭ V2Vector: AV:N/AC:M/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 4.3 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.3 
│                       │      ├ References       ╭ [0]: http://seclists.org/oss-sec/2017/q2/151 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2017-7475 
│                       │      │                  ├ [2]: https://bugs.freedesktop.org/show_bug.cgi?id=100763 
│                       │      │                  ├ [3]: https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2017-7
│                       │      │                  │      475 
│                       │      │                  ├ [4]: https://github.com/rcairo/rcairo 
│                       │      │                  ├ [5]: https://github.com/rubysec/ruby-advisory-db/blob/maste
│                       │      │                  │      r/gems/cairo/CVE-2017-7475.yml 
│                       │      │                  ├ [6]: https://lists.apache.org/thread.html/rf9fa47ab66495c78
│                       │      │                  │      bb4120b0754dd9531ca2ff0430f6685ac9b07772@%3Cdev.mina.a
│                       │      │                  │      pache.org%3E 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2017-7475 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2017-7475 
│                       │      ├ PublishedDate   : 2017-05-19T20:29:00.207Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T01:24:25.357Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2018-18064 
│                       │      ├ PkgID           : libcairo2@1.18.4-3 
│                       │      ├ PkgName         : libcairo2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libcairo2@1.18.4-3?arch=amd64&distro=u
│                       │      │                  │       buntu-26.10 
│                       │      │                  ╰ UID : 91be0b3c9a0c650 
│                       │      ├ InstalledVersion: 1.18.4-3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2018-18064 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:ac2eb79c1311b9ad2f123bde38cbdad4c46f6b5875eb9bfaef06c
│                       │      │                   e270cd200e1 
│                       │      ├ Title           : cairo: Stack-based buffer overflow via parsing of crafted
│                       │      │                   WebKitGTK+ document 
│                       │      ├ Description     : cairo through 1.15.14 has an out-of-bounds stack-memory
│                       │      │                   write during processing of a crafted document by WebKitGTK+
│                       │      │                   because of the interaction between
│                       │      │                   cairo-rectangular-scan-converter.c (the generate and
│                       │      │                   render_rows functions) and cairo-image-compositor.c (the
│                       │      │                   _cairo_image_spans_and_zero function). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ julia : 2 
│                       │      │                  ├ nvd   : 2 
│                       │      │                  ├ photon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ├ nvd    ╭ V2Vector: AV:N/AC:M/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 4.3 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.0/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 6.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2018-18064 
│                       │      │                  ├ [1]: https://gitlab.freedesktop.org/cairo/cairo/issues/341 
│                       │      │                  ├ [2]: https://lists.apache.org/thread.html/rf9fa47ab66495c78
│                       │      │                  │      bb4120b0754dd9531ca2ff0430f6685ac9b07772@%3Cdev.mina.a
│                       │      │                  │      pache.org%3E 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2018-18064 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2018-18064 
│                       │      ├ PublishedDate   : 2018-10-08T18:29:00.27Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T01:46:43.463Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-19617 
│                       │      ├ PkgID           : libdevmapper1.02.1@2:1.02.205-2ubuntu4 
│                       │      ├ PkgName         : libdevmapper1.02.1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libdevmapper1.02.1@1.02.205-2ubuntu4?a
│                       │      │                  │       rch=amd64&distro=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : f18af85520bf365a 
│                       │      ├ InstalledVersion: 2:1.02.205-2ubuntu4 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-19617 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:51502053ef865d2bb4f6fe72f067cef9a1c6645692d60185d09b8
│                       │      │                   08155688344 
│                       │      ├ Title           : libdm: lvm2: libdm: Denial of Service via uncontrolled
│                       │      │                   recursion in config parser 
│                       │      ├ Description     : A flaw was found in libdm. A local attacker could craft a
│                       │      │                   malicious Logical Volume Manager (LVM) metadata
│                       │      │                   configuration with deeply nested structures. This could lead
│                       │      │                    to uncontrolled recursion in the libdm configuration file
│                       │      │                   parser, exhausting the stack and causing any LVM command
│                       │      │                   reading the metadata to crash. This vulnerability results in
│                       │      │                    a Denial of Service (DoS) for affected systems. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/errata/RHSA-2026:73989 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-19617 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2514626 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-19617 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-19617 
│                       │      ├ PublishedDate   : 2026-08-14T06:17:14.41Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T11:17:17.687Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2025-66382 
│                       │      ├ PkgID           : libexpat1@2.8.3-1ubuntu1 
│                       │      ├ PkgName         : libexpat1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libexpat1@2.8.3-1ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : cb64dfb59d8b8def 
│                       │      ├ InstalledVersion: 2.8.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-66382 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1c7da3b8a59e1bb71cc67859307082ae6c5a6caaf022c70168beb
│                       │      │                   202f26bda19 
│                       │      ├ Title           : libexpat: libexpat: Denial of service via crafted file
│                       │      │                   processing 
│                       │      ├ Description     : In libexpat through 2.7.3, a crafted file with an
│                       │      │                   approximate size of 2 MiB can lead to dozens of seconds of
│                       │      │                   processing time. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-407 
│                       │      ├ VendorSeverity   ╭ azure : 1 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ nvd   : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2025/12/02/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2025-66382 
│                       │      │                  ├ [2]: https://cert-portal.siemens.com/productcert/html/ssa-0
│                       │      │                  │      82556.html 
│                       │      │                  ├ [3]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                       │      │                  │      53495.html 
│                       │      │                  ├ [4]: https://github.com/libexpat/libexpat/issues/1076 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2025-66382 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2025-66382 
│                       │      ├ PublishedDate   : 2025-11-28T07:15:57.9Z 
│                       │      ╰ LastModifiedDate: 2026-10-19T13:10:00.11Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-16768 
│                       │      ├ PkgID           : libgdk-pixbuf-2.0-0@2.44.8+dfsg-1 
│                       │      ├ PkgName         : libgdk-pixbuf-2.0-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgdk-pixbuf-2.0-0@2.44.8%2Bdfsg-1?ar
│                       │      │                  │       ch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 1543ed2d6550815d 
│                       │      ├ InstalledVersion: 2.44.8+dfsg-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16768 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:714afbf0838dfeb51f359ce25d5bded7ab1d28b8a5501a3cd730d
│                       │      │                   a264979e86d 
│                       │      ├ Title           : gdk-pixbuf: out-of-bounds read in ICO parser 
│                       │      ├ Description     : A flaw was found in gdk-pixbuf. When parsing a specially
│                       │      │                   crafted ICO file with pixel values that exceed the defined
│                       │      │                   palette range, an out-of-bounds read can occur due to
│                       │      │                   improper bounds checking against the actual palette size.
│                       │      │                   This vulnerability causes heap bytes to be interpreted as
│                       │      │                   valid palette indices and rendered as RGB pixel values in
│                       │      │                   the output image, allowing an attacker to extract heap
│                       │      │                   content via the generated output, such as a thumbnail. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16768 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2506437 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/gdk-pixbuf/-/issues/302 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-16768 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-16768 
│                       │      ├ PublishedDate   : 2026-07-23T17:16:28.037Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T11:17:15.36Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-16768 
│                       │      ├ PkgID           : libgdk-pixbuf2.0-common@2.44.8+dfsg-1 
│                       │      ├ PkgName         : libgdk-pixbuf2.0-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgdk-pixbuf2.0-common@2.44.8%2Bdfsg-
│                       │      │                  │       1?arch=all&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 95598315a6334788 
│                       │      ├ InstalledVersion: 2.44.8+dfsg-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-16768 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e7aaa0b8a64bb38cb5a284365c2caa6dc71e4bee1e24d604e367a
│                       │      │                   f93a3be1431 
│                       │      ├ Title           : gdk-pixbuf: out-of-bounds read in ICO parser 
│                       │      ├ Description     : A flaw was found in gdk-pixbuf. When parsing a specially
│                       │      │                   crafted ICO file with pixel values that exceed the defined
│                       │      │                   palette range, an out-of-bounds read can occur due to
│                       │      │                   improper bounds checking against the actual palette size.
│                       │      │                   This vulnerability causes heap bytes to be interpreted as
│                       │      │                   valid palette indices and rendered as RGB pixel values in
│                       │      │                   the output image, allowing an attacker to extract heap
│                       │      │                   content via the generated output, such as a thumbnail. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-16768 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2506437 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/gdk-pixbuf/-/issues/302 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-16768 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-16768 
│                       │      ├ PublishedDate   : 2026-07-23T17:16:28.037Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T11:17:15.36Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-86469 
│                       │      ├ PkgID           : libgirepository-2.0-0@2.90.0-1 
│                       │      ├ PkgName         : libgirepository-2.0-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgirepository-2.0-0@2.90.0-1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 4cea2f0cae409d74 
│                       │      ├ InstalledVersion: 2.90.0-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86469 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2cb1863c74f07139a85756582be915135cb42a9c9bd5e54a7638b
│                       │      │                   2bdfb52f3ee 
│                       │      ├ Title           : glib2: TOCTOU Symlink Race in
│                       │      │                   `G_FILE_CREATE_REPLACE_DESTINATION` Fallback Path 
│                       │      ├ Description     : A flaw was found in GLib2. When g_file_replace() is used
│                       │      │                   with G_FILE_CREATE_REPLACE_DESTINATION and creating the
│                       │      │                   .goutputstream-XXXXXX temporary file fails, the library
│                       │      │                   unlinks the destination and recreates it without exclusive
│                       │      │                   creation or symlink protection. A local attacker who can
│                       │      │                   write to the destination directory can win that race and
│                       │      │                   redirect the write to another file. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86469 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2473839 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/glib/-/blob/main/gio/gl
│                       │      │                  │      ocalfileoutputstream.c 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/glib/-/work_items/4044 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-86469 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-86469 
│                       │      ├ PublishedDate   : 2026-09-07T16:17:30.713Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T22:18:57.87Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-86469 
│                       │      ├ PkgID           : libglib2.0-0t64@2.90.0-1 
│                       │      ├ PkgName         : libglib2.0-0t64 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libglib2.0-0t64@2.90.0-1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : f8813fbb5ca11c44 
│                       │      ├ InstalledVersion: 2.90.0-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86469 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:7639fa8603ce731ce5046fff43491b57d5017074f2b3938b44acb
│                       │      │                   12484a4d17e 
│                       │      ├ Title           : glib2: TOCTOU Symlink Race in
│                       │      │                   `G_FILE_CREATE_REPLACE_DESTINATION` Fallback Path 
│                       │      ├ Description     : A flaw was found in GLib2. When g_file_replace() is used
│                       │      │                   with G_FILE_CREATE_REPLACE_DESTINATION and creating the
│                       │      │                   .goutputstream-XXXXXX temporary file fails, the library
│                       │      │                   unlinks the destination and recreates it without exclusive
│                       │      │                   creation or symlink protection. A local attacker who can
│                       │      │                   write to the destination directory can win that race and
│                       │      │                   redirect the write to another file. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86469 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2473839 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/glib/-/blob/main/gio/gl
│                       │      │                  │      ocalfileoutputstream.c 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/glib/-/work_items/4044 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-86469 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-86469 
│                       │      ├ PublishedDate   : 2026-09-07T16:17:30.713Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T22:18:57.87Z 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-86469 
│                       │      ├ PkgID           : libglib2.0-data@2.90.0-1 
│                       │      ├ PkgName         : libglib2.0-data 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libglib2.0-data@2.90.0-1?arch=all&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : c425591b00626777 
│                       │      ├ InstalledVersion: 2.90.0-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-86469 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:12c5d51d1aca866101082292e689a93bc86dde9d1dc1b0bc1f1a6
│                       │      │                   12514e7a9c4 
│                       │      ├ Title           : glib2: TOCTOU Symlink Race in
│                       │      │                   `G_FILE_CREATE_REPLACE_DESTINATION` Fallback Path 
│                       │      ├ Description     : A flaw was found in GLib2. When g_file_replace() is used
│                       │      │                   with G_FILE_CREATE_REPLACE_DESTINATION and creating the
│                       │      │                   .goutputstream-XXXXXX temporary file fails, the library
│                       │      │                   unlinks the destination and recreates it without exclusive
│                       │      │                   creation or symlink protection. A local attacker who can
│                       │      │                   write to the destination directory can win that race and
│                       │      │                   redirect the write to another file. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-86469 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2473839 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/glib/-/blob/main/gio/gl
│                       │      │                  │      ocalfileoutputstream.c 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/glib/-/work_items/4044 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-86469 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-86469 
│                       │      ├ PublishedDate   : 2026-09-07T16:17:30.713Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T22:18:57.87Z 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-67693 
│                       │      ├ PkgID           : libgnutls30t64@3.8.13-1ubuntu1 
│                       │      ├ PkgName         : libgnutls30t64 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgnutls30t64@3.8.13-1ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a66e011295ed78c5 
│                       │      ├ InstalledVersion: 3.8.13-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-67693 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3689acb6175d73f19c7dbdfabef9e1a217916fed079337314640c
│                       │      │                   7ad51614af9 
│                       │      ├ Title           : gnutls: gnutls: Information disclosure via contradictory Key
│                       │      │                    Usage and Extended Key Usage extensions 
│                       │      ├ Description     : GnuTLS v3.8.13 does not reject end-entity X.509 certificates
│                       │      │                    that contain a contradictory combination of Key Usage (KU)
│                       │      │                   and Extended Key Usage (EKU). NOTE: the Supplier does not
│                       │      │                   consider this an actionable security vulnerability because
│                       │      │                   of its "threat model doesn't consider attacks only possible
│                       │      │                   by modifying anything within the trust boundary (private
│                       │      │                   keys, trusted certificate authorities and their issued
│                       │      │                   certificates including intermediate CAs, etc.)" policy. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-367 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ References       ╭ [0]: http://gnutls.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-67693 
│                       │      │                  ├ [2]: https://gist.github.com/lkloliver/6fbfc191bc6163942c80
│                       │      │                  │      17551ac3f238 
│                       │      │                  ├ [3]: https://github.com/lkloliver/poc/tree/main/CVE-2026-67
│                       │      │                  │      693 
│                       │      │                  ├ [4]: https://gitlab.com/gnutls/gnutls/-/blob/3.8.13/lib/x50
│                       │      │                  │      9/verify.c#L1119-1178 
│                       │      │                  ├ [5]: https://gitlab.com/gnutls/gnutls/-/blob/e2169a87c7fb91
│                       │      │                  │      935c2845088204b102baed4c5f/SECURITY.md 
│                       │      │                  ├ [6]: https://gitlab.com/gnutls/gnutls/-/work_items/1642 
│                       │      │                  ├ [7]: https://gitlab.com/gnutls/gnutls/-/work_items/1965 
│                       │      │                  ├ [8]: https://nvd.nist.gov/vuln/detail/CVE-2026-67693 
│                       │      │                  ╰ [9]: https://www.cve.org/CVERecord?id=CVE-2026-67693 
│                       │      ├ PublishedDate   : 2026-10-08T19:18:41.28Z 
│                       │      ╰ LastModifiedDate: 2026-11-04T05:19:00.233Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-88647 
│                       │      ├ PkgID           : libgnutls30t64@3.8.13-1ubuntu1 
│                       │      ├ PkgName         : libgnutls30t64 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgnutls30t64@3.8.13-1ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a66e011295ed78c5 
│                       │      ├ InstalledVersion: 3.8.13-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88647 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:530f7737ad6fae86a64b2dd8ae9e0822e2715cad602960e129990
│                       │      │                   75f6409ec31 
│                       │      ├ Title           : gnutls: gnutls: Information disclosure via hostname
│                       │      │                   verification bypass 
│                       │      ├ Description     : GnuTLS v3.8.13 can perhaps unexpectedly trust a certificate
│                       │      │                   on the basis of Common Name when Subject Alternative Name
│                       │      │                   has an SRV otherName (1.3.6.1.5.5.7.8.7) whose value is an
│                       │      │                   OCTET STRING. NOTE: the Supplier does not consider this an
│                       │      │                   actionable security vulnerability because of its "threat
│                       │      │                   model doesn't consider attacks only possible by modifying
│                       │      │                   anything within the trust boundary (private keys, trusted
│                       │      │                   certificate authorities and their issued certificates
│                       │      │                   including intermediate CAs, etc.)" policy. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-297 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88647 
│                       │      │                  ├ [1]: https://gist.github.com/lkloliver/f98ec3de1a871fdfc02b
│                       │      │                  │      70b8b9ba7642 
│                       │      │                  ├ [2]: https://github.com/lkloliver/poc/tree/main/CVE-2026-88
│                       │      │                  │      647 
│                       │      │                  ├ [3]: https://gitlab.com/gnutls/gnutls/-/blob/e2169a87c7fb91
│                       │      │                  │      935c2845088204b102baed4c5f/SECURITY.md 
│                       │      │                  ├ [4]: https://gitlab.com/gnutls/gnutls/-/issues/1802 
│                       │      │                  ├ [5]: https://gitlab.com/gnutls/gnutls/-/work_items/1965 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-88647 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-88647 
│                       │      ├ PublishedDate   : 2026-10-08T17:17:17.783Z 
│                       │      ╰ LastModifiedDate: 2026-11-04T05:19:04.98Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-88648 
│                       │      ├ PkgID           : libgnutls30t64@3.8.13-1ubuntu1 
│                       │      ├ PkgName         : libgnutls30t64 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgnutls30t64@3.8.13-1ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a66e011295ed78c5 
│                       │      ├ InstalledVersion: 3.8.13-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88648 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:fbeb6f1d81efd5766cb073f225265c9d46e9e7e9eb840a59e847a
│                       │      │                   e3cd9f5fb66 
│                       │      ├ Title           : gnutls: gnutls: Cross-domain certificate restriction bypass
│                       │      │                   via incomplete X.509 validation 
│                       │      ├ Description     : In GnuTLS v3.8.13, an excluded msUPN/SRV otherName is never
│                       │      │                   checked. NOTE: the Supplier does not consider this an
│                       │      │                   actionable security vulnerability because of its "threat
│                       │      │                   model doesn't consider attacks only possible by modifying
│                       │      │                   anything within the trust boundary (private keys, trusted
│                       │      │                   certificate authorities and their issued certificates
│                       │      │                   including intermediate CAs, etc.)" policy. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-295 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88648 
│                       │      │                  ├ [1]: https://gist.github.com/lkloliver/1f2a97cb8d0b31aa27b6
│                       │      │                  │      bd0354358d7d 
│                       │      │                  ├ [2]: https://github.com/lkloliver/poc/tree/main/CVE-2026-88
│                       │      │                  │      648 
│                       │      │                  ├ [3]: https://gitlab.com/gnutls/gnutls/-/blob/e2169a87c7fb91
│                       │      │                  │      935c2845088204b102baed4c5f/SECURITY.md 
│                       │      │                  ├ [4]: https://gitlab.com/gnutls/gnutls/-/work_items/1965 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-88648 
│                       │      │                  ├ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88648 
│                       │      │                  ├ [7]: https://www.rfc-editor.org/rfc/rfc5280#section-4.2.1.10 
│                       │      │                  ╰ [8]: https://www.rfc-editor.org/rfc/rfc5280#section-6.1.4 
│                       │      ├ PublishedDate   : 2026-10-08T19:20:52.703Z 
│                       │      ╰ LastModifiedDate: 2026-11-04T05:19:05.203Z 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-95184 
│                       │      ├ PkgID           : libgnutls30t64@3.8.13-1ubuntu1 
│                       │      ├ PkgName         : libgnutls30t64 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgnutls30t64@3.8.13-1ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a66e011295ed78c5 
│                       │      ├ InstalledVersion: 3.8.13-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95184 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:4364ec2e8798e2323573b5945adf95eb65406886d2b47341e820e
│                       │      │                   6104da0701f 
│                       │      ├ Title           : gnutls: gnutls: legitimate user certificates incorrectly
│                       │      │                   rejected causing denial of service 
│                       │      ├ Description     : GnuTLS v3.8.13 does not properly enforce name constraints,
│                       │      │                   as demonstrated by a permitted subtree violation for "EE
│                       │      │                   O=Evil accepted although outside permitted O=Good." NOTE:
│                       │      │                   the Supplier does not consider this an actionable security
│                       │      │                   vulnerability because of its "threat model doesn't consider
│                       │      │                   attacks only possible by modifying anything within the trust
│                       │      │                    boundary (private keys, trusted certificate authorities and
│                       │      │                    their issued certificates including intermediate CAs,
│                       │      │                   etc.)" policy. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-400 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0]: http://gnutls.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-95184 
│                       │      │                  ├ [2]: https://evil.com 
│                       │      │                  ├ [3]: https://gist.github.com/lkloliver/0c8b47fa75a0958fa885
│                       │      │                  │      87665b82ae15 
│                       │      │                  ├ [4]: https://github.com/lkloliver/poc/tree/main/CVE-2026-95
│                       │      │                  │      184 
│                       │      │                  ├ [5]: https://gitlab.com/gnutls/gnutls/-/blob/e2169a87c7fb91
│                       │      │                  │      935c2845088204b102baed4c5f/SECURITY.md 
│                       │      │                  ├ [6]: https://gitlab.com/gnutls/gnutls/-/work_items/1965 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2026-95184 
│                       │      │                  ├ [8]: https://www.cve.org/CVERecord?id=CVE-2026-95184 
│                       │      │                  ╰ [9]: https://www.gnutls.org 
│                       │      ├ PublishedDate   : 2026-10-08T18:18:33.24Z 
│                       │      ╰ LastModifiedDate: 2026-11-04T05:19:05.8Z 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-95210 
│                       │      ├ PkgID           : libgnutls30t64@3.8.13-1ubuntu1 
│                       │      ├ PkgName         : libgnutls30t64 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libgnutls30t64@3.8.13-1ubuntu1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : a66e011295ed78c5 
│                       │      ├ InstalledVersion: 3.8.13-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95210 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:409c92a6e9066dc61e9c271497a5c2916a203eb0a49d2a09daf06
│                       │      │                   795fb879a2f 
│                       │      ├ Title           : gnutls: gnutls: certificates with invalid extensions
│                       │      │                   incorrectly accepted 
│                       │      ├ Description     : GnuTLS v3.8.13 does not reject a critical keyUsage extension
│                       │      │                    when it cannot be processed, such as when extnValue is an
│                       │      │                   ASN.1 NULL (05 00) instead of a BIT STRING. NOTE: the
│                       │      │                   Supplier does not consider this an actionable security
│                       │      │                   vulnerability because of its "threat model doesn't consider
│                       │      │                   attacks only possible by modifying anything within the trust
│                       │      │                    boundary (private keys, trusted certificate authorities and
│                       │      │                    their issued certificates including intermediate CAs,
│                       │      │                   etc.)" policy. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-295 
│                       │      ├ VendorSeverity   ╭ azure : 1 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ References       ╭ [0]: http://gnutls.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-95210 
│                       │      │                  ├ [2]: https://gist.github.com/lkloliver/4aad23689202720c4068
│                       │      │                  │      f43b3c6069c7 
│                       │      │                  ├ [3]: https://github.com/lkloliver/poc/tree/main/CVE-2026-95
│                       │      │                  │      210 
│                       │      │                  ├ [4]: https://gitlab.com/gnutls/gnutls/-/blob/e2169a87c7fb91
│                       │      │                  │      935c2845088204b102baed4c5f/SECURITY.md 
│                       │      │                  ├ [5]: https://gitlab.com/gnutls/gnutls/-/work_items/1965 
│                       │      │                  ├ [6]: https://nvd.nist.gov/vuln/detail/CVE-2026-95210 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-95210 
│                       │      ├ PublishedDate   : 2026-10-08T18:18:33.37Z 
│                       │      ╰ LastModifiedDate: 2026-11-04T05:19:06.733Z 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-10846 
│                       │      ├ PkgID           : libldns3t64@1.9.2-1ubuntu1 
│                       │      ├ PkgName         : libldns3t64 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libldns3t64@1.9.2-1ubuntu1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 3d1a95b7805a7464 
│                       │      ├ InstalledVersion: 1.9.2-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-10846 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:25b6f827ae59a486c5278df8de8e01b1af6f79e6f8f04636755fe
│                       │      │                   9570960bec0 
│                       │      ├ Title           : ldns: ldns: Off-path poisoning attacks due to insufficient
│                       │      │                   query-response matching 
│                       │      ├ Description     : NLnet Labs ldns 1.2.0 up to and including versions 1.9.0,
│                       │      │                   when used in applications as (stub) resolver over UDP, lacks
│                       │      │                    matching the query destination address and port with the
│                       │      │                   response source address and port. Furthermore not the query
│                       │      │                   ID, neither the question of the query is matched with that
│                       │      │                   of the response. This makes applications, that use ldns for
│                       │      │                   (stub) resolver functionality over UDP, vulnerable for
│                       │      │                   off-path poisoning attacks. The drill tool, which is shipped
│                       │      │                    with ldns, suffers from this vulnerability. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-346 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 3 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : http://www.openwall.com/lists/oss-security/2026/06/10/2 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:49520 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:50108 
│                       │      │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-10846 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2487437 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/show_bug.cgi?id=2487437 
│                       │      │                  ├ [6] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [7] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-10846 
│                       │      │                  ├ [8] : https://errata.almalinux.org/8/ALSA-2026-49520.html 
│                       │      │                  ├ [9] : https://errata.rockylinux.org/RLSA-2026:50108 
│                       │      │                  ├ [10]: https://linux.oracle.com/cve/CVE-2026-10846.html 
│                       │      │                  ├ [11]: https://linux.oracle.com/errata/ELSA-2026-50108-0.html 
│                       │      │                  ├ [12]: https://nvd.nist.gov/vuln/detail/CVE-2026-10846 
│                       │      │                  ├ [13]: https://ubuntu.com/security/notices/USN-8449-1 
│                       │      │                  ├ [14]: https://www.cve.org/CVERecord?id=CVE-2026-10846 
│                       │      │                  ╰ [15]: https://www.nlnetlabs.nl/downloads/ldns/CVE-2026-1084
│                       │      │                          6.txt 
│                       │      ├ PublishedDate   : 2026-06-10T07:16:24.443Z 
│                       │      ╰ LastModifiedDate: 2026-07-23T09:10:00.113Z 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libnss-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libnss-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libnss-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 7a0e5db58da53a99 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3f8b8edd5ca1b338bbff7d5eefcfe41d8eb5ebf6197a5558b3576
│                       │      │                   1c5a8c5afe0 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libnss-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libnss-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libnss-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 7a0e5db58da53a99 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:96cf8190e31995ae8493e28bb3cd0dab99cf94799e1e569f1d6ab
│                       │      │                   abae0028797 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libpam-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libpam-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpam-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 5cef2cc89caf6954 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2b9092e45d10978f4c5fddcad97ca8ccc7a3b70f94797cf645102
│                       │      │                   91e46c0c570 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libpam-systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : libpam-systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpam-systemd@261.3-0ubuntu3?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 5cef2cc89caf6954 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2821f6491c0252806572f3d5db92fc918c2c5f8c2aa6adb32d786
│                       │      │                   197c348f83f 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-15534 
│                       │      ├ PkgID           : libperl5.42@5.42.3-1ubuntu0.1 
│                       │      ├ PkgName         : libperl5.42 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libperl5.42@5.42.3-1ubuntu0.1?arch=amd
│                       │      │                  │       64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 69023d10abe1744e 
│                       │      ├ InstalledVersion: 5.42.3-1ubuntu0.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-15534 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:785da381a8bd93ef415ae03609da9256169e75ecf474757b02df8
│                       │      │                   98419503e92 
│                       │      ├ Title           : perl: Perl: Arbitrary code execution via out-of-bounds
│                       │      │                   memory access in regular expression engine. 
│                       │      ├ Description     : Perl versions through 5.45.1 have out-of-bounds heap reads
│                       │      │                   and writes during regular expression matching via an
│                       │      │                   undersized superlinear cache in S_regmatch.
│                       │      │                   
│                       │      │                   The regex engine's superlinear cache holds one bit per
│                       │      │                   subject position for each participating WHILEM node, so the
│                       │      │                   bit count is the subject length plus one times the number of
│                       │      │                    nodes. Nothing checks that product for positive overflow of
│                       │      │                    the signed 32-bit count: a 286331153 byte subject matched
│                       │      │                   against a pattern with 15 participating nodes stores the
│                       │      │                   count as 14, leaving a two byte cache. The cache is then
│                       │      │                   indexed from the real match position and node number, so
│                       │      │                   reads go past the end of the allocation, and on failure
│                       │      │                   CACHEsayNO sets a bit past it.
│                       │      │                   A caller that matches an attacker controlled subject of this
│                       │      │                    size against a pattern of this shape can crash the process
│                       │      │                   or corrupt heap memory. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-125 
│                       │      │                  ├ [1]: CWE-190 
│                       │      │                  ╰ [2]: CWE-787 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ photon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.7 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/08/09/12 
│                       │      │                  ├ [1]: http://www.openwall.com/lists/oss-security/2026/08/09/13 
│                       │      │                  ├ [2]: https://access.redhat.com/security/cve/CVE-2026-15534 
│                       │      │                  ├ [3]: https://github.com/Perl/perl5/commit/54cf3d44cbbedd17d
│                       │      │                  │      774e9a37921963e8fd5d0cb.patch 
│                       │      │                  ├ [4]: https://github.com/Perl/perl5/commit/568e6fd238867bb9e
│                       │      │                  │      99fa3f47cba3169009239e0.patch 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-15534 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-8736-1 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-8736-2 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-15534 
│                       │      ├ PublishedDate   : 2026-08-09T18:16:42.8Z 
│                       │      ╰ LastModifiedDate: 2026-10-23T20:10:00.16Z 
│                       ├ [35] ╭ VulnerabilityID : CVE-2023-37769 
│                       │      ├ PkgID           : libpixman-1-0@0.46.4-1 
│                       │      ├ PkgName         : libpixman-1-0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libpixman-1-0@0.46.4-1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : 76c522b7e6c51759 
│                       │      ├ InstalledVersion: 0.46.4-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2023-37769 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:41a99bd02bd3a00fbc718393b92e3fc560526fc8ed49bf72fd505
│                       │      │                   7a86d587f2d 
│                       │      ├ Title           : stress-test master commit e4c878 was discovered to contain a
│                       │      │                    FPE vulne ... 
│                       │      ├ Description     : stress-test master commit e4c878 was discovered to contain a
│                       │      │                    FPE vulnerability via the component combine_inner at
│                       │      │                   /pixman-combine-float.c. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-369 
│                       │      ├ VendorSeverity   ╭ nvd   : 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ nvd ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H 
│                       │      │                        ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://gitlab.freedesktop.org/pixman/pixman/-/issues/76 
│                       │      │                  ╰ [1]: https://www.cve.org/CVERecord?id=CVE-2023-37769 
│                       │      ├ PublishedDate   : 2023-07-17T20:15:13.547Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T06:08:42.34Z 
│                       ├ [36] ╭ VulnerabilityID : CVE-2026-107161 
│                       │      ├ PkgID           : libsasl2-2@2.1.28+dfsg1-11ubuntu2 
│                       │      ├ PkgName         : libsasl2-2 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsasl2-2@2.1.28%2Bdfsg1-11ubuntu2?ar
│                       │      │                  │       ch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : eec432e37d5274a3 
│                       │      ├ InstalledVersion: 2.1.28+dfsg1-11ubuntu2 
│                       │      ├ FixedVersion    : 2.1.28+dfsg1-11ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107161 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:cf9902b79a6ec7f3fc2abb5bf73d6726bdc679e5c79e7484e8f67
│                       │      │                   6034b747eca 
│                       │      ├ Title           : cyrus-sasl: Heap buffer overflow in cyrus-sasl
│                       │      │                   add_to_challenge() allows malicious server to crash or
│                       │      │                   compromise DIGEST-MD5 clients 
│                       │      ├ Description     : A heap-based buffer overflow flaw was found in Cyrus SASL.
│                       │      │                   The add_to_challenge() function in the DIGEST-MD5 plugin
│                       │      │                   computes the size of the buffer needed for a
│                       │      │                   challenge/response field before DIGEST-MD5 quoting is
│                       │      │                   applied, but does not recompute that size when quoting
│                       │      │                   (escaping special characters) makes the value longer. The
│                       │      │                   under-sized buffer is then passed to strcat(), causing a
│                       │      │                   heap-based out-of-bounds write whose size depends on
│                       │      │                   attacker-controlled input. A malicious or on-path DIGEST-MD5
│                       │      │                    (or HTTP Digest) server can trigger this flaw in a
│                       │      │                   connecting client by supplying a crafted challenge field,
│                       │      │                   such as realm or nonce, most likely resulting in a crash of
│                       │      │                   the client application. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-122 
│                       │      ├ VendorSeverity   ╭ amazon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/10/09/20 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107161 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2460420 
│                       │      │                  ├ [3]: https://github.com/cyrusimap/cyrus-sasl/pull/892 
│                       │      │                  ├ [4]: https://lists.debian.org/debian-lts-announce/2026/10/m
│                       │      │                  │      sg00064.html 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107161 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-9275-1 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-107161 
│                       │      ├ PublishedDate   : 2026-10-07T20:17:10.977Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T10:17:41.92Z 
│                       ├ [37] ╭ VulnerabilityID : CVE-2026-107161 
│                       │      ├ PkgID           : libsasl2-modules@2.1.28+dfsg1-11ubuntu2 
│                       │      ├ PkgName         : libsasl2-modules 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsasl2-modules@2.1.28%2Bdfsg1-11ubun
│                       │      │                  │       tu2?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 42d043065b0cd8d8 
│                       │      ├ InstalledVersion: 2.1.28+dfsg1-11ubuntu2 
│                       │      ├ FixedVersion    : 2.1.28+dfsg1-11ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107161 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:89cf559e8c73fcb5dc4bc53f5fe32153c47faf65a0fb215f45478
│                       │      │                   d126ddb7f47 
│                       │      ├ Title           : cyrus-sasl: Heap buffer overflow in cyrus-sasl
│                       │      │                   add_to_challenge() allows malicious server to crash or
│                       │      │                   compromise DIGEST-MD5 clients 
│                       │      ├ Description     : A heap-based buffer overflow flaw was found in Cyrus SASL.
│                       │      │                   The add_to_challenge() function in the DIGEST-MD5 plugin
│                       │      │                   computes the size of the buffer needed for a
│                       │      │                   challenge/response field before DIGEST-MD5 quoting is
│                       │      │                   applied, but does not recompute that size when quoting
│                       │      │                   (escaping special characters) makes the value longer. The
│                       │      │                   under-sized buffer is then passed to strcat(), causing a
│                       │      │                   heap-based out-of-bounds write whose size depends on
│                       │      │                   attacker-controlled input. A malicious or on-path DIGEST-MD5
│                       │      │                    (or HTTP Digest) server can trigger this flaw in a
│                       │      │                   connecting client by supplying a crafted challenge field,
│                       │      │                   such as realm or nonce, most likely resulting in a crash of
│                       │      │                   the client application. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-122 
│                       │      ├ VendorSeverity   ╭ amazon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/10/09/20 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107161 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2460420 
│                       │      │                  ├ [3]: https://github.com/cyrusimap/cyrus-sasl/pull/892 
│                       │      │                  ├ [4]: https://lists.debian.org/debian-lts-announce/2026/10/m
│                       │      │                  │      sg00064.html 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107161 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-9275-1 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-107161 
│                       │      ├ PublishedDate   : 2026-10-07T20:17:10.977Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T10:17:41.92Z 
│                       ├ [38] ╭ VulnerabilityID : CVE-2026-107161 
│                       │      ├ PkgID           : libsasl2-modules-db@2.1.28+dfsg1-11ubuntu2 
│                       │      ├ PkgName         : libsasl2-modules-db 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsasl2-modules-db@2.1.28%2Bdfsg1-11u
│                       │      │                  │       buntu2?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 12109cd7b5e72a94 
│                       │      ├ InstalledVersion: 2.1.28+dfsg1-11ubuntu2 
│                       │      ├ FixedVersion    : 2.1.28+dfsg1-11ubuntu2.1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107161 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:5421894f57dceefffa0745ece269bfd3b544aaf59e5afa8f653d7
│                       │      │                   c60dfa86a1a 
│                       │      ├ Title           : cyrus-sasl: Heap buffer overflow in cyrus-sasl
│                       │      │                   add_to_challenge() allows malicious server to crash or
│                       │      │                   compromise DIGEST-MD5 clients 
│                       │      ├ Description     : A heap-based buffer overflow flaw was found in Cyrus SASL.
│                       │      │                   The add_to_challenge() function in the DIGEST-MD5 plugin
│                       │      │                   computes the size of the buffer needed for a
│                       │      │                   challenge/response field before DIGEST-MD5 quoting is
│                       │      │                   applied, but does not recompute that size when quoting
│                       │      │                   (escaping special characters) makes the value longer. The
│                       │      │                   under-sized buffer is then passed to strcat(), causing a
│                       │      │                   heap-based out-of-bounds write whose size depends on
│                       │      │                   attacker-controlled input. A malicious or on-path DIGEST-MD5
│                       │      │                    (or HTTP Digest) server can trigger this flaw in a
│                       │      │                   connecting client by supplying a crafted challenge field,
│                       │      │                   such as realm or nonce, most likely resulting in a crash of
│                       │      │                   the client application. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-122 
│                       │      ├ VendorSeverity   ╭ amazon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/10/09/20 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-107161 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2460420 
│                       │      │                  ├ [3]: https://github.com/cyrusimap/cyrus-sasl/pull/892 
│                       │      │                  ├ [4]: https://lists.debian.org/debian-lts-announce/2026/10/m
│                       │      │                  │      sg00064.html 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-107161 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-9275-1 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-107161 
│                       │      ├ PublishedDate   : 2026-10-07T20:17:10.977Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T10:17:41.92Z 
│                       ├ [39] ╭ VulnerabilityID : CVE-2026-120667 
│                       │      ├ PkgID           : libssl4@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : libssl4 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libssl4@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : b08aa66170dce871 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120667 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:c47b92510d50790af56a47181d009d107fda2d7d2d6f82f0c306c
│                       │      │                   18361e7a82c 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via heap buffer overflow
│                       │      │                    during ASN.1 re-encoding 
│                       │      ├ Description     : Issue summary: An application that parses a maliciously
│                       │      │                   crafted DER CRL,
│                       │      │                   certificate or CSR from a buffer larger than 4 GiB may
│                       │      │                   trigger a heap buffer
│                       │      │                   overflow when OpenSSL re-encodes the item's cached
│                       │      │                   encoding.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who supplies a crafted CRL,
│                       │      │                   certificate or CSR to
│                       │      │                   an application that parses untrusted DER from a buffer
│                       │      │                   larger than 4 GiB
│                       │      │                   causes a heap out-of-bounds write of attacker-controlled
│                       │      │                   data, crashing the
│                       │      │                   process: Denial of Service.
│                       │      │                   CWE: CWE-787: Out-of-bounds Write
│                       │      │                   Description: ASN1_item_i2d() encodes an item in two passes,
│                       │      │                   sizing the buffer
│                       │      │                   first and writing it second. For an item with a cached DER
│                       │      │                   encoding,
│                       │      │                   ossl_asn1_enc_restore() reports that length through an int
│                       │      │                   while copying the
│                       │      │                   full long. A cached encoding longer than INT_MAX is reported
│                       │      │                    truncated, so the
│                       │      │                   caller allocates a small buffer and the second pass copies
│                       │      │                   the whole span into
│                       │      │                   it.
│                       │      │                   The cache is kept for the signed parts of CRLs, certificates
│                       │      │                    and CSRs. Parsing
│                       │      │                   a CRL reaches it: d2i_X509_CRL() fingerprints the CRL and
│                       │      │                   re-encodes that
│                       │      │                   part, and a CRL inside PKCS#7 or CMS triggers it when the
│                       │      │                   container is parsed.
│                       │      │                   Certificates reach it at the first X509_verify() or
│                       │      │                   extension-cache
│                       │      │                   fingerprint, CSRs at X509_REQ_verify(). The attacker must
│                       │      │                   supply a DER object
│                       │      │                   whose signed part spans more than 2^32 bytes from a buffer
│                       │      │                   of at least 4 GiB,
│                       │      │                   on a platform with a 64-bit long. TLS, the HTTP CRL fetch,
│                       │      │                   the BIO, PEM,
│                       │      │                   decoder and store readers cap input below 4 GiB.
│                       │      │                   The oversized copy runs off the end of the heap mapping and
│                       │      │                   the process dies.
│                       │      │                   Nothing is read out of bounds or returned to the attacker,
│                       │      │                   and the fixed
│                       │      │                   overrun size leaves no partial overwrite to steer.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120667 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/8257d58a4203
│                       │      │                  │      3fd7ea4cc439cddcb0c71a879d47 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/e70e09fbecc5
│                       │      │                  │      c1dc2dd159cb63216bf06318e579 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-120667 
│                       │      │                  ├ [4]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-120667 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.51Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [40] ╭ VulnerabilityID : CVE-2026-123780 
│                       │      ├ PkgID           : libssl4@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : libssl4 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libssl4@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : b08aa66170dce871 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-123780 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:31e5c25755f71a0c430283fe3c8e4c4b75a6261e939e535a2e80b
│                       │      │                   59493001e2e 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via memory exhaustion
│                       │      │                   from repeated ClientHello messages 
│                       │      ├ Description     : Issue summary: A peer that can make an OpenSSL TLS or DTLS
│                       │      │                   server process
│                       │      │                   repeated ClientHellos on the same connection, causes the
│                       │      │                   server to append
│                       │      │                   every message to a per-connection buffer without any limit.
│                       │      │                   This happens even
│                       │      │                   if the server does not use ECH (Encrypted Client Hello)
│                       │      │                   support.
│                       │      │                   
│                       │      │                   Impact summary: An unauthenticated peer can exhaust a
│                       │      │                   server's memory by
│                       │      │                   sending ClientHellos that the server retains, causing Denial
│                       │      │                    of Service.
│                       │      │                   Servers in their default configuration are affected,
│                       │      │                   including TLS 1.2 only
│                       │      │                   servers. The attacker must send as much data as is retained,
│                       │      │                    and the memory is
│                       │      │                   released when the connection is freed.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: OpenSSL keeps a per-connection copy of the
│                       │      │                   inner ClientHello so
│                       │      │                   that ECH (Encrypted Client Hello) can confirm the handshake.
│                       │      │                    However,
│                       │      │                   the server appends every ClientHello carrying an
│                       │      │                   encrypted_client_hello
│                       │      │                   extension of type inner to that copy, including ones the
│                       │      │                   server goes on
│                       │      │                   to refuse, and the copy is only freed with the connection.
│                       │      │                   Although ECH is only defined for TLS 1.3, this code runs for
│                       │      │                    every ClientHello
│                       │      │                   a server receives, whether or not the server has an ECH
│                       │      │                   configuration and
│                       │      │                   whether or not it supports TLS 1.3. ECH support is built in
│                       │      │                   by default.
│                       │      │                   Any peer that can make a server read one ClientHello after
│                       │      │                   another on the same
│                       │      │                   connection therefore controls how much memory that
│                       │      │                   connection holds. By
│                       │      │                   default a TLS 1.2 or DTLS 1.2 server refuses a
│                       │      │                   client-initiated renegotiation
│                       │      │                   with a warning alert and keeps the connection open, so a
│                       │      │                   client that has
│                       │      │                   completed a handshake can repeat this indefinitely. A DTLS
│                       │      │                   server doing cookie
│                       │      │                   exchange (as openssl s_server -dtls does, and as a DTLS
│                       │      │                   listener created with
│                       │      │                   SSL_new_listener() does by default in OpenSSL 4.1) reads
│                       │      │                   ClientHellos the same
│                       │      │                   way before the peer's address is validated, as does a TLS
│                       │      │                   1.3 server that
│                       │      │                   calls SSL_stateless() repeatedly on one SSL object. Servers
│                       │      │                   using
│                       │      │                   DTLSv1_listen() are not affected by the cookie exchange
│                       │      │                   path, but are affected
│                       │      │                   through renegotiation.
│                       │      │                   Each ClientHello can add up to about 128 KB. The attacker
│                       │      │                   must send as much
│                       │      │                   data as the server retains, so there is no amplification,
│                       │      │                   and the memory is
│                       │      │                   freed when the application frees the connection. Because a
│                       │      │                   single connection
│                       │      │                   can grow without limit and servers in their default
│                       │      │                   configuration are
│                       │      │                   affected, this issue was assessed as Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-123780 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/467a4a7f6095
│                       │      │                  │      e65eb9925b64493073063c62f03f 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/e268c987b15c
│                       │      │                  │      19e01dfb9151fe2083c61be87e40 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-123780 
│                       │      │                  ├ [4]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-123780 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:22.563Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [41] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libsystemd-shared@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd-shared 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd-shared@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 45e69a0eb7bf355d 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:c2bf46c5dfb3dff9f088c721988e2a94b813d360099811d23791a
│                       │      │                   55f72818a3b 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [42] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libsystemd-shared@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd-shared 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd-shared@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 45e69a0eb7bf355d 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:edd8b9bb4ba03deed073fe221246d06437fb619433e3bf64b7417
│                       │      │                   263af2a86aa 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [43] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libsystemd0@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd0@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 17c573b3028a93f6 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:92123c4ad194895712740e3241c39207e4a1c6d11c9e337ded8a7
│                       │      │                   faa842fe4a7 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [44] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libsystemd0@261.3-0ubuntu3 
│                       │      ├ PkgName         : libsystemd0 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libsystemd0@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 17c573b3028a93f6 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8810a5438f24bbb54c7d4402ada35ac63bd2162a6468d91364685
│                       │      │                   6c0a42d3247 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [45] ╭ VulnerabilityID : CVE-2026-104357 
│                       │      ├ PkgID           : libtirpc-common@1.3.7+ds-1 
│                       │      ├ PkgName         : libtirpc-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libtirpc-common@1.3.7%2Bds-1?arch=all&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : b71664ded443a199 
│                       │      ├ InstalledVersion: 1.3.7+ds-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-104357 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e4dd546167ce83fb3113886ca2f6110e669ad36257f27a4ddb532
│                       │      │                   c99ab642c9d 
│                       │      ├ Title           : libtirpc: libtirpc: SunRPC UDP datagram-boundary violation
│                       │      │                   (stale buffer bytes decoded as current request) 
│                       │      ├ Description     : A flaw was found in libtirpc. The SunRPC UDP/datagram server
│                       │      │                    transport reuses a single receive buffer across requests
│                       │      │                   and resets the XDR decode position without rebinding the
│                       │      │                   decode length to the size of the datagram actually received.
│                       │      │                    As a result, when a short UDP RPC request is received after
│                       │      │                    a longer one, the XDR decoder can read stale bytes left in
│                       │      │                   the reused buffer and interpret them as part of the current
│                       │      │                   request, including credential, verifier, or
│                       │      │                   procedure-argument fields. The highest threat from this
│                       │      │                   vulnerability is to data confidentiality and integrity for
│                       │      │                   services that use a UDP-based SunRPC server. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-226 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/12/01/23 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-104357 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2576161 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-104357 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-104357 
│                       │      ├ PublishedDate   : 2026-11-19T05:18:24.36Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T20:17:44.283Z 
│                       ├ [46] ╭ VulnerabilityID : CVE-2026-104357 
│                       │      ├ PkgID           : libtirpc3t64@1.3.7+ds-1 
│                       │      ├ PkgName         : libtirpc3t64 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libtirpc3t64@1.3.7%2Bds-1?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : 6264289559f7318d 
│                       │      ├ InstalledVersion: 1.3.7+ds-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-104357 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2cf5ea5b585a9b30c8c918610068aeab87e69bd7756a028450183
│                       │      │                   6101ebbac63 
│                       │      ├ Title           : libtirpc: libtirpc: SunRPC UDP datagram-boundary violation
│                       │      │                   (stale buffer bytes decoded as current request) 
│                       │      ├ Description     : A flaw was found in libtirpc. The SunRPC UDP/datagram server
│                       │      │                    transport reuses a single receive buffer across requests
│                       │      │                   and resets the XDR decode position without rebinding the
│                       │      │                   decode length to the size of the datagram actually received.
│                       │      │                    As a result, when a short UDP RPC request is received after
│                       │      │                    a longer one, the XDR decoder can read stale bytes left in
│                       │      │                   the reused buffer and interpret them as part of the current
│                       │      │                   request, including credential, verifier, or
│                       │      │                   procedure-argument fields. The highest threat from this
│                       │      │                   vulnerability is to data confidentiality and integrity for
│                       │      │                   services that use a UDP-based SunRPC server. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-226 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/12/01/23 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-104357 
│                       │      │                  ├ [2]: https://bugzilla.redhat.com/show_bug.cgi?id=2576161 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-104357 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-104357 
│                       │      ├ PublishedDate   : 2026-11-19T05:18:24.36Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T20:17:44.283Z 
│                       ├ [47] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : libudev1@261.3-0ubuntu3 
│                       │      ├ PkgName         : libudev1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libudev1@261.3-0ubuntu3?arch=amd64&dis
│                       │      │                  │       tro=ubuntu-26.10 
│                       │      │                  ╰ UID : 68d5a88367b908a7 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:67e184e067a1d428a452fd4b5d50dbb8e5bfc4a6d35f93ae71f15
│                       │      │                   de791670687 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [48] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : libudev1@261.3-0ubuntu3 
│                       │      ├ PkgName         : libudev1 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libudev1@261.3-0ubuntu3?arch=amd64&dis
│                       │      │                  │       tro=ubuntu-26.10 
│                       │      │                  ╰ UID : 68d5a88367b908a7 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:0b841b4c4fb16556b738b6889865f13598ac7bd6353d921878cfa
│                       │      │                   599a225ce16 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [49] ╭ VulnerabilityID : CVE-2021-39920 
│                       │      ├ PkgID           : libwireshark-data@4.6.6-2build1 
│                       │      ├ PkgName         : libwireshark-data 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libwireshark-data@4.6.6-2build1?arch=a
│                       │      │                  │       ll&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 899ada9c49942d7d 
│                       │      ├ InstalledVersion: 4.6.6-2build1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2021-39920 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:c54d36beaa96c13c3a1d642df2bbdf4a3056d21e17e9f13583cfa
│                       │      │                   817a50d04a4 
│                       │      ├ Title           : wireshark: IPPUSB dissector crash 
│                       │      ├ Description     : NULL pointer exception in the IPPUSB dissector in Wireshark
│                       │      │                   3.4.0 to 3.4.9 allows denial of service via packet injection
│                       │      │                    or crafted capture file 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ cbl-mariner: 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V2Vector: AV:N/AC:L/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 5 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2021-39920 
│                       │      │                  ├ [1]: https://gitlab.com/gitlab-org/cves/-/blob/master/2021/
│                       │      │                  │      CVE-2021-39920.json 
│                       │      │                  ├ [2]: https://gitlab.com/wireshark/wireshark/-/issues/17705 
│                       │      │                  ├ [3]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/A6AJFIYIHS3TY
│                       │      │                  │      DD2EBYBJ5KKE52X34BJ/ 
│                       │      │                  ├ [4]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/YEWTIRMC2MFQB
│                       │      │                  │      Z2O5M4CJHJM4JPBHLXH/ 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2021-39920 
│                       │      │                  ├ [6]: https://security.gentoo.org/glsa/202210-04 
│                       │      │                  ├ [7]: https://www.cve.org/CVERecord?id=CVE-2021-39920 
│                       │      │                  ├ [8]: https://www.debian.org/security/2021/dsa-5019 
│                       │      │                  ╰ [9]: https://www.wireshark.org/security/wnpa-sec-2021-15.html 
│                       │      ├ PublishedDate   : 2021-11-18T19:15:08.333Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T04:04:25.67Z 
│                       ├ [50] ╭ VulnerabilityID : CVE-2021-39920 
│                       │      ├ PkgID           : libwireshark19@4.6.6-2build1 
│                       │      ├ PkgName         : libwireshark19 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libwireshark19@4.6.6-2build1?arch=amd6
│                       │      │                  │       4&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d415a8b1b6beaca0 
│                       │      ├ InstalledVersion: 4.6.6-2build1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2021-39920 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:51841d28ead86f6f4d829a2f26f47a44eb4310b1660ed37107fd5
│                       │      │                   576aa60bfc1 
│                       │      ├ Title           : wireshark: IPPUSB dissector crash 
│                       │      ├ Description     : NULL pointer exception in the IPPUSB dissector in Wireshark
│                       │      │                   3.4.0 to 3.4.9 allows denial of service via packet injection
│                       │      │                    or crafted capture file 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ cbl-mariner: 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V2Vector: AV:N/AC:L/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 5 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2021-39920 
│                       │      │                  ├ [1]: https://gitlab.com/gitlab-org/cves/-/blob/master/2021/
│                       │      │                  │      CVE-2021-39920.json 
│                       │      │                  ├ [2]: https://gitlab.com/wireshark/wireshark/-/issues/17705 
│                       │      │                  ├ [3]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/A6AJFIYIHS3TY
│                       │      │                  │      DD2EBYBJ5KKE52X34BJ/ 
│                       │      │                  ├ [4]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/YEWTIRMC2MFQB
│                       │      │                  │      Z2O5M4CJHJM4JPBHLXH/ 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2021-39920 
│                       │      │                  ├ [6]: https://security.gentoo.org/glsa/202210-04 
│                       │      │                  ├ [7]: https://www.cve.org/CVERecord?id=CVE-2021-39920 
│                       │      │                  ├ [8]: https://www.debian.org/security/2021/dsa-5019 
│                       │      │                  ╰ [9]: https://www.wireshark.org/security/wnpa-sec-2021-15.html 
│                       │      ├ PublishedDate   : 2021-11-18T19:15:08.333Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T04:04:25.67Z 
│                       ├ [51] ╭ VulnerabilityID : CVE-2021-39920 
│                       │      ├ PkgID           : libwiretap16@4.6.6-2build1 
│                       │      ├ PkgName         : libwiretap16 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libwiretap16@4.6.6-2build1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 33caec107c59e43a 
│                       │      ├ InstalledVersion: 4.6.6-2build1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2021-39920 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:891b7d6226f480d27316da78a6d28cc76d421210d2caaceebe725
│                       │      │                   0f7952bb654 
│                       │      ├ Title           : wireshark: IPPUSB dissector crash 
│                       │      ├ Description     : NULL pointer exception in the IPPUSB dissector in Wireshark
│                       │      │                   3.4.0 to 3.4.9 allows denial of service via packet injection
│                       │      │                    or crafted capture file 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ cbl-mariner: 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V2Vector: AV:N/AC:L/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 5 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2021-39920 
│                       │      │                  ├ [1]: https://gitlab.com/gitlab-org/cves/-/blob/master/2021/
│                       │      │                  │      CVE-2021-39920.json 
│                       │      │                  ├ [2]: https://gitlab.com/wireshark/wireshark/-/issues/17705 
│                       │      │                  ├ [3]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/A6AJFIYIHS3TY
│                       │      │                  │      DD2EBYBJ5KKE52X34BJ/ 
│                       │      │                  ├ [4]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/YEWTIRMC2MFQB
│                       │      │                  │      Z2O5M4CJHJM4JPBHLXH/ 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2021-39920 
│                       │      │                  ├ [6]: https://security.gentoo.org/glsa/202210-04 
│                       │      │                  ├ [7]: https://www.cve.org/CVERecord?id=CVE-2021-39920 
│                       │      │                  ├ [8]: https://www.debian.org/security/2021/dsa-5019 
│                       │      │                  ╰ [9]: https://www.wireshark.org/security/wnpa-sec-2021-15.html 
│                       │      ├ PublishedDate   : 2021-11-18T19:15:08.333Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T04:04:25.67Z 
│                       ├ [52] ╭ VulnerabilityID : CVE-2021-39920 
│                       │      ├ PkgID           : libwsutil17@4.6.6-2build1 
│                       │      ├ PkgName         : libwsutil17 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libwsutil17@4.6.6-2build1?arch=amd64&d
│                       │      │                  │       istro=ubuntu-26.10 
│                       │      │                  ╰ UID : ffa2b1750331eb6 
│                       │      ├ InstalledVersion: 4.6.6-2build1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2021-39920 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1e40d86725be63d8212fdb7aeeee77a76d087484ec4f2b9d833e6
│                       │      │                   86b095812c3 
│                       │      ├ Title           : wireshark: IPPUSB dissector crash 
│                       │      ├ Description     : NULL pointer exception in the IPPUSB dissector in Wireshark
│                       │      │                   3.4.0 to 3.4.9 allows denial of service via packet injection
│                       │      │                    or crafted capture file 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ cbl-mariner: 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V2Vector: AV:N/AC:L/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 5 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2021-39920 
│                       │      │                  ├ [1]: https://gitlab.com/gitlab-org/cves/-/blob/master/2021/
│                       │      │                  │      CVE-2021-39920.json 
│                       │      │                  ├ [2]: https://gitlab.com/wireshark/wireshark/-/issues/17705 
│                       │      │                  ├ [3]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/A6AJFIYIHS3TY
│                       │      │                  │      DD2EBYBJ5KKE52X34BJ/ 
│                       │      │                  ├ [4]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/YEWTIRMC2MFQB
│                       │      │                  │      Z2O5M4CJHJM4JPBHLXH/ 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2021-39920 
│                       │      │                  ├ [6]: https://security.gentoo.org/glsa/202210-04 
│                       │      │                  ├ [7]: https://www.cve.org/CVERecord?id=CVE-2021-39920 
│                       │      │                  ├ [8]: https://www.debian.org/security/2021/dsa-5019 
│                       │      │                  ╰ [9]: https://www.wireshark.org/security/wnpa-sec-2021-15.html 
│                       │      ├ PublishedDate   : 2021-11-18T19:15:08.333Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T04:04:25.67Z 
│                       ├ [53] ╭ VulnerabilityID : CVE-2026-88806 
│                       │      ├ PkgID           : libx11-6@2:1.8.13-1 
│                       │      ├ PkgName         : libx11-6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libx11-6@1.8.13-1?arch=amd64&distro=ub
│                       │      │                  │       untu-26.10&epoch=2 
│                       │      │                  ╰ UID : 5c719272f17c6fc6 
│                       │      ├ InstalledVersion: 2:1.8.13-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88806 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:272b0d58e462a38a5b3193b3e102de4ed22a8f1c58694f9cce1a7
│                       │      │                   f9856a6137c 
│                       │      ├ Title           : libX11: libX11: Heap-based buffer overflow via malicious X
│                       │      │                   server 
│                       │      ├ Description     : A malicious X server could exploit a buffer overflow in
│                       │      │                   libX11 before 1.8.14 during handling of XkbGetMap
│                       │      │                   overflowing the key_sym_map. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-122 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:89730 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:98461 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-88806 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2538514 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2538514 
│                       │      │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88806 
│                       │      │                  ├ [7] : https://errata.almalinux.org/8/ALSA-2026-89730.html 
│                       │      │                  ├ [8] : https://errata.rockylinux.org/RLSA-2026:98461 
│                       │      │                  ├ [9] : https://github.com/advisories/GHSA-xrgw-w7v2-3qp8 
│                       │      │                  ├ [10]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merg
│                       │      │                  │       e_requests/309 
│                       │      │                  ├ [11]: https://linux.oracle.com/cve/CVE-2026-88806.html 
│                       │      │                  ├ [12]: https://linux.oracle.com/errata/ELSA-2026-98564.html 
│                       │      │                  ├ [13]: https://nvd.nist.gov/vuln/detail/CVE-2026-88806 
│                       │      │                  ├ [14]: https://ubuntu.com/security/notices/USN-8913-1 
│                       │      │                  ╰ [15]: https://www.cve.org/CVERecord?id=CVE-2026-88806 
│                       │      ├ PublishedDate   : 2026-09-21T14:17:22.273Z 
│                       │      ╰ LastModifiedDate: 2026-09-22T19:40:05.87Z 
│                       ├ [54] ╭ VulnerabilityID : CVE-2026-94283 
│                       │      ├ PkgID           : libx11-6@2:1.8.13-1 
│                       │      ├ PkgName         : libx11-6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libx11-6@1.8.13-1?arch=amd64&distro=ub
│                       │      │                  │       untu-26.10&epoch=2 
│                       │      │                  ╰ UID : 5c719272f17c6fc6 
│                       │      ├ InstalledVersion: 2:1.8.13-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94283 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:544b293e5e9b0755831fdee23698535e34ffd61bae932f02a6b58
│                       │      │                   b8ecc420875 
│                       │      ├ Title           : libX11: libX11: Denial of Service via out-of-bounds read in
│                       │      │                   XIM attribute parser 
│                       │      ├ Description     : An out-of-bounds read vulnerability in libX11's XIM (X Input
│                       │      │                    Method) attribute parser in libX11 before 1.8.14 could be
│                       │      │                   used by malicious X servers to crash attached X clients. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-94283 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-j5qx-6vm4-vfcj 
│                       │      │                  ├ [2]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310 
│                       │      │                  ├ [3]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310/diffs?commit_id=42d0303f243002a9856c7606
│                       │      │                  │      0569a61893c670dd 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-94283 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-8913-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-94283 
│                       │      ├ PublishedDate   : 2026-09-28T09:17:08.133Z 
│                       │      ╰ LastModifiedDate: 2026-09-30T13:17:26.27Z 
│                       ├ [55] ╭ VulnerabilityID : CVE-2026-94284 
│                       │      ├ PkgID           : libx11-6@2:1.8.13-1 
│                       │      ├ PkgName         : libx11-6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libx11-6@1.8.13-1?arch=amd64&distro=ub
│                       │      │                  │       untu-26.10&epoch=2 
│                       │      │                  ╰ UID : 5c719272f17c6fc6 
│                       │      ├ InstalledVersion: 2:1.8.13-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94284 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e0cb2f69f0474444fa566d0e8ecf1fe140972184bc1e69ce80c5b
│                       │      │                   6b167933141 
│                       │      ├ Title           : libX11: libX11: Denial of Service via out-of-bounds read in
│                       │      │                   XIM trigger-key registration parser 
│                       │      ├ Description     : An out-of-bounds read vulnerability in libX11's XIM
│                       │      │                   trigger-key registration parser in libX11 before 1.8.14
│                       │      │                   could be used by malicious X servers to crash attached X
│                       │      │                   clients. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-94284 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-5j4r-gpq7-9www 
│                       │      │                  ├ [2]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310 
│                       │      │                  ├ [3]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310/diffs?commit_id=1b7904002d212eed40949ccf
│                       │      │                  │      4e8e7156f9fec0e2 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-94284 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-8913-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-94284 
│                       │      ├ PublishedDate   : 2026-09-28T09:17:08.247Z 
│                       │      ╰ LastModifiedDate: 2026-09-30T13:17:26.41Z 
│                       ├ [56] ╭ VulnerabilityID : CVE-2026-94285 
│                       │      ├ PkgID           : libx11-6@2:1.8.13-1 
│                       │      ├ PkgName         : libx11-6 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libx11-6@1.8.13-1?arch=amd64&distro=ub
│                       │      │                  │       untu-26.10&epoch=2 
│                       │      │                  ╰ UID : 5c719272f17c6fc6 
│                       │      ├ InstalledVersion: 2:1.8.13-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94285 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9d52705df308b2ebfc86988d71b2d855460d3c443d4918dd97772
│                       │      │                   29082810c99 
│                       │      ├ Title           : libX11: libX11: Denial of Service via out-of-bounds read in
│                       │      │                   byte-oriented codeset parser 
│                       │      ├ Description     : An out-of-bounds read in libX11's byte-oriented codeset
│                       │      │                   parser in libX11 before 1.8.14 could be used by malicious X
│                       │      │                   servers to crash attached X clients. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 5.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.1 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-94285 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-f73h-qw9f-3h88 
│                       │      │                  ├ [2]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310 
│                       │      │                  ├ [3]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310/diffs?commit_id=980868483446f24f9658d26a
│                       │      │                  │      a5bfa42f3da6dd3a 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-94285 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-8913-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-94285 
│                       │      ├ PublishedDate   : 2026-09-28T09:17:08.353Z 
│                       │      ╰ LastModifiedDate: 2026-09-30T13:17:26.57Z 
│                       ├ [57] ╭ VulnerabilityID : CVE-2026-88806 
│                       │      ├ PkgID           : libx11-data@2:1.8.13-1 
│                       │      ├ PkgName         : libx11-data 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libx11-data@1.8.13-1?arch=all&distro=u
│                       │      │                  │       buntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 7f46e7852179fee 
│                       │      ├ InstalledVersion: 2:1.8.13-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88806 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9b4d31930f313ac0507a41bc11045e506efcc06493edb36da6e81
│                       │      │                   db044c5196a 
│                       │      ├ Title           : libX11: libX11: Heap-based buffer overflow via malicious X
│                       │      │                   server 
│                       │      ├ Description     : A malicious X server could exploit a buffer overflow in
│                       │      │                   libX11 before 1.8.14 during handling of XkbGetMap
│                       │      │                   overflowing the key_sym_map. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-122 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 3 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:89730 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:98461 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-88806 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2538514 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2538514 
│                       │      │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88806 
│                       │      │                  ├ [7] : https://errata.almalinux.org/8/ALSA-2026-89730.html 
│                       │      │                  ├ [8] : https://errata.rockylinux.org/RLSA-2026:98461 
│                       │      │                  ├ [9] : https://github.com/advisories/GHSA-xrgw-w7v2-3qp8 
│                       │      │                  ├ [10]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merg
│                       │      │                  │       e_requests/309 
│                       │      │                  ├ [11]: https://linux.oracle.com/cve/CVE-2026-88806.html 
│                       │      │                  ├ [12]: https://linux.oracle.com/errata/ELSA-2026-98564.html 
│                       │      │                  ├ [13]: https://nvd.nist.gov/vuln/detail/CVE-2026-88806 
│                       │      │                  ├ [14]: https://ubuntu.com/security/notices/USN-8913-1 
│                       │      │                  ╰ [15]: https://www.cve.org/CVERecord?id=CVE-2026-88806 
│                       │      ├ PublishedDate   : 2026-09-21T14:17:22.273Z 
│                       │      ╰ LastModifiedDate: 2026-09-22T19:40:05.87Z 
│                       ├ [58] ╭ VulnerabilityID : CVE-2026-94283 
│                       │      ├ PkgID           : libx11-data@2:1.8.13-1 
│                       │      ├ PkgName         : libx11-data 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libx11-data@1.8.13-1?arch=all&distro=u
│                       │      │                  │       buntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 7f46e7852179fee 
│                       │      ├ InstalledVersion: 2:1.8.13-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94283 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1a0ac01788d35b0b25e18ba224fe99a81fa2520d9d07503930ab0
│                       │      │                   a27b892fb75 
│                       │      ├ Title           : libX11: libX11: Denial of Service via out-of-bounds read in
│                       │      │                   XIM attribute parser 
│                       │      ├ Description     : An out-of-bounds read vulnerability in libX11's XIM (X Input
│                       │      │                    Method) attribute parser in libX11 before 1.8.14 could be
│                       │      │                   used by malicious X servers to crash attached X clients. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-94283 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-j5qx-6vm4-vfcj 
│                       │      │                  ├ [2]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310 
│                       │      │                  ├ [3]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310/diffs?commit_id=42d0303f243002a9856c7606
│                       │      │                  │      0569a61893c670dd 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-94283 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-8913-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-94283 
│                       │      ├ PublishedDate   : 2026-09-28T09:17:08.133Z 
│                       │      ╰ LastModifiedDate: 2026-09-30T13:17:26.27Z 
│                       ├ [59] ╭ VulnerabilityID : CVE-2026-94284 
│                       │      ├ PkgID           : libx11-data@2:1.8.13-1 
│                       │      ├ PkgName         : libx11-data 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libx11-data@1.8.13-1?arch=all&distro=u
│                       │      │                  │       buntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 7f46e7852179fee 
│                       │      ├ InstalledVersion: 2:1.8.13-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94284 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f25695d69d7fc53538277a8a8a5f9c0e9d1ed63270b3a5207dbd4
│                       │      │                   98f488a4366 
│                       │      ├ Title           : libX11: libX11: Denial of Service via out-of-bounds read in
│                       │      │                   XIM trigger-key registration parser 
│                       │      ├ Description     : An out-of-bounds read vulnerability in libX11's XIM
│                       │      │                   trigger-key registration parser in libX11 before 1.8.14
│                       │      │                   could be used by malicious X servers to crash attached X
│                       │      │                   clients. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 5.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-94284 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-5j4r-gpq7-9www 
│                       │      │                  ├ [2]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310 
│                       │      │                  ├ [3]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310/diffs?commit_id=1b7904002d212eed40949ccf
│                       │      │                  │      4e8e7156f9fec0e2 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-94284 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-8913-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-94284 
│                       │      ├ PublishedDate   : 2026-09-28T09:17:08.247Z 
│                       │      ╰ LastModifiedDate: 2026-09-30T13:17:26.41Z 
│                       ├ [60] ╭ VulnerabilityID : CVE-2026-94285 
│                       │      ├ PkgID           : libx11-data@2:1.8.13-1 
│                       │      ├ PkgName         : libx11-data 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libx11-data@1.8.13-1?arch=all&distro=u
│                       │      │                  │       buntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 7f46e7852179fee 
│                       │      ├ InstalledVersion: 2:1.8.13-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94285 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9ac741ae2fae3b430d2b8f65bba773325b9f9f0a588c127ec23d1
│                       │      │                   603e3f7dfcc 
│                       │      ├ Title           : libX11: libX11: Denial of Service via out-of-bounds read in
│                       │      │                   byte-oriented codeset parser 
│                       │      ├ Description     : An out-of-bounds read in libX11's byte-oriented codeset
│                       │      │                   parser in libX11 before 1.8.14 could be used by malicious X
│                       │      │                   servers to crash attached X clients. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                  │        │           /A:L 
│                       │      │                  │        ╰ V3Score : 5.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.1 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-94285 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-f73h-qw9f-3h88 
│                       │      │                  ├ [2]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310 
│                       │      │                  ├ [3]: https://gitlab.freedesktop.org/xorg/lib/libx11/-/merge
│                       │      │                  │      _requests/310/diffs?commit_id=980868483446f24f9658d26a
│                       │      │                  │      a5bfa42f3da6dd3a 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-94285 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-8913-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-94285 
│                       │      ├ PublishedDate   : 2026-09-28T09:17:08.353Z 
│                       │      ╰ LastModifiedDate: 2026-09-30T13:17:26.57Z 
│                       ├ [61] ╭ VulnerabilityID : CVE-2026-137067 
│                       │      ├ PkgID           : libxml2-16@2.15.4+dfsg-1 
│                       │      ├ PkgName         : libxml2-16 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libxml2-16@2.15.4%2Bdfsg-1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 50260194e538cfa3 
│                       │      ├ InstalledVersion: 2.15.4+dfsg-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-137067 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f6171a503c4cf8a2b048932435d8207f61c01f46451e485c279f7
│                       │      │                   cb7127bfa80 
│                       │      ├ Title           : GNOME libxml2 2.9.10 through 2.15.4 contains a
│                       │      │                   use-after-free vulnerab ... 
│                       │      ├ Description     : GNOME libxml2 2.9.10 through 2.15.4 contains a
│                       │      │                   use-after-free vulnerability in xmlValidatePopElement
│                       │      │                   because xmlCtxtReset frees the DTD without popping stale
│                       │      │                   validation states. Attackers supplying an XML document
│                       │      │                   ending inside an element to an application reusing a
│                       │      │                   DTD-validating xmlTextReader can trigger heap reads, causing
│                       │      │                    crashes and limited heap disclosure via error messages. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ─ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://gitlab.gnome.org/GNOME/libxml2/-/blob/v2.15.4/
│                       │      │                  │      xmlreader.c#L2201-L2238 
│                       │      │                  ├ [1]: https://gitlab.gnome.org/GNOME/libxml2/-/blob/v2.15.4/
│                       │      │                  │      xmlreader.c#L4714-L4830 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1163 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/merge_request
│                       │      │                  │      s/503 
│                       │      │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1163 
│                       │      │                  ├ [5]: https://www.cve.org/CVERecord?id=CVE-2026-137067 
│                       │      │                  ╰ [6]: https://www.vulncheck.com/advisories/gnome-libxml2-2.9
│                       │      │                         .10-through-2.15.4-use-after-free-via-xmlvalidatepopel
│                       │      │                         ement 
│                       │      ├ PublishedDate   : 2026-11-25T20:18:41.467Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T17:17:47.777Z 
│                       ├ [62] ╭ VulnerabilityID : CVE-2026-137068 
│                       │      ├ PkgID           : libxml2-16@2.15.4+dfsg-1 
│                       │      ├ PkgName         : libxml2-16 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libxml2-16@2.15.4%2Bdfsg-1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 50260194e538cfa3 
│                       │      ├ InstalledVersion: 2.15.4+dfsg-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-137068 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:a2882f3893cbe6f6e1ceab6094ef1476b70a6c8a3a30a8231d0be
│                       │      │                   bd616fd9022 
│                       │      ├ Title           : libxml2 through 2.15.4 contains a heap use-after-free
│                       │      │                   vulnerability th ... 
│                       │      ├ Description     : libxml2 through 2.15.4 contains a heap use-after-free
│                       │      │                   vulnerability that allows attackers to crash applications by
│                       │      │                    triggering xmlFreeNode on a stale reader->faketext node
│                       │      │                   after xmlTextReader reuse. Attackers can supply XML
│                       │      │                   containing a namespace declaration to applications that read
│                       │      │                    its value and reuse the reader, causing a freed document's
│                       │      │                   dictionary read and process crash. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ─ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://gitlab.gnome.org/GNOME/libxml2/-/blob/v2.15.4/
│                       │      │                  │      xmlreader.c#L2801-L2840 
│                       │      │                  ├ [1]: https://gitlab.gnome.org/GNOME/libxml2/-/blob/v2.15.4/
│                       │      │                  │      xmlreader.c#L4714-L4830 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1163 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/merge_request
│                       │      │                  │      s/503 
│                       │      │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1163 
│                       │      │                  ├ [5]: https://www.cve.org/CVERecord?id=CVE-2026-137068 
│                       │      │                  ╰ [6]: https://www.vulncheck.com/advisories/libxml2-through-2
│                       │      │                         .15.4-use-after-free-in-xmlfreenode-via-reader-faketex
│                       │      │                         t 
│                       │      ├ PublishedDate   : 2026-11-25T20:18:41.63Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T20:17:50.043Z 
│                       ├ [63] ╭ VulnerabilityID : CVE-2026-137069 
│                       │      ├ PkgID           : libxml2-16@2.15.4+dfsg-1 
│                       │      ├ PkgName         : libxml2-16 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libxml2-16@2.15.4%2Bdfsg-1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 50260194e538cfa3 
│                       │      ├ InstalledVersion: 2.15.4+dfsg-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-137069 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:7ff069e3744c34e1ca7246346267e47e49c2a3616fa5a7c1c9645
│                       │      │                   1a3e9804313 
│                       │      ├ Title           : libxml2 2.13.0 through 2.15.4 contains a denial of service
│                       │      │                   vulnerabili ... 
│                       │      ├ Description     : libxml2 2.13.0 through 2.15.4 contains a denial of service
│                       │      │                   vulnerability because xmlTextReaderSetup does not reset
│                       │      │                   reader->state when a reader is reused. Attackers can submit
│                       │      │                   one malformed XML document to an application reusing a
│                       │      │                   single reader, causing every later document to be rejected
│                       │      │                   until the reader is recreated. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-909 
│                       │      ├ VendorSeverity   ─ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://gitlab.gnome.org/GNOME/libxml2/-/blob/v2.15.4/
│                       │      │                  │      xmlreader.c#L1200-L1210 
│                       │      │                  ├ [1]: https://gitlab.gnome.org/GNOME/libxml2/-/blob/v2.15.4/
│                       │      │                  │      xmlreader.c#L4714-L4830 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1163 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/merge_request
│                       │      │                  │      s/503 
│                       │      │                  ├ [4]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1163 
│                       │      │                  ├ [5]: https://www.cve.org/CVERecord?id=CVE-2026-137069 
│                       │      │                  ╰ [6]: https://www.vulncheck.com/advisories/libxml2-2.13.0-th
│                       │      │                         rough-2.15.4-denial-of-service-via-xmltextreadersetup-
│                       │      │                         unreset-error-state 
│                       │      ├ PublishedDate   : 2026-11-25T20:18:41.783Z 
│                       │      ╰ LastModifiedDate: 2026-12-01T05:18:37.85Z 
│                       ├ [64] ╭ VulnerabilityID : CVE-2026-137072 
│                       │      ├ PkgID           : libxml2-16@2.15.4+dfsg-1 
│                       │      ├ PkgName         : libxml2-16 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/libxml2-16@2.15.4%2Bdfsg-1?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 50260194e538cfa3 
│                       │      ├ InstalledVersion: 2.15.4+dfsg-1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-137072 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:bc3351b6523e4ea49b74519fc4a5343a7e2300b2dd43fb68576d0
│                       │      │                   54fd0d9d18c 
│                       │      ├ Title           : GNOME libxml2 2.9.10 through 2.15.4 contains a
│                       │      │                   use-after-free vulnerab ... 
│                       │      ├ Description     : GNOME libxml2 2.9.10 through 2.15.4 contains a
│                       │      │                   use-after-free vulnerability that allows attackers to
│                       │      │                   trigger stale DTD validation states after
│                       │      │                   xmlTextReaderCurrentDoc documents are freed. Attackers can
│                       │      │                   supply an XML document ending with an error inside an
│                       │      │                   element, causing xmlTextReaderClose to read freed element
│                       │      │                   declarations, leading to crashes and possible invalid
│                       │      │                   frees. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ─ ubuntu: 2 
│                       │      ├ References       ╭ [0]: https://gitlab.gnome.org/GNOME/libxml2/-/blob/v2.15.4/
│                       │      │                  │      xmlreader.c#L2201-L2238 
│                       │      │                  ├ [1]: https://gitlab.gnome.org/GNOME/libxml2/-/blob/v2.15.4/
│                       │      │                  │      xmlreader.c#L3885-L3907 
│                       │      │                  ├ [2]: https://gitlab.gnome.org/GNOME/libxml2/-/issues/1208 
│                       │      │                  ├ [3]: https://gitlab.gnome.org/GNOME/libxml2/-/work_items/1208 
│                       │      │                  ├ [4]: https://www.cve.org/CVERecord?id=CVE-2026-137072 
│                       │      │                  ╰ [5]: https://www.vulncheck.com/advisories/gnome-libxml2-2.9
│                       │      │                         .10-through-2.15.4-use-after-free-in-xmlvalidatepopele
│                       │      │                         ment 
│                       │      ├ PublishedDate   : 2026-11-25T20:18:43.283Z 
│                       │      ╰ LastModifiedDate: 2026-11-25T20:18:43.283Z 
│                       ├ [65] ╭ VulnerabilityID : CVE-2026-121757 
│                       │      ├ PkgID           : locales@2.44-1ubuntu2.1 
│                       │      ├ PkgName         : locales 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/locales@2.44-1ubuntu2.1?arch=all&distr
│                       │      │                  │       o=ubuntu-26.10 
│                       │      │                  ╰ UID : 7c6726d0ac29da35 
│                       │      ├ InstalledVersion: 2.44-1ubuntu2.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121757 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:14f030770529a1586c19238af50b43109011b101c3be7864ced2d
│                       │      │                   bca5a2c9ee8 
│                       │      ├ Title           : glibc: glibc: Denial of Service via out-of-bounds read in
│                       │      │                   CP949 character conversion 
│                       │      ├ Description     : Converting crafted CP949 input to UTF-8 character encoding
│                       │      │                   and ignoring invalid characters, in the GNU C Library
│                       │      │                   version 2.1 or later may result in the converter reading
│                       │      │                   past the end of the input buffer, causing the calling
│                       │      │                   application to crash.
│                       │      │                   
│                       │      │                   When the CP949 decoder encounters an invalid input byte
│                       │      │                   sequence like '\xa2\xe8' it ends up advancing the pointer
│                       │      │                   tracking the read buffer position twice.  If //IGNORE is set
│                       │      │                    on the destination encoding and this sequence is at the end
│                       │      │                    of the input buffer, the decoder may then end up reading
│                       │      │                   past the bounds of the input buffer.  To exploit this, the
│                       │      │                   target iconv function needs to set //IGNORE on the
│                       │      │                   destination of the conversion and the input and encoding
│                       │      │                   needs to be attacker controlled. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-126 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-121757 
│                       │      │                  ├ [1]: https://nvd.nist.gov/vuln/detail/CVE-2026-121757 
│                       │      │                  ├ [2]: https://sourceware.org/bugzilla/show_bug.cgi?id=35016 
│                       │      │                  ├ [3]: https://sourceware.org/git/?p=glibc.git;a=blob_plain;f
│                       │      │                  │      =advisories/GLIBC-SA-2026-0029 
│                       │      │                  ├ [4]: https://www.cve.org/CVERecord?id=CVE-2026-121757 
│                       │      │                  ╰ [5]: https://www.openwall.com/lists/oss-security/2026/11/17
│                       │      │                         /32 
│                       │      ├ PublishedDate   : 2026-11-17T23:17:45.723Z 
│                       │      ╰ LastModifiedDate: 2026-11-23T16:22:17.953Z 
│                       ├ [66] ╭ VulnerabilityID : CVE-2024-56433 
│                       │      ├ PkgID           : login.defs@1:4.19.3-2ubuntu2 
│                       │      ├ PkgName         : login.defs 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/login.defs@4.19.3-2ubuntu2?arch=all&di
│                       │      │                  │       stro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : a9f7b5ed6b29e142 
│                       │      ├ InstalledVersion: 1:4.19.3-2ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2024-56433 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d498fbacf8337a50181750d3bfb4764896b8446754a49c47f937c
│                       │      │                   8fbcbf36a7f 
│                       │      ├ Title           : shadow-utils: Default subordinate ID configuration in
│                       │      │                   /etc/login.defs could lead to compromise 
│                       │      ├ Description     : shadow-utils (aka shadow) 4.4 through 4.17.0 establishes a
│                       │      │                   default /etc/subuid behavior (e.g., uid 100000 through
│                       │      │                   165535 for the first user account) that can realistically
│                       │      │                   conflict with the uids of users defined on locally
│                       │      │                   administered networks, potentially leading to account
│                       │      │                   takeover, e.g., by leveraging newuidmap for access to an NFS
│                       │      │                    home directory (or same-host resources in the case of
│                       │      │                   remote logins by these local network users). NOTE: it may
│                       │      │                   also be argued that system administrators should not have
│                       │      │                   assigned uids, within local networks, that are within the
│                       │      │                   range that can occur in /etc/subuid. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-1188 
│                       │      ├ VendorSeverity   ╭ alma       : 1 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ oracle-oval: 1 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 1 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.6 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2025:20559 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2024-56433 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2334165 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/show_bug.cgi?id=2334165 
│                       │      │                  ├ [4] : https://cert-portal.siemens.com/productcert/html/ssa-
│                       │      │                  │       398330.html 
│                       │      │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       24-56433 
│                       │      │                  ├ [7] : https://errata.almalinux.org/9/ALSA-2025-20559.html 
│                       │      │                  ├ [8] : https://errata.rockylinux.org/RLSA-2025:20559 
│                       │      │                  ├ [9] : https://github.com/shadow-maint/shadow/blob/e2512d574
│                       │      │                  │       1d4a44bdd81a8c2d0029b6222728cf0/etc/login.defs#L238-L
│                       │      │                  │       241 
│                       │      │                  ├ [10]: https://github.com/shadow-maint/shadow/issues/1157 
│                       │      │                  ├ [11]: https://github.com/shadow-maint/shadow/releases/tag/4.4 
│                       │      │                  ├ [12]: https://linux.oracle.com/cve/CVE-2024-56433.html 
│                       │      │                  ├ [13]: https://linux.oracle.com/errata/ELSA-2025-20559-0.html 
│                       │      │                  ├ [14]: https://nvd.nist.gov/vuln/detail/CVE-2024-56433 
│                       │      │                  ╰ [15]: https://www.cve.org/CVERecord?id=CVE-2024-56433 
│                       │      ├ PublishedDate   : 2024-12-26T09:15:07.267Z 
│                       │      ╰ LastModifiedDate: 2026-10-15T01:19:16.297Z 
│                       ├ [67] ╭ VulnerabilityID : CVE-2026-10037 
│                       │      ├ PkgID           : mailcap@3.77ubuntu1 
│                       │      ├ PkgName         : mailcap 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/mailcap@3.77ubuntu1?arch=all&distro=ub
│                       │      │                  │       untu-26.10 
│                       │      │                  ╰ UID : 1c5fb8b251d0036b 
│                       │      ├ InstalledVersion: 3.77ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-10037 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:56800b1b198669e580f458ad32c97bec2ea819d8281f0b18da75f
│                       │      │                   88f33818968 
│                       │      ├ Title           : openjdk: OpenJDK: Sandbox escape allows arbitrary code
│                       │      │                   execution 
│                       │      ├ Description     : A sandbox escape vulnerability exists in the OpenJDK
│                       │      │                   packages provided in Ubuntu. The .jar MIME handlers
│                       │      │                   installed by these packages execute files marked as
│                       │      │                   executable when the mailcap package is installed. A
│                       │      │                   compromised or malicious sandboxed application with access
│                       │      │                   to the OpenURI portal via xdg-desktop-portal-gtk can write a
│                       │      │                    malicious .jar file to the host file system, set its
│                       │      │                   executable bit, and trigger the handler to execute arbitrary
│                       │      │                    code outside of the sandbox environment. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-20 
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 8.8 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-10037 
│                       │      │                  ├ [1]: https://bugs.launchpad.net/ubuntu/+source/openjdk-25/+
│                       │      │                  │      bug/2153100 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-10037 
│                       │      │                  ├ [3]: https://ubuntu.com/security/notices/USN-8518-1 
│                       │      │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-10037 
│                       │      ├ PublishedDate   : 2026-07-08T22:17:12.5Z 
│                       │      ╰ LastModifiedDate: 2026-10-25T17:10:00.197Z 
│                       ├ [68] ╭ VulnerabilityID : CVE-2026-120667 
│                       │      ├ PkgID           : openssl@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : 1bddc045dbd73bfd 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120667 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:b036181d2fdf4dcadcbf47a960b4c7971d56d3eeed9f0cabfb26d
│                       │      │                   ce6157a321c 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via heap buffer overflow
│                       │      │                    during ASN.1 re-encoding 
│                       │      ├ Description     : Issue summary: An application that parses a maliciously
│                       │      │                   crafted DER CRL,
│                       │      │                   certificate or CSR from a buffer larger than 4 GiB may
│                       │      │                   trigger a heap buffer
│                       │      │                   overflow when OpenSSL re-encodes the item's cached
│                       │      │                   encoding.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who supplies a crafted CRL,
│                       │      │                   certificate or CSR to
│                       │      │                   an application that parses untrusted DER from a buffer
│                       │      │                   larger than 4 GiB
│                       │      │                   causes a heap out-of-bounds write of attacker-controlled
│                       │      │                   data, crashing the
│                       │      │                   process: Denial of Service.
│                       │      │                   CWE: CWE-787: Out-of-bounds Write
│                       │      │                   Description: ASN1_item_i2d() encodes an item in two passes,
│                       │      │                   sizing the buffer
│                       │      │                   first and writing it second. For an item with a cached DER
│                       │      │                   encoding,
│                       │      │                   ossl_asn1_enc_restore() reports that length through an int
│                       │      │                   while copying the
│                       │      │                   full long. A cached encoding longer than INT_MAX is reported
│                       │      │                    truncated, so the
│                       │      │                   caller allocates a small buffer and the second pass copies
│                       │      │                   the whole span into
│                       │      │                   it.
│                       │      │                   The cache is kept for the signed parts of CRLs, certificates
│                       │      │                    and CSRs. Parsing
│                       │      │                   a CRL reaches it: d2i_X509_CRL() fingerprints the CRL and
│                       │      │                   re-encodes that
│                       │      │                   part, and a CRL inside PKCS#7 or CMS triggers it when the
│                       │      │                   container is parsed.
│                       │      │                   Certificates reach it at the first X509_verify() or
│                       │      │                   extension-cache
│                       │      │                   fingerprint, CSRs at X509_REQ_verify(). The attacker must
│                       │      │                   supply a DER object
│                       │      │                   whose signed part spans more than 2^32 bytes from a buffer
│                       │      │                   of at least 4 GiB,
│                       │      │                   on a platform with a 64-bit long. TLS, the HTTP CRL fetch,
│                       │      │                   the BIO, PEM,
│                       │      │                   decoder and store readers cap input below 4 GiB.
│                       │      │                   The oversized copy runs off the end of the heap mapping and
│                       │      │                   the process dies.
│                       │      │                   Nothing is read out of bounds or returned to the attacker,
│                       │      │                   and the fixed
│                       │      │                   overrun size leaves no partial overwrite to steer.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120667 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/8257d58a4203
│                       │      │                  │      3fd7ea4cc439cddcb0c71a879d47 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/e70e09fbecc5
│                       │      │                  │      c1dc2dd159cb63216bf06318e579 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-120667 
│                       │      │                  ├ [4]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-120667 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.51Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [69] ╭ VulnerabilityID : CVE-2026-123780 
│                       │      ├ PkgID           : openssl@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl@4.0.3-1ubuntu1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : 1bddc045dbd73bfd 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-123780 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:da27a46c1ebc3ab6ce629058a08e9b949ddabe3ded984c65d6cc7
│                       │      │                   1c80e9a6c93 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via memory exhaustion
│                       │      │                   from repeated ClientHello messages 
│                       │      ├ Description     : Issue summary: A peer that can make an OpenSSL TLS or DTLS
│                       │      │                   server process
│                       │      │                   repeated ClientHellos on the same connection, causes the
│                       │      │                   server to append
│                       │      │                   every message to a per-connection buffer without any limit.
│                       │      │                   This happens even
│                       │      │                   if the server does not use ECH (Encrypted Client Hello)
│                       │      │                   support.
│                       │      │                   
│                       │      │                   Impact summary: An unauthenticated peer can exhaust a
│                       │      │                   server's memory by
│                       │      │                   sending ClientHellos that the server retains, causing Denial
│                       │      │                    of Service.
│                       │      │                   Servers in their default configuration are affected,
│                       │      │                   including TLS 1.2 only
│                       │      │                   servers. The attacker must send as much data as is retained,
│                       │      │                    and the memory is
│                       │      │                   released when the connection is freed.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: OpenSSL keeps a per-connection copy of the
│                       │      │                   inner ClientHello so
│                       │      │                   that ECH (Encrypted Client Hello) can confirm the handshake.
│                       │      │                    However,
│                       │      │                   the server appends every ClientHello carrying an
│                       │      │                   encrypted_client_hello
│                       │      │                   extension of type inner to that copy, including ones the
│                       │      │                   server goes on
│                       │      │                   to refuse, and the copy is only freed with the connection.
│                       │      │                   Although ECH is only defined for TLS 1.3, this code runs for
│                       │      │                    every ClientHello
│                       │      │                   a server receives, whether or not the server has an ECH
│                       │      │                   configuration and
│                       │      │                   whether or not it supports TLS 1.3. ECH support is built in
│                       │      │                   by default.
│                       │      │                   Any peer that can make a server read one ClientHello after
│                       │      │                   another on the same
│                       │      │                   connection therefore controls how much memory that
│                       │      │                   connection holds. By
│                       │      │                   default a TLS 1.2 or DTLS 1.2 server refuses a
│                       │      │                   client-initiated renegotiation
│                       │      │                   with a warning alert and keeps the connection open, so a
│                       │      │                   client that has
│                       │      │                   completed a handshake can repeat this indefinitely. A DTLS
│                       │      │                   server doing cookie
│                       │      │                   exchange (as openssl s_server -dtls does, and as a DTLS
│                       │      │                   listener created with
│                       │      │                   SSL_new_listener() does by default in OpenSSL 4.1) reads
│                       │      │                   ClientHellos the same
│                       │      │                   way before the peer's address is validated, as does a TLS
│                       │      │                   1.3 server that
│                       │      │                   calls SSL_stateless() repeatedly on one SSL object. Servers
│                       │      │                   using
│                       │      │                   DTLSv1_listen() are not affected by the cookie exchange
│                       │      │                   path, but are affected
│                       │      │                   through renegotiation.
│                       │      │                   Each ClientHello can add up to about 128 KB. The attacker
│                       │      │                   must send as much
│                       │      │                   data as the server retains, so there is no amplification,
│                       │      │                   and the memory is
│                       │      │                   freed when the application frees the connection. Because a
│                       │      │                   single connection
│                       │      │                   can grow without limit and servers in their default
│                       │      │                   configuration are
│                       │      │                   affected, this issue was assessed as Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-123780 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/467a4a7f6095
│                       │      │                  │      e65eb9925b64493073063c62f03f 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/e268c987b15c
│                       │      │                  │      19e01dfb9151fe2083c61be87e40 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-123780 
│                       │      │                  ├ [4]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-123780 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:22.563Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [70] ╭ VulnerabilityID : CVE-2026-120667 
│                       │      ├ PkgID           : openssl-provider-legacy@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl-provider-legacy 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl-provider-legacy@4.0.3-1ubuntu1
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8d1417118c68e7ad 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120667 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:63644fa0e9baad9e8f683eeb441e7ee5328777f6efe445c6f671b
│                       │      │                   4982ab83de8 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via heap buffer overflow
│                       │      │                    during ASN.1 re-encoding 
│                       │      ├ Description     : Issue summary: An application that parses a maliciously
│                       │      │                   crafted DER CRL,
│                       │      │                   certificate or CSR from a buffer larger than 4 GiB may
│                       │      │                   trigger a heap buffer
│                       │      │                   overflow when OpenSSL re-encodes the item's cached
│                       │      │                   encoding.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who supplies a crafted CRL,
│                       │      │                   certificate or CSR to
│                       │      │                   an application that parses untrusted DER from a buffer
│                       │      │                   larger than 4 GiB
│                       │      │                   causes a heap out-of-bounds write of attacker-controlled
│                       │      │                   data, crashing the
│                       │      │                   process: Denial of Service.
│                       │      │                   CWE: CWE-787: Out-of-bounds Write
│                       │      │                   Description: ASN1_item_i2d() encodes an item in two passes,
│                       │      │                   sizing the buffer
│                       │      │                   first and writing it second. For an item with a cached DER
│                       │      │                   encoding,
│                       │      │                   ossl_asn1_enc_restore() reports that length through an int
│                       │      │                   while copying the
│                       │      │                   full long. A cached encoding longer than INT_MAX is reported
│                       │      │                    truncated, so the
│                       │      │                   caller allocates a small buffer and the second pass copies
│                       │      │                   the whole span into
│                       │      │                   it.
│                       │      │                   The cache is kept for the signed parts of CRLs, certificates
│                       │      │                    and CSRs. Parsing
│                       │      │                   a CRL reaches it: d2i_X509_CRL() fingerprints the CRL and
│                       │      │                   re-encodes that
│                       │      │                   part, and a CRL inside PKCS#7 or CMS triggers it when the
│                       │      │                   container is parsed.
│                       │      │                   Certificates reach it at the first X509_verify() or
│                       │      │                   extension-cache
│                       │      │                   fingerprint, CSRs at X509_REQ_verify(). The attacker must
│                       │      │                   supply a DER object
│                       │      │                   whose signed part spans more than 2^32 bytes from a buffer
│                       │      │                   of at least 4 GiB,
│                       │      │                   on a platform with a 64-bit long. TLS, the HTTP CRL fetch,
│                       │      │                   the BIO, PEM,
│                       │      │                   decoder and store readers cap input below 4 GiB.
│                       │      │                   The oversized copy runs off the end of the heap mapping and
│                       │      │                   the process dies.
│                       │      │                   Nothing is read out of bounds or returned to the attacker,
│                       │      │                   and the fixed
│                       │      │                   overrun size leaves no partial overwrite to steer.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120667 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/8257d58a4203
│                       │      │                  │      3fd7ea4cc439cddcb0c71a879d47 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/e70e09fbecc5
│                       │      │                  │      c1dc2dd159cb63216bf06318e579 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-120667 
│                       │      │                  ├ [4]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-120667 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.51Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [71] ╭ VulnerabilityID : CVE-2026-123780 
│                       │      ├ PkgID           : openssl-provider-legacy@4.0.3-1ubuntu1 
│                       │      ├ PkgName         : openssl-provider-legacy 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/openssl-provider-legacy@4.0.3-1ubuntu1
│                       │      │                  │       ?arch=amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 8d1417118c68e7ad 
│                       │      ├ InstalledVersion: 4.0.3-1ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-123780 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2f7ecf8e8714f0fc06e6819ce73aa72b1e8ad683a6b6fba6fc6fe
│                       │      │                   7e77048173a 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via memory exhaustion
│                       │      │                   from repeated ClientHello messages 
│                       │      ├ Description     : Issue summary: A peer that can make an OpenSSL TLS or DTLS
│                       │      │                   server process
│                       │      │                   repeated ClientHellos on the same connection, causes the
│                       │      │                   server to append
│                       │      │                   every message to a per-connection buffer without any limit.
│                       │      │                   This happens even
│                       │      │                   if the server does not use ECH (Encrypted Client Hello)
│                       │      │                   support.
│                       │      │                   
│                       │      │                   Impact summary: An unauthenticated peer can exhaust a
│                       │      │                   server's memory by
│                       │      │                   sending ClientHellos that the server retains, causing Denial
│                       │      │                    of Service.
│                       │      │                   Servers in their default configuration are affected,
│                       │      │                   including TLS 1.2 only
│                       │      │                   servers. The attacker must send as much data as is retained,
│                       │      │                    and the memory is
│                       │      │                   released when the connection is freed.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: OpenSSL keeps a per-connection copy of the
│                       │      │                   inner ClientHello so
│                       │      │                   that ECH (Encrypted Client Hello) can confirm the handshake.
│                       │      │                    However,
│                       │      │                   the server appends every ClientHello carrying an
│                       │      │                   encrypted_client_hello
│                       │      │                   extension of type inner to that copy, including ones the
│                       │      │                   server goes on
│                       │      │                   to refuse, and the copy is only freed with the connection.
│                       │      │                   Although ECH is only defined for TLS 1.3, this code runs for
│                       │      │                    every ClientHello
│                       │      │                   a server receives, whether or not the server has an ECH
│                       │      │                   configuration and
│                       │      │                   whether or not it supports TLS 1.3. ECH support is built in
│                       │      │                   by default.
│                       │      │                   Any peer that can make a server read one ClientHello after
│                       │      │                   another on the same
│                       │      │                   connection therefore controls how much memory that
│                       │      │                   connection holds. By
│                       │      │                   default a TLS 1.2 or DTLS 1.2 server refuses a
│                       │      │                   client-initiated renegotiation
│                       │      │                   with a warning alert and keeps the connection open, so a
│                       │      │                   client that has
│                       │      │                   completed a handshake can repeat this indefinitely. A DTLS
│                       │      │                   server doing cookie
│                       │      │                   exchange (as openssl s_server -dtls does, and as a DTLS
│                       │      │                   listener created with
│                       │      │                   SSL_new_listener() does by default in OpenSSL 4.1) reads
│                       │      │                   ClientHellos the same
│                       │      │                   way before the peer's address is validated, as does a TLS
│                       │      │                   1.3 server that
│                       │      │                   calls SSL_stateless() repeatedly on one SSL object. Servers
│                       │      │                   using
│                       │      │                   DTLSv1_listen() are not affected by the cookie exchange
│                       │      │                   path, but are affected
│                       │      │                   through renegotiation.
│                       │      │                   Each ClientHello can add up to about 128 KB. The attacker
│                       │      │                   must send as much
│                       │      │                   data as the server retains, so there is no amplification,
│                       │      │                   and the memory is
│                       │      │                   freed when the application frees the connection. Because a
│                       │      │                   single connection
│                       │      │                   can grow without limit and servers in their default
│                       │      │                   configuration are
│                       │      │                   affected, this issue was assessed as Moderate severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-123780 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/467a4a7f6095
│                       │      │                  │      e65eb9925b64493073063c62f03f 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/e268c987b15c
│                       │      │                  │      19e01dfb9151fe2083c61be87e40 
│                       │      │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-123780 
│                       │      │                  ├ [4]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-123780 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:22.563Z 
│                       │      ╰ LastModifiedDate: 2026-12-02T19:30:17.79Z 
│                       ├ [72] ╭ VulnerabilityID : CVE-2024-56433 
│                       │      ├ PkgID           : passwd@1:4.19.3-2ubuntu2 
│                       │      ├ PkgName         : passwd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/passwd@4.19.3-2ubuntu2?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10&epoch=1 
│                       │      │                  ╰ UID : 3cc7b67bb18a92e8 
│                       │      ├ InstalledVersion: 1:4.19.3-2ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2024-56433 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:de9d99139c764f2b76fbeeb90d3d511010618ba9d169d58e56ea3
│                       │      │                   d8bf63e4dbc 
│                       │      ├ Title           : shadow-utils: Default subordinate ID configuration in
│                       │      │                   /etc/login.defs could lead to compromise 
│                       │      ├ Description     : shadow-utils (aka shadow) 4.4 through 4.17.0 establishes a
│                       │      │                   default /etc/subuid behavior (e.g., uid 100000 through
│                       │      │                   165535 for the first user account) that can realistically
│                       │      │                   conflict with the uids of users defined on locally
│                       │      │                   administered networks, potentially leading to account
│                       │      │                   takeover, e.g., by leveraging newuidmap for access to an NFS
│                       │      │                    home directory (or same-host resources in the case of
│                       │      │                   remote logins by these local network users). NOTE: it may
│                       │      │                   also be argued that system administrators should not have
│                       │      │                   assigned uids, within local networks, that are within the
│                       │      │                   range that can occur in /etc/subuid. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-1188 
│                       │      ├ VendorSeverity   ╭ alma       : 1 
│                       │      │                  ├ azure      : 1 
│                       │      │                  ├ oracle-oval: 1 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 1 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.6 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2025:20559 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2024-56433 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2334165 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/show_bug.cgi?id=2334165 
│                       │      │                  ├ [4] : https://cert-portal.siemens.com/productcert/html/ssa-
│                       │      │                  │       398330.html 
│                       │      │                  ├ [5] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [6] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       24-56433 
│                       │      │                  ├ [7] : https://errata.almalinux.org/9/ALSA-2025-20559.html 
│                       │      │                  ├ [8] : https://errata.rockylinux.org/RLSA-2025:20559 
│                       │      │                  ├ [9] : https://github.com/shadow-maint/shadow/blob/e2512d574
│                       │      │                  │       1d4a44bdd81a8c2d0029b6222728cf0/etc/login.defs#L238-L
│                       │      │                  │       241 
│                       │      │                  ├ [10]: https://github.com/shadow-maint/shadow/issues/1157 
│                       │      │                  ├ [11]: https://github.com/shadow-maint/shadow/releases/tag/4.4 
│                       │      │                  ├ [12]: https://linux.oracle.com/cve/CVE-2024-56433.html 
│                       │      │                  ├ [13]: https://linux.oracle.com/errata/ELSA-2025-20559-0.html 
│                       │      │                  ├ [14]: https://nvd.nist.gov/vuln/detail/CVE-2024-56433 
│                       │      │                  ╰ [15]: https://www.cve.org/CVERecord?id=CVE-2024-56433 
│                       │      ├ PublishedDate   : 2024-12-26T09:15:07.267Z 
│                       │      ╰ LastModifiedDate: 2026-10-15T01:19:16.297Z 
│                       ├ [73] ╭ VulnerabilityID : CVE-2026-15534 
│                       │      ├ PkgID           : perl@5.42.3-1ubuntu0.1 
│                       │      ├ PkgName         : perl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/perl@5.42.3-1ubuntu0.1?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : aeb2a0959da5456a 
│                       │      ├ InstalledVersion: 5.42.3-1ubuntu0.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-15534 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:00837d03a59ce02c385aa464b6a4351786bee02bc301877b0efab
│                       │      │                   d23c88e07ec 
│                       │      ├ Title           : perl: Perl: Arbitrary code execution via out-of-bounds
│                       │      │                   memory access in regular expression engine. 
│                       │      ├ Description     : Perl versions through 5.45.1 have out-of-bounds heap reads
│                       │      │                   and writes during regular expression matching via an
│                       │      │                   undersized superlinear cache in S_regmatch.
│                       │      │                   
│                       │      │                   The regex engine's superlinear cache holds one bit per
│                       │      │                   subject position for each participating WHILEM node, so the
│                       │      │                   bit count is the subject length plus one times the number of
│                       │      │                    nodes. Nothing checks that product for positive overflow of
│                       │      │                    the signed 32-bit count: a 286331153 byte subject matched
│                       │      │                   against a pattern with 15 participating nodes stores the
│                       │      │                   count as 14, leaving a two byte cache. The cache is then
│                       │      │                   indexed from the real match position and node number, so
│                       │      │                   reads go past the end of the allocation, and on failure
│                       │      │                   CACHEsayNO sets a bit past it.
│                       │      │                   A caller that matches an attacker controlled subject of this
│                       │      │                    size against a pattern of this shape can crash the process
│                       │      │                   or corrupt heap memory. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-125 
│                       │      │                  ├ [1]: CWE-190 
│                       │      │                  ╰ [2]: CWE-787 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ photon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.7 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/08/09/12 
│                       │      │                  ├ [1]: http://www.openwall.com/lists/oss-security/2026/08/09/13 
│                       │      │                  ├ [2]: https://access.redhat.com/security/cve/CVE-2026-15534 
│                       │      │                  ├ [3]: https://github.com/Perl/perl5/commit/54cf3d44cbbedd17d
│                       │      │                  │      774e9a37921963e8fd5d0cb.patch 
│                       │      │                  ├ [4]: https://github.com/Perl/perl5/commit/568e6fd238867bb9e
│                       │      │                  │      99fa3f47cba3169009239e0.patch 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-15534 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-8736-1 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-8736-2 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-15534 
│                       │      ├ PublishedDate   : 2026-08-09T18:16:42.8Z 
│                       │      ╰ LastModifiedDate: 2026-10-23T20:10:00.16Z 
│                       ├ [74] ╭ VulnerabilityID : CVE-2026-15534 
│                       │      ├ PkgID           : perl-base@5.42.3-1ubuntu0.1 
│                       │      ├ PkgName         : perl-base 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/perl-base@5.42.3-1ubuntu0.1?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : ab266d41469c41a7 
│                       │      ├ InstalledVersion: 5.42.3-1ubuntu0.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-15534 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:3d448e8c35e6c09fed345430de77a89a44b51132fe1a9db35744e
│                       │      │                   4d63561a0ec 
│                       │      ├ Title           : perl: Perl: Arbitrary code execution via out-of-bounds
│                       │      │                   memory access in regular expression engine. 
│                       │      ├ Description     : Perl versions through 5.45.1 have out-of-bounds heap reads
│                       │      │                   and writes during regular expression matching via an
│                       │      │                   undersized superlinear cache in S_regmatch.
│                       │      │                   
│                       │      │                   The regex engine's superlinear cache holds one bit per
│                       │      │                   subject position for each participating WHILEM node, so the
│                       │      │                   bit count is the subject length plus one times the number of
│                       │      │                    nodes. Nothing checks that product for positive overflow of
│                       │      │                    the signed 32-bit count: a 286331153 byte subject matched
│                       │      │                   against a pattern with 15 participating nodes stores the
│                       │      │                   count as 14, leaving a two byte cache. The cache is then
│                       │      │                   indexed from the real match position and node number, so
│                       │      │                   reads go past the end of the allocation, and on failure
│                       │      │                   CACHEsayNO sets a bit past it.
│                       │      │                   A caller that matches an attacker controlled subject of this
│                       │      │                    size against a pattern of this shape can crash the process
│                       │      │                   or corrupt heap memory. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-125 
│                       │      │                  ├ [1]: CWE-190 
│                       │      │                  ╰ [2]: CWE-787 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ photon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.7 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/08/09/12 
│                       │      │                  ├ [1]: http://www.openwall.com/lists/oss-security/2026/08/09/13 
│                       │      │                  ├ [2]: https://access.redhat.com/security/cve/CVE-2026-15534 
│                       │      │                  ├ [3]: https://github.com/Perl/perl5/commit/54cf3d44cbbedd17d
│                       │      │                  │      774e9a37921963e8fd5d0cb.patch 
│                       │      │                  ├ [4]: https://github.com/Perl/perl5/commit/568e6fd238867bb9e
│                       │      │                  │      99fa3f47cba3169009239e0.patch 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-15534 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-8736-1 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-8736-2 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-15534 
│                       │      ├ PublishedDate   : 2026-08-09T18:16:42.8Z 
│                       │      ╰ LastModifiedDate: 2026-10-23T20:10:00.16Z 
│                       ├ [75] ╭ VulnerabilityID : CVE-2026-15534 
│                       │      ├ PkgID           : perl-modules-5.42@5.42.3-1ubuntu0.1 
│                       │      ├ PkgName         : perl-modules-5.42 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/perl-modules-5.42@5.42.3-1ubuntu0.1?ar
│                       │      │                  │       ch=all&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d3751c2c00e1a062 
│                       │      ├ InstalledVersion: 5.42.3-1ubuntu0.1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-15534 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:28ec656d94c81e767dc08dc33c737847f8f749324560401488d3b
│                       │      │                   3ebca032f99 
│                       │      ├ Title           : perl: Perl: Arbitrary code execution via out-of-bounds
│                       │      │                   memory access in regular expression engine. 
│                       │      ├ Description     : Perl versions through 5.45.1 have out-of-bounds heap reads
│                       │      │                   and writes during regular expression matching via an
│                       │      │                   undersized superlinear cache in S_regmatch.
│                       │      │                   
│                       │      │                   The regex engine's superlinear cache holds one bit per
│                       │      │                   subject position for each participating WHILEM node, so the
│                       │      │                   bit count is the subject length plus one times the number of
│                       │      │                    nodes. Nothing checks that product for positive overflow of
│                       │      │                    the signed 32-bit count: a 286331153 byte subject matched
│                       │      │                   against a pattern with 15 participating nodes stores the
│                       │      │                   count as 14, leaving a two byte cache. The cache is then
│                       │      │                   indexed from the real match position and node number, so
│                       │      │                   reads go past the end of the allocation, and on failure
│                       │      │                   CACHEsayNO sets a bit past it.
│                       │      │                   A caller that matches an attacker controlled subject of this
│                       │      │                    size against a pattern of this shape can crash the process
│                       │      │                   or corrupt heap memory. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-125 
│                       │      │                  ├ [1]: CWE-190 
│                       │      │                  ╰ [2]: CWE-787 
│                       │      ├ VendorSeverity   ╭ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ photon: 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.7 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/08/09/12 
│                       │      │                  ├ [1]: http://www.openwall.com/lists/oss-security/2026/08/09/13 
│                       │      │                  ├ [2]: https://access.redhat.com/security/cve/CVE-2026-15534 
│                       │      │                  ├ [3]: https://github.com/Perl/perl5/commit/54cf3d44cbbedd17d
│                       │      │                  │      774e9a37921963e8fd5d0cb.patch 
│                       │      │                  ├ [4]: https://github.com/Perl/perl5/commit/568e6fd238867bb9e
│                       │      │                  │      99fa3f47cba3169009239e0.patch 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-15534 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-8736-1 
│                       │      │                  ├ [7]: https://ubuntu.com/security/notices/USN-8736-2 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-15534 
│                       │      ├ PublishedDate   : 2026-08-09T18:16:42.8Z 
│                       │      ╰ LastModifiedDate: 2026-10-23T20:10:00.16Z 
│                       ├ [76] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd@261.3-0ubuntu3?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : a89cf99ad37d0661 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8ed6481ec4084a365f6b5e0c9873f02b9fa5105900c5e77a7bd15
│                       │      │                   b7eae9296c9 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [77] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd@261.3-0ubuntu3?arch=amd64&dist
│                       │      │                  │       ro=ubuntu-26.10 
│                       │      │                  ╰ UID : a89cf99ad37d0661 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2c67e9aa654ae6c3da5ef798089cab83b1f2107f0c688170424e2
│                       │      │                   240ee4f6b8c 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [78] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-cryptsetup@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-cryptsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-cryptsetup@261.3-0ubuntu3?arch
│                       │      │                  │       =amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 51384b162469d943 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d1cda0b76693c4766d0e39006e4cbcf56e69f2d30f2f08ca315fd
│                       │      │                   fb62b14457f 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [79] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-cryptsetup@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-cryptsetup 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-cryptsetup@261.3-0ubuntu3?arch
│                       │      │                  │       =amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 51384b162469d943 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:d2f0803da774e1b503c2615035cf90395dba71ece76b80296c55a
│                       │      │                   72b37705dfe 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [80] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-resolved@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-resolved 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-resolved@261.3-0ubuntu3?arch=a
│                       │      │                  │       md64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 85c1cd2f4d5be2e 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:f9fbabbe4fa1f39f47ab02820a6dd33e821df40ae1b99620bf475
│                       │      │                   a6556cb58c1 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [81] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-resolved@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-resolved 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-resolved@261.3-0ubuntu3?arch=a
│                       │      │                  │       md64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 85c1cd2f4d5be2e 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2bb2c6fdd2e8fd2a740de0ecad0860242189849f8c03ff4b7c96d
│                       │      │                   957bb0ba5d5 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [82] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-sysv@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-sysv 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-sysv@261.3-0ubuntu3?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fc38e9e705f3b713 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:cd7cee295cedbfb429614b73f21e513d3f64216bb960e5a7ac637
│                       │      │                   dfc7ceb458b 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [83] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-sysv@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-sysv 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-sysv@261.3-0ubuntu3?arch=amd64
│                       │      │                  │       &distro=ubuntu-26.10 
│                       │      │                  ╰ UID : fc38e9e705f3b713 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:af0d116b735527845baa6d8fd6f9e33271e267db7ca9b08f5e8e6
│                       │      │                   d83dde03a20 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [84] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-timesyncd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-timesyncd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-timesyncd@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d9eaedf496ed05cb 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8619bc8299044bf5aa5de2536ed658dd167437dc5f0d301add5fd
│                       │      │                   5667f179c7f 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [85] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-timesyncd@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-timesyncd 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-timesyncd@261.3-0ubuntu3?arch=
│                       │      │                  │       amd64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d9eaedf496ed05cb 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:1c34ed9e700a024e0c8c553740fc7f7d495cde9ee376063c4da08
│                       │      │                   e347626218c 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [86] ╭ VulnerabilityID : CVE-2026-121876 
│                       │      ├ PkgID           : systemd-tpm@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-tpm 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-tpm@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d4f9ccb5d14278cb 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121876 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:cd485166d8aa5de9e92055c92e39390e6f0a904a9959cd3a6b3f3
│                       │      │                   d7faeb59624 
│                       │      ├ Title           : sandboxed-containers: kernel: systemd-gpt-auto-generator:
│                       │      │                   Guest Data Leakage in Confidential Computing (Sandboxed
│                       │      │                   Containers) 
│                       │      ├ Description     : A flaw was found in the interaction between
│                       │      │                   systemd-gpt-auto-generator and 
│                       │      │                   confidential computing guest VM images in OpenShift
│                       │      │                   Sandboxed Containers 
│                       │      │                   (confidential peer pods). systemd-gpt-auto-generator
│                       │      │                   automatically discovers 
│                       │      │                   and mounts GPT partitions by type GUID at boot with no user
│                       │      │                   confirmation. In 
│                       │      │                   the confidential computing threat model, where the
│                       │      │                   host/hypervisor is the 
│                       │      │                   adversary, a malicious host can inject partitions into the
│                       │      │                   guest's virtual 
│                       │      │                   disk. Most critically, injecting a swap partition causes the
│                       │      │                    guest kernel to 
│                       │      │                   page out TEE-encrypted memory to a host-controlled block
│                       │      │                   device, breaking the 
│                       │      │                   confidentiality guarantee of the hardware TEE (AMD SEV-SNP,
│                       │      │                   Intel TDX).
│                       │      │                   
│                       │      │                   The PodVM images use a GPT-partitioned disk with dm-verity
│                       │      │                   on the root 
│                       │      │                   partition. However, the roothash= kernel parameter only
│                       │      │                   disables root 
│                       │      │                   auto-discovery — non-root partitions (swap, /home, /var,
│                       │      │                   /srv, /var/tmp) are 
│                       │      │                   still auto-discovered and mounted. The generator is shipped
│                       │      │                   unmasked in the 
│                       │      │                   RHEL systemd-udev subpackage, and no kernel command line
│                       │      │                   parameter in the 
│                       │      │                   measured UKI addon disables it. Additionally, the PodVM
│                       │      │                   measurement script 
│                       │      │                   captures PCRs 3, 9, 11, and 12, but not PCR 5 (GPT partition
│                       │      │                    table), so 
│                       │      │                   partition table modifications are not detected by remote
│                       │      │                   attestation. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-359 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.9 
│                       │      ├ References       ╭ [0]  : https://access.redhat.com/errata/RHSA-2026:102168 
│                       │      │                  ├ [1]  : https://access.redhat.com/errata/RHSA-2026:104032 
│                       │      │                  ├ [2]  : https://access.redhat.com/errata/RHSA-2026:104044 
│                       │      │                  ├ [3]  : https://access.redhat.com/security/cve/CVE-2026-121876 
│                       │      │                  ├ [4]  : https://bugzilla.redhat.com/2507051 
│                       │      │                  ├ [5]  : https://bugzilla.redhat.com/2507085 
│                       │      │                  ├ [6]  : https://bugzilla.redhat.com/2507186 
│                       │      │                  ├ [7]  : https://bugzilla.redhat.com/2507795 
│                       │      │                  ├ [8]  : https://bugzilla.redhat.com/2513211 
│                       │      │                  ├ [9]  : https://bugzilla.redhat.com/2516250 
│                       │      │                  ├ [10] : https://bugzilla.redhat.com/2516417 
│                       │      │                  ├ [11] : https://bugzilla.redhat.com/2516430 
│                       │      │                  ├ [12] : https://bugzilla.redhat.com/2516437 
│                       │      │                  ├ [13] : https://bugzilla.redhat.com/2516869 
│                       │      │                  ├ [14] : https://bugzilla.redhat.com/2516878 
│                       │      │                  ├ [15] : https://bugzilla.redhat.com/2516915 
│                       │      │                  ├ [16] : https://bugzilla.redhat.com/2521501 
│                       │      │                  ├ [17] : https://bugzilla.redhat.com/2532164 
│                       │      │                  ├ [18] : https://bugzilla.redhat.com/2532446 
│                       │      │                  ├ [19] : https://bugzilla.redhat.com/2532454 
│                       │      │                  ├ [20] : https://bugzilla.redhat.com/2532459 
│                       │      │                  ├ [21] : https://bugzilla.redhat.com/2536267 
│                       │      │                  ├ [22] : https://bugzilla.redhat.com/2536280 
│                       │      │                  ├ [23] : https://bugzilla.redhat.com/2536295 
│                       │      │                  ├ [24] : https://bugzilla.redhat.com/2536521 
│                       │      │                  ├ [25] : https://bugzilla.redhat.com/2540179 
│                       │      │                  ├ [26] : https://bugzilla.redhat.com/2540228 
│                       │      │                  ├ [27] : https://bugzilla.redhat.com/2540337 
│                       │      │                  ├ [28] : https://bugzilla.redhat.com/2540363 
│                       │      │                  ├ [29] : https://bugzilla.redhat.com/2540411 
│                       │      │                  ├ [30] : https://bugzilla.redhat.com/2540491 
│                       │      │                  ├ [31] : https://bugzilla.redhat.com/2540541 
│                       │      │                  ├ [32] : https://bugzilla.redhat.com/2541010 
│                       │      │                  ├ [33] : https://bugzilla.redhat.com/2546355 
│                       │      │                  ├ [34] : https://bugzilla.redhat.com/2546490 
│                       │      │                  ├ [35] : https://bugzilla.redhat.com/2555002 
│                       │      │                  ├ [36] : https://bugzilla.redhat.com/2558210 
│                       │      │                  ├ [37] : https://bugzilla.redhat.com/2559696 
│                       │      │                  ├ [38] : https://bugzilla.redhat.com/2562676 
│                       │      │                  ├ [39] : https://bugzilla.redhat.com/2565278 
│                       │      │                  ├ [40] : https://bugzilla.redhat.com/2570103 
│                       │      │                  ├ [41] : https://bugzilla.redhat.com/show_bug.cgi?id=2507051 
│                       │      │                  ├ [42] : https://bugzilla.redhat.com/show_bug.cgi?id=2507085 
│                       │      │                  ├ [43] : https://bugzilla.redhat.com/show_bug.cgi?id=2507186 
│                       │      │                  ├ [44] : https://bugzilla.redhat.com/show_bug.cgi?id=2507795 
│                       │      │                  ├ [45] : https://bugzilla.redhat.com/show_bug.cgi?id=2513211 
│                       │      │                  ├ [46] : https://bugzilla.redhat.com/show_bug.cgi?id=2516250 
│                       │      │                  ├ [47] : https://bugzilla.redhat.com/show_bug.cgi?id=2516417 
│                       │      │                  ├ [48] : https://bugzilla.redhat.com/show_bug.cgi?id=2516430 
│                       │      │                  ├ [49] : https://bugzilla.redhat.com/show_bug.cgi?id=2516437 
│                       │      │                  ├ [50] : https://bugzilla.redhat.com/show_bug.cgi?id=2516869 
│                       │      │                  ├ [51] : https://bugzilla.redhat.com/show_bug.cgi?id=2516878 
│                       │      │                  ├ [52] : https://bugzilla.redhat.com/show_bug.cgi?id=2516915 
│                       │      │                  ├ [53] : https://bugzilla.redhat.com/show_bug.cgi?id=2521501 
│                       │      │                  ├ [54] : https://bugzilla.redhat.com/show_bug.cgi?id=2532164 
│                       │      │                  ├ [55] : https://bugzilla.redhat.com/show_bug.cgi?id=2532446 
│                       │      │                  ├ [56] : https://bugzilla.redhat.com/show_bug.cgi?id=2532454 
│                       │      │                  ├ [57] : https://bugzilla.redhat.com/show_bug.cgi?id=2532459 
│                       │      │                  ├ [58] : https://bugzilla.redhat.com/show_bug.cgi?id=2536267 
│                       │      │                  ├ [59] : https://bugzilla.redhat.com/show_bug.cgi?id=2536280 
│                       │      │                  ├ [60] : https://bugzilla.redhat.com/show_bug.cgi?id=2536295 
│                       │      │                  ├ [61] : https://bugzilla.redhat.com/show_bug.cgi?id=2536521 
│                       │      │                  ├ [62] : https://bugzilla.redhat.com/show_bug.cgi?id=2540179 
│                       │      │                  ├ [63] : https://bugzilla.redhat.com/show_bug.cgi?id=2540228 
│                       │      │                  ├ [64] : https://bugzilla.redhat.com/show_bug.cgi?id=2540337 
│                       │      │                  ├ [65] : https://bugzilla.redhat.com/show_bug.cgi?id=2540363 
│                       │      │                  ├ [66] : https://bugzilla.redhat.com/show_bug.cgi?id=2540411 
│                       │      │                  ├ [67] : https://bugzilla.redhat.com/show_bug.cgi?id=2540491 
│                       │      │                  ├ [68] : https://bugzilla.redhat.com/show_bug.cgi?id=2540541 
│                       │      │                  ├ [69] : https://bugzilla.redhat.com/show_bug.cgi?id=2541010 
│                       │      │                  ├ [70] : https://bugzilla.redhat.com/show_bug.cgi?id=2546355 
│                       │      │                  ├ [71] : https://bugzilla.redhat.com/show_bug.cgi?id=2546490 
│                       │      │                  ├ [72] : https://bugzilla.redhat.com/show_bug.cgi?id=2555002 
│                       │      │                  ├ [73] : https://bugzilla.redhat.com/show_bug.cgi?id=2558210 
│                       │      │                  ├ [74] : https://bugzilla.redhat.com/show_bug.cgi?id=2559696 
│                       │      │                  ├ [75] : https://bugzilla.redhat.com/show_bug.cgi?id=2562676 
│                       │      │                  ├ [76] : https://bugzilla.redhat.com/show_bug.cgi?id=2565278 
│                       │      │                  ├ [77] : https://bugzilla.redhat.com/show_bug.cgi?id=2570103 
│                       │      │                  ├ [78] : https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [79] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-121876 
│                       │      │                  ├ [80] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64313 
│                       │      │                  ├ [81] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64458 
│                       │      │                  ├ [82] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64491 
│                       │      │                  ├ [83] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-64549 
│                       │      │                  ├ [84] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-68148 
│                       │      │                  ├ [85] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72053 
│                       │      │                  ├ [86] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72084 
│                       │      │                  ├ [87] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72220 
│                       │      │                  ├ [88] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72242 
│                       │      │                  ├ [89] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72499 
│                       │      │                  ├ [90] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-72500 
│                       │      │                  ├ [91] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74316 
│                       │      │                  ├ [92] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-74637 
│                       │      │                  ├ [93] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89545 
│                       │      │                  ├ [94] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89700 
│                       │      │                  ├ [95] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89708 
│                       │      │                  ├ [96] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-89713 
│                       │      │                  ├ [97] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90102 
│                       │      │                  ├ [98] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90255 
│                       │      │                  ├ [99] : https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-90347 
│                       │      │                  ├ [100]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-92495 
│                       │      │                  ├ [101]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93221 
│                       │      │                  ├ [102]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93224 
│                       │      │                  ├ [103]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93250 
│                       │      │                  ├ [104]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93283 
│                       │      │                  ├ [105]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93800 
│                       │      │                  ├ [106]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-93813 
│                       │      │                  ├ [107]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97415 
│                       │      │                  ├ [108]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-97528 
│                       │      │                  ├ [109]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98232 
│                       │      │                  ├ [110]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98281 
│                       │      │                  ├ [111]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-98549 
│                       │      │                  ├ [112]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99064 
│                       │      │                  ├ [113]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99167 
│                       │      │                  ├ [114]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99227 
│                       │      │                  ├ [115]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2
│                       │      │                  │        026-99288 
│                       │      │                  ├ [116]: https://errata.almalinux.org/10/ALSA-2026-102168.html 
│                       │      │                  ├ [117]: https://errata.rockylinux.org/RLSA-2026:102168 
│                       │      │                  ├ [118]: https://linux.oracle.com/cve/CVE-2026-121876.html 
│                       │      │                  ├ [119]: https://linux.oracle.com/errata/ELSA-2026-102168.html 
│                       │      │                  ├ [120]: https://nvd.nist.gov/vuln/detail/CVE-2026-121876 
│                       │      │                  ╰ [121]: https://www.cve.org/CVERecord?id=CVE-2026-121876 
│                       │      ├ PublishedDate   : 2026-11-12T17:17:29.04Z 
│                       │      ╰ LastModifiedDate: 2026-11-27T13:17:21.74Z 
│                       ├ [87] ╭ VulnerabilityID : CVE-2026-40228 
│                       │      ├ PkgID           : systemd-tpm@261.3-0ubuntu3 
│                       │      ├ PkgName         : systemd-tpm 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/systemd-tpm@261.3-0ubuntu3?arch=amd64&
│                       │      │                  │       distro=ubuntu-26.10 
│                       │      │                  ╰ UID : d4f9ccb5d14278cb 
│                       │      ├ InstalledVersion: 261.3-0ubuntu3 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-40228 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:b883d147671e453c4503066ef1b70789cb948414cb64c40cb07cb
│                       │      │                   1d96e2efb49 
│                       │      ├ Title           : systemd: systemd-journald: Unintended output to user
│                       │      │                   terminals via logger command 
│                       │      ├ Description     : In systemd 259, systemd-journald can send ANSI escape
│                       │      │                   sequences to the terminals of arbitrary users when a "logger
│                       │      │                    -p emerg" command is executed, if ForwardToWall=yes is
│                       │      │                   set. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-669 
│                       │      ├ VendorSeverity   ╭ nvd   : 1 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 3.3 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 2.9 
│                       │      ├ References       ╭ [0]: http://www.openwall.com/lists/oss-security/2026/05/05/1 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-40228 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-40228 
│                       │      │                  ├ [3]: https://www.cve.org/CVERecord?id=CVE-2026-40228 
│                       │      │                  ╰ [4]: https://www.openwall.com/lists/oss-security/2026/04/08/1 
│                       │      ├ PublishedDate   : 2026-04-10T16:16:33.753Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T10:44:53.31Z 
│                       ├ [88] ╭ VulnerabilityID : CVE-2026-18477 
│                       │      ├ PkgID           : tar@1.35+dfsg-5ubuntu1 
│                       │      ├ PkgName         : tar 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/tar@1.35%2Bdfsg-5ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 44fb156c8aa724a2 
│                       │      ├ InstalledVersion: 1.35+dfsg-5ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-18477 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:8ef437e8a595e9efa586a2e1e76ca9a66b6e4d82ce94e7707abee
│                       │      │                   bd93328bdc8 
│                       │      ├ Title           : tar: tar: TOCTOU in incremental dumpdir 'X' rename handling
│                       │      │                   allows restore path escape 
│                       │      ├ Description     : A TOCTOU (Time-of-Check Time-of-Use) vulnerability in GNU
│                       │      │                   tar's incremental dumpdir 'X' rename handling allows a local
│                       │      │                    attacker with write access to a directory being backed up
│                       │      │                   to influence the restore process if the attacker has access
│                       │      │                   to the system where the restore is being performed. During
│                       │      │                   restoration, files or directories may be created, renamed or
│                       │      │                    overwritten outside the intended extraction directory. This
│                       │      │                    could lead to unauthorized file modification or, in some
│                       │      │                   cases, privilege escalation. Exploitation does not require
│                       │      │                   the attacker to modify or craft the archive, and standard
│                       │      │                   backup and restore workflows—including extracting into a
│                       │      │                   newly created directory without using the -P option do not
│                       │      │                   mitigate the issue. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-367 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 4.4 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:U/C:N/I:H
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:49361 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:61581 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:61586 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:61783 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:66018 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:70390 
│                       │      │                  ├ [6] : https://access.redhat.com/security/cve/CVE-2026-18477 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2379592 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2455360 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2509735 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2509843 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2455360 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2509735 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2509843 
│                       │      │                  ├ [14]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-18477 
│                       │      │                  ├ [16]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-18508 
│                       │      │                  ├ [17]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-5704 
│                       │      │                  ├ [18]: https://errata.almalinux.org/8/ALSA-2026-70390.html 
│                       │      │                  ├ [19]: https://errata.rockylinux.org/RLSA-2026:61581 
│                       │      │                  ├ [20]: https://linux.oracle.com/cve/CVE-2026-18477.html 
│                       │      │                  ├ [21]: https://linux.oracle.com/errata/ELSA-2026-70390.html 
│                       │      │                  ├ [22]: https://nvd.nist.gov/vuln/detail/CVE-2026-18477 
│                       │      │                  ╰ [23]: https://www.cve.org/CVERecord?id=CVE-2026-18477 
│                       │      ├ PublishedDate   : 2026-08-03T17:16:33.897Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T20:17:52.39Z 
│                       ├ [89] ╭ VulnerabilityID : CVE-2026-18508 
│                       │      ├ PkgID           : tar@1.35+dfsg-5ubuntu1 
│                       │      ├ PkgName         : tar 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/tar@1.35%2Bdfsg-5ubuntu1?arch=amd64&di
│                       │      │                  │       stro=ubuntu-26.10 
│                       │      │                  ╰ UID : 44fb156c8aa724a2 
│                       │      ├ InstalledVersion: 1.35+dfsg-5ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-18508 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:e36934f8b76d5baccb9402dbe49738dd378a891c163c540d0ca1f
│                       │      │                   9ca091b14d5 
│                       │      ├ Title           : tar: tar: --one-top-level hardlink targets not confined to
│                       │      │                   top-level directory enabling arbitrary file overwrite 
│                       │      ├ Description     : A flaw was found in GNU tar. When extracting an archive with
│                       │      │                    the --one-top-level option, hardlink targets are not
│                       │      │                   confined to the designated top-level directory and may
│                       │      │                   resolve relative to the extraction working directory. A
│                       │      │                   crafted archive can create hardlinks that escape the
│                       │      │                   intended boundary and, when combined with a preexisting
│                       │      │                   symbolic link under the working directory, may allow writing
│                       │      │                    outside that boundary during a single extraction. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-59 
│                       │      ├ VendorSeverity   ╭ alma       : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 4.4 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 4.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:50807 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:61581 
│                       │      │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:61586 
│                       │      │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:61783 
│                       │      │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:66018 
│                       │      │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:70390 
│                       │      │                  ├ [6] : https://access.redhat.com/security/cve/CVE-2026-18508 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2379592 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2455360 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2509735 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2509843 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/show_bug.cgi?id=2455360 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2509735 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2509843 
│                       │      │                  ├ [14]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [15]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-18477 
│                       │      │                  ├ [16]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-18508 
│                       │      │                  ├ [17]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-5704 
│                       │      │                  ├ [18]: https://errata.almalinux.org/8/ALSA-2026-70390.html 
│                       │      │                  ├ [19]: https://errata.rockylinux.org/RLSA-2026:61581 
│                       │      │                  ├ [20]: https://linux.oracle.com/cve/CVE-2026-18508.html 
│                       │      │                  ├ [21]: https://linux.oracle.com/errata/ELSA-2026-70390.html 
│                       │      │                  ├ [22]: https://nvd.nist.gov/vuln/detail/CVE-2026-18508 
│                       │      │                  ╰ [23]: https://www.cve.org/CVERecord?id=CVE-2026-18508 
│                       │      ├ PublishedDate   : 2026-08-03T16:16:28.387Z 
│                       │      ╰ LastModifiedDate: 2026-11-05T20:17:52.95Z 
│                       ├ [90] ╭ VulnerabilityID : CVE-2021-39920 
│                       │      ├ PkgID           : tshark@4.6.6-2build1 
│                       │      ├ PkgName         : tshark 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/tshark@4.6.6-2build1?arch=amd64&distro
│                       │      │                  │       =ubuntu-26.10 
│                       │      │                  ╰ UID : 7c62b31e95feb4b1 
│                       │      ├ InstalledVersion: 4.6.6-2build1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2021-39920 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:22ebf003e3575d9c257d2eff389453778df84be70b24e100f1c87
│                       │      │                   ef40bf9ab08 
│                       │      ├ Title           : wireshark: IPPUSB dissector crash 
│                       │      ├ Description     : NULL pointer exception in the IPPUSB dissector in Wireshark
│                       │      │                   3.4.0 to 3.4.9 allows denial of service via packet injection
│                       │      │                    or crafted capture file 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ cbl-mariner: 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V2Vector: AV:N/AC:L/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 5 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2021-39920 
│                       │      │                  ├ [1]: https://gitlab.com/gitlab-org/cves/-/blob/master/2021/
│                       │      │                  │      CVE-2021-39920.json 
│                       │      │                  ├ [2]: https://gitlab.com/wireshark/wireshark/-/issues/17705 
│                       │      │                  ├ [3]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/A6AJFIYIHS3TY
│                       │      │                  │      DD2EBYBJ5KKE52X34BJ/ 
│                       │      │                  ├ [4]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/YEWTIRMC2MFQB
│                       │      │                  │      Z2O5M4CJHJM4JPBHLXH/ 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2021-39920 
│                       │      │                  ├ [6]: https://security.gentoo.org/glsa/202210-04 
│                       │      │                  ├ [7]: https://www.cve.org/CVERecord?id=CVE-2021-39920 
│                       │      │                  ├ [8]: https://www.debian.org/security/2021/dsa-5019 
│                       │      │                  ╰ [9]: https://www.wireshark.org/security/wnpa-sec-2021-15.html 
│                       │      ├ PublishedDate   : 2021-11-18T19:15:08.333Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T04:04:25.67Z 
│                       ├ [91] ╭ VulnerabilityID : CVE-2026-134832 
│                       │      ├ PkgID           : vim@2:9.2.0858-1ubuntu2 
│                       │      ├ PkgName         : vim 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/vim@9.2.0858-1ubuntu2?arch=amd64&distr
│                       │      │                  │       o=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 2c6e513209a948e 
│                       │      ├ InstalledVersion: 2:9.2.0858-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-134832 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:61670dc9f989b27e1c9657b7e89b2a79f6bf6527339d5bea3ead0
│                       │      │                   7a5af7097fb 
│                       │      ├ Title           : vim: vim: Information disclosure via escaped URL in tags file 
│                       │      ├ Description     : Vim 9.2.0405 before 9.2.1352 contains a security bypass
│                       │      │                   vulnerability in expand_tag_fname() that allows attackers to
│                       │      │                    evade 'tagsecure' URL checks by escaping URLs in tags file
│                       │      │                   entries. Attackers can supply a crafted tags file in a
│                       │      │                   cloned repository so that jumping to a tag makes netrw fetch
│                       │      │                    an attacker-controlled URL leaking environment variable
│                       │      │                   values. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-180 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-134832 
│                       │      │                  ├ [1]: https://github.com/vim/vim/blob/v9.2.1351/src/tag.c#L4
│                       │      │                  │      180-L4205 
│                       │      │                  ├ [2]: https://github.com/vim/vim/commit/8da4660cf4068e6812b4
│                       │      │                  │      eacdf78c8b05c7774d9a 
│                       │      │                  ├ [3]: https://github.com/vim/vim/releases/tag/v9.2.1352 
│                       │      │                  ├ [4]: https://github.com/vim/vim/security/advisories/GHSA-j6
│                       │      │                  │      wv-2276-36jq 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-134832 
│                       │      │                  ├ [6]: https://www.cve.org/CVERecord?id=CVE-2026-134832 
│                       │      │                  ╰ [7]: https://www.vulncheck.com/advisories/vim-9.2.0405-befo
│                       │      │                         re-9.2.1352-tagsecure-bypass-via-escaped-url-in-tags-f
│                       │      │                         ile 
│                       │      ├ PublishedDate   : 2026-11-22T22:17:38.593Z 
│                       │      ╰ LastModifiedDate: 2026-11-28T03:17:02.94Z 
│                       ├ [92] ╭ VulnerabilityID : CVE-2026-134832 
│                       │      ├ PkgID           : vim-common@2:9.2.0858-1ubuntu2 
│                       │      ├ PkgName         : vim-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/vim-common@9.2.0858-1ubuntu2?arch=all&
│                       │      │                  │       distro=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 5547df5d7ddcfae7 
│                       │      ├ InstalledVersion: 2:9.2.0858-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-134832 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:c3026e1877a1ccf2eaee335e9dde6ed4a473e79ffa330300368b6
│                       │      │                   bc811644fda 
│                       │      ├ Title           : vim: vim: Information disclosure via escaped URL in tags file 
│                       │      ├ Description     : Vim 9.2.0405 before 9.2.1352 contains a security bypass
│                       │      │                   vulnerability in expand_tag_fname() that allows attackers to
│                       │      │                    evade 'tagsecure' URL checks by escaping URLs in tags file
│                       │      │                   entries. Attackers can supply a crafted tags file in a
│                       │      │                   cloned repository so that jumping to a tag makes netrw fetch
│                       │      │                    an attacker-controlled URL leaking environment variable
│                       │      │                   values. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-180 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-134832 
│                       │      │                  ├ [1]: https://github.com/vim/vim/blob/v9.2.1351/src/tag.c#L4
│                       │      │                  │      180-L4205 
│                       │      │                  ├ [2]: https://github.com/vim/vim/commit/8da4660cf4068e6812b4
│                       │      │                  │      eacdf78c8b05c7774d9a 
│                       │      │                  ├ [3]: https://github.com/vim/vim/releases/tag/v9.2.1352 
│                       │      │                  ├ [4]: https://github.com/vim/vim/security/advisories/GHSA-j6
│                       │      │                  │      wv-2276-36jq 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-134832 
│                       │      │                  ├ [6]: https://www.cve.org/CVERecord?id=CVE-2026-134832 
│                       │      │                  ╰ [7]: https://www.vulncheck.com/advisories/vim-9.2.0405-befo
│                       │      │                         re-9.2.1352-tagsecure-bypass-via-escaped-url-in-tags-f
│                       │      │                         ile 
│                       │      ├ PublishedDate   : 2026-11-22T22:17:38.593Z 
│                       │      ╰ LastModifiedDate: 2026-11-28T03:17:02.94Z 
│                       ├ [93] ╭ VulnerabilityID : CVE-2026-134832 
│                       │      ├ PkgID           : vim-runtime@2:9.2.0858-1ubuntu2 
│                       │      ├ PkgName         : vim-runtime 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/vim-runtime@9.2.0858-1ubuntu2?arch=all
│                       │      │                  │       &distro=ubuntu-26.10&epoch=2 
│                       │      │                  ╰ UID : 3a05c3ca6791524c 
│                       │      ├ InstalledVersion: 2:9.2.0858-1ubuntu2 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-134832 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:2180aa5c3c1cb1129ae41000e932eb1a948c8c860bd10848af7b8
│                       │      │                   ea672097643 
│                       │      ├ Title           : vim: vim: Information disclosure via escaped URL in tags file 
│                       │      ├ Description     : Vim 9.2.0405 before 9.2.1352 contains a security bypass
│                       │      │                   vulnerability in expand_tag_fname() that allows attackers to
│                       │      │                    evade 'tagsecure' URL checks by escaping URLs in tags file
│                       │      │                   entries. Attackers can supply a crafted tags file in a
│                       │      │                   cloned repository so that jumping to a tag makes netrw fetch
│                       │      │                    an attacker-controlled URL leaking environment variable
│                       │      │                   values. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-180 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.3 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-134832 
│                       │      │                  ├ [1]: https://github.com/vim/vim/blob/v9.2.1351/src/tag.c#L4
│                       │      │                  │      180-L4205 
│                       │      │                  ├ [2]: https://github.com/vim/vim/commit/8da4660cf4068e6812b4
│                       │      │                  │      eacdf78c8b05c7774d9a 
│                       │      │                  ├ [3]: https://github.com/vim/vim/releases/tag/v9.2.1352 
│                       │      │                  ├ [4]: https://github.com/vim/vim/security/advisories/GHSA-j6
│                       │      │                  │      wv-2276-36jq 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-134832 
│                       │      │                  ├ [6]: https://www.cve.org/CVERecord?id=CVE-2026-134832 
│                       │      │                  ╰ [7]: https://www.vulncheck.com/advisories/vim-9.2.0405-befo
│                       │      │                         re-9.2.1352-tagsecure-bypass-via-escaped-url-in-tags-f
│                       │      │                         ile 
│                       │      ├ PublishedDate   : 2026-11-22T22:17:38.593Z 
│                       │      ╰ LastModifiedDate: 2026-11-28T03:17:02.94Z 
│                       ├ [94] ╭ VulnerabilityID : CVE-2021-31879 
│                       │      ├ PkgID           : wget@1.25.0-3ubuntu1 
│                       │      ├ PkgName         : wget 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/wget@1.25.0-3ubuntu1?arch=amd64&distro
│                       │      │                  │       =ubuntu-26.10 
│                       │      │                  ╰ UID : e9f561ba2d1da2db 
│                       │      ├ InstalledVersion: 1.25.0-3ubuntu1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2021-31879 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:ca2571682a10b2df879a074681d5ed5557e14d0506aa862f652fa
│                       │      │                   5116a2e6f2c 
│                       │      ├ Title           : wget: authorization header disclosure on redirect 
│                       │      ├ Description     : GNU Wget through 1.21.1 does not omit the Authorization
│                       │      │                   header upon a redirect to a different origin, a related
│                       │      │                   issue to CVE-2018-1000007. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-601 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ cbl-mariner: 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ nvd        : 2 
│                       │      │                  ├ photon     : 2 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 6.1 
│                       │      │                  ├ nvd    ╭ V2Vector: AV:N/AC:M/Au:N/C:P/I:P/A:N 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ├ V2Score : 5.8 
│                       │      │                  │        ╰ V3Score : 6.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2021-31879 
│                       │      │                  ├ [1]: https://mail.gnu.org/archive/html/bug-wget/2021-02/msg
│                       │      │                  │      00002.html 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2021-31879 
│                       │      │                  ├ [3]: https://savannah.gnu.org/bugs/?56909 
│                       │      │                  ├ [4]: https://security.netapp.com/advisory/ntap-20210618-0002/ 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2021-31879 
│                       │      ├ PublishedDate   : 2021-04-29T05:15:08.707Z 
│                       │      ╰ LastModifiedDate: 2026-10-08T21:17:35.39Z 
│                       ├ [95] ╭ VulnerabilityID : CVE-2021-39920 
│                       │      ├ PkgID           : wireshark-common@4.6.6-2build1 
│                       │      ├ PkgName         : wireshark-common 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/wireshark-common@4.6.6-2build1?arch=am
│                       │      │                  │       d64&distro=ubuntu-26.10 
│                       │      │                  ╰ UID : 9d7dd7b6d1f6aecc 
│                       │      ├ InstalledVersion: 4.6.6-2build1 
│                       │      ├ Status          : affected 
│                       │      ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                       │      │                  │         ce575e0dcbe7bd4ca8f7 
│                       │      │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                       │      │                            7cbd0643e5b398bfc52f 
│                       │      ├ SeveritySource  : ubuntu 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2021-39920 
│                       │      ├ DataSource       ╭ ID  : ubuntu 
│                       │      │                  ├ Name: Ubuntu CVE Tracker 
│                       │      │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                       │      ├ Fingerprint     : sha256:9b8950a196759aec30897372ec890840487a57a48df42cbe86eb3
│                       │      │                   0528f50f474 
│                       │      ├ Title           : wireshark: IPPUSB dissector crash 
│                       │      ├ Description     : NULL pointer exception in the IPPUSB dissector in Wireshark
│                       │      │                   3.4.0 to 3.4.9 allows denial of service via packet injection
│                       │      │                    or crafted capture file 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ amazon     : 2 
│                       │      │                  ├ cbl-mariner: 3 
│                       │      │                  ├ nvd        : 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ╰ ubuntu     : 1 
│                       │      ├ CVSS             ╭ nvd    ╭ V2Vector: AV:N/AC:L/Au:N/C:N/I:N/A:P 
│                       │      │                  │        ├ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ├ V2Score : 5 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2021-39920 
│                       │      │                  ├ [1]: https://gitlab.com/gitlab-org/cves/-/blob/master/2021/
│                       │      │                  │      CVE-2021-39920.json 
│                       │      │                  ├ [2]: https://gitlab.com/wireshark/wireshark/-/issues/17705 
│                       │      │                  ├ [3]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/A6AJFIYIHS3TY
│                       │      │                  │      DD2EBYBJ5KKE52X34BJ/ 
│                       │      │                  ├ [4]: https://lists.fedoraproject.org/archives/list/package-
│                       │      │                  │      announce@lists.fedoraproject.org/message/YEWTIRMC2MFQB
│                       │      │                  │      Z2O5M4CJHJM4JPBHLXH/ 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2021-39920 
│                       │      │                  ├ [6]: https://security.gentoo.org/glsa/202210-04 
│                       │      │                  ├ [7]: https://www.cve.org/CVERecord?id=CVE-2021-39920 
│                       │      │                  ├ [8]: https://www.debian.org/security/2021/dsa-5019 
│                       │      │                  ╰ [9]: https://www.wireshark.org/security/wnpa-sec-2021-15.html 
│                       │      ├ PublishedDate   : 2021-11-18T19:15:08.333Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T04:04:25.67Z 
│                       ╰ [96] ╭ VulnerabilityID : CVE-2026-134832 
│                              ├ PkgID           : xxd@2:9.2.0858-1ubuntu2 
│                              ├ PkgName         : xxd 
│                              ├ PkgIdentifier    ╭ PURL: pkg:deb/ubuntu/xxd@9.2.0858-1ubuntu2?arch=amd64&distr
│                              │                  │       o=ubuntu-26.10&epoch=2 
│                              │                  ╰ UID : f560161084bf5f37 
│                              ├ InstalledVersion: 2:9.2.0858-1ubuntu2 
│                              ├ Status          : affected 
│                              ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2b
│                              │                  │         ce575e0dcbe7bd4ca8f7 
│                              │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f99
│                              │                            7cbd0643e5b398bfc52f 
│                              ├ SeveritySource  : ubuntu 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-134832 
│                              ├ DataSource       ╭ ID  : ubuntu 
│                              │                  ├ Name: Ubuntu CVE Tracker 
│                              │                  ╰ URL : https://git.launchpad.net/ubuntu-cve-tracker 
│                              ├ Fingerprint     : sha256:34418b6f8383fe9ea234d43d2381efd54d95770106e8b369f1f21
│                              │                   90c5b7398c2 
│                              ├ Title           : vim: vim: Information disclosure via escaped URL in tags file 
│                              ├ Description     : Vim 9.2.0405 before 9.2.1352 contains a security bypass
│                              │                   vulnerability in expand_tag_fname() that allows attackers to
│                              │                    evade 'tagsecure' URL checks by escaping URLs in tags file
│                              │                   entries. Attackers can supply a crafted tags file in a
│                              │                   cloned repository so that jumping to a tag makes netrw fetch
│                              │                    an attacker-controlled URL leaking environment variable
│                              │                   values. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs           ─ [0]: CWE-180 
│                              ├ VendorSeverity   ╭ azure : 2 
│                              │                  ├ redhat: 1 
│                              │                  ╰ ubuntu: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 3.3 
│                              ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-134832 
│                              │                  ├ [1]: https://github.com/vim/vim/blob/v9.2.1351/src/tag.c#L4
│                              │                  │      180-L4205 
│                              │                  ├ [2]: https://github.com/vim/vim/commit/8da4660cf4068e6812b4
│                              │                  │      eacdf78c8b05c7774d9a 
│                              │                  ├ [3]: https://github.com/vim/vim/releases/tag/v9.2.1352 
│                              │                  ├ [4]: https://github.com/vim/vim/security/advisories/GHSA-j6
│                              │                  │      wv-2276-36jq 
│                              │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-134832 
│                              │                  ├ [6]: https://www.cve.org/CVERecord?id=CVE-2026-134832 
│                              │                  ╰ [7]: https://www.vulncheck.com/advisories/vim-9.2.0405-befo
│                              │                         re-9.2.1352-tagsecure-bypass-via-escaped-url-in-tags-f
│                              │                         ile 
│                              ├ PublishedDate   : 2026-11-22T22:17:38.593Z 
│                              ╰ LastModifiedDate: 2026-11-28T03:17:02.94Z 
├ [1] ╭ Target  : Java 
│     ├ Class   : lang-pkgs 
│     ├ Type    : jar 
│     ╰ Packages 
├ [2] ╭ Target  : Python 
│     ├ Class   : lang-pkgs 
│     ├ Type    : python-pkg 
│     ╰ Packages 
├ [3] ╭ Target         : usr/bin/lazydocker 
│     ├ Class          : lang-pkgs 
│     ├ Type           : gobinary 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2025-15558 
│                       │     ├ VendorIDs        ─ [0]: GHSA-p436-gjf2-799p 
│                       │     ├ PkgID           : github.com/docker/cli@v27.1.1+incompatible 
│                       │     ├ PkgName         : github.com/docker/cli 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/cli@v27.1.1%2Bincompatible 
│                       │     │                  ╰ UID : 83dc53b6f916114f 
│                       │     ├ InstalledVersion: v27.1.1+incompatible 
│                       │     ├ FixedVersion    : 29.2.0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                       │     │                  │         e575e0dcbe7bd4ca8f7 
│                       │     │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                       │     │                            cbd0643e5b398bfc52f 
│                       │     ├ SeveritySource  : ghsa 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-15558 
│                       │     ├ DataSource       ╭ ID  : ghsa 
│                       │     │                  ├ Name: GitHub Security Advisory Go 
│                       │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
│                       │     │                          osystem%3Ago 
│                       │     ├ Fingerprint     : sha256:aeb223e9ec0c8a87add0ec6e841ad0cb4881a13ee1d9368b735016
│                       │     │                   e945e9179c 
│                       │     ├ Title           : docker/cli: Docker CLI for Windows: Privilege escalation via
│                       │     │                   malicious plugin binaries 
│                       │     ├ Description     : Docker CLI for Windows searches for plugin binaries in
│                       │     │                   C:\ProgramData\Docker\cli-plugins, a directory that does not
│                       │     │                   exist by default. A low-privileged attacker can create this
│                       │     │                   directory and place malicious CLI plugin binaries
│                       │     │                   (docker-compose.exe, docker-buildx.exe, etc.) that are
│                       │     │                   executed when a victim user opens Docker Desktop or invokes
│                       │     │                   Docker CLI plugin features, and allow privilege-escalation if
│                       │     │                    the docker CLI is executed as a privileged user.
│                       │     │                   
│                       │     │                   This issue affects Docker CLI: through 29.1.5 and Windows
│                       │     │                   binaries acting as a CLI-plugin manager using the 
│                       │     │                   github.com/docker/cli/cli-plugins/manager
│                       │     │                   https://pkg.go.dev/github.com/docker/cli@v29.1.5+incompatible
│                       │     │                   /cli-plugins/manager  package, such as Docker Compose.
│                       │     │                   This issue does not impact non-Windows binaries, and projects
│                       │     │                    not using the plugin-manager code. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-427 
│                       │     ├ VendorSeverity   ╭ bitnami: 3 
│                       │     │                  ├ ghsa   : 3 
│                       │     │                  ├ nvd    : 3 
│                       │     │                  ╰ redhat : 3 
│                       │     ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/
│                       │     │                  │         │            VI:H/VA:H/SC:N/SI:N/SA:N/AU:N/R:U 
│                       │     │                  │         ╰ V40Score : 7 
│                       │     │                  ├ ghsa    ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/
│                       │     │                  │         │            VI:H/VA:H/SC:N/SI:N/SA:N 
│                       │     │                  │         ╰ V40Score : 7 
│                       │     │                  ├ nvd     ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H
│                       │     │                  │         │           /A:H 
│                       │     │                  │         ╰ V3Score : 8 
│                       │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H
│                       │     │                            │           /A:H 
│                       │     │                            ╰ V3Score : 7.3 
│                       │     ├ References       ╭ [0] : https://access.redhat.com/security/cve/CVE-2025-15558 
│                       │     │                  ├ [1] : https://bugzilla.redhat.com/show_bug.cgi?id=2444574 
│                       │     │                  ├ [2] : https://docs.docker.com/desktop/release-notes 
│                       │     │                  ├ [3] : https://docs.docker.com/desktop/release-notes/ 
│                       │     │                  ├ [4] : https://github.com/docker/cli 
│                       │     │                  ├ [5] : https://github.com/docker/cli/commit/13759330b1f7e7cb0
│                       │     │                  │       d67047ea42c5482548ba7fa 
│                       │     │                  ├ [6] : https://github.com/docker/cli/pull/6713 
│                       │     │                  ├ [7] : https://github.com/docker/cli/security/advisories/GHSA
│                       │     │                  │       -p436-gjf2-799p 
│                       │     │                  ├ [8] : https://github.com/docker/compose/pull/12300 
│                       │     │                  ├ [9] : https://nvd.nist.gov/vuln/detail/CVE-2025-15558 
│                       │     │                  ├ [10]: https://security.access.redhat.com/data/csaf/v2/vex/20
│                       │     │                  │       25/cve-2025-15558.json 
│                       │     │                  ├ [11]: https://www.cve.org/CVERecord?id=CVE-2025-15558 
│                       │     │                  ├ [12]: https://www.zerodayinitiative.com/advisories/ZDI-CAN-2
│                       │     │                  │       8304 
│                       │     │                  ╰ [13]: https://www.zerodayinitiative.com/advisories/ZDI-CAN-2
│                       │     │                          8304/ 
│                       │     ├ PublishedDate   : 2026-03-04T17:16:14.763Z 
│                       │     ╰ LastModifiedDate: 2026-07-15T02:17:22.307Z 
│                       ├ [1] ╭ VulnerabilityID : CVE-2026-41567 
│                       │     ├ VendorIDs        ─ [0]: GHSA-x86f-5xw2-fm2r 
│                       │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                       │     ├ PkgName         : github.com/docker/docker 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompat
│                       │     │                  │       ible 
│                       │     │                  ╰ UID : 8fbfbbcb071a760b 
│                       │     ├ InstalledVersion: v28.5.2+incompatible 
│                       │     ├ Status          : affected 
│                       │     ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                       │     │                  │         e575e0dcbe7bd4ca8f7 
│                       │     │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                       │     │                            cbd0643e5b398bfc52f 
│                       │     ├ SeveritySource  : ghsa 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-41567 
│                       │     ├ DataSource       ╭ ID  : ghsa 
│                       │     │                  ├ Name: GitHub Security Advisory Go 
│                       │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
│                       │     │                          osystem%3Ago 
│                       │     ├ Fingerprint     : sha256:482fb98798e6fadfc8b8afc0aa54185da84f98bcd173244b0338a6
│                       │     │                   5063cb4ec4 
│                       │     ├ Title           : docker: Moby/Docker Engine: Arbitrary Code Execution via
│                       │     │                   malicious container image and compressed archive upload 
│                       │     ├ Description     : Moby is an open source container framework. In versions prior
│                       │     │                    to 29.5.1 and in moby/moby v2 prior to v2.0.0-beta.14, when
│                       │     │                   a compressed archive is uploaded to a container via `PUT
│                       │     │                   /containers/{id}/archive` or piped through `docker cp -`, the
│                       │     │                    daemon resolves decompression binaries (such as `xz` or
│                       │     │                   `unpigz`) from the container's filesystem rather than the
│                       │     │                   host's due to incorrect ordering of operations. A malicious
│                       │     │                   container image containing a trojanized decompression binary
│                       │     │                   can achieve arbitrary code execution with full daemon
│                       │     │                   privileges, including host root UID and unrestricted
│                       │     │                   capabilities, when a user uploads a compressed (xz or gzip)
│                       │     │                   archive into that container. This issue is fixed in Docker
│                       │     │                   Engine 29.5.1 and moby/moby v2.0.0-beta.14. Workarounds
│                       │     │                   include only running containers from trusted images, using
│                       │     │                   authorization plugins to restrict access to the `PUT
│                       │     │                   /containers/{id}/archive` endpoint, and avoiding piping
│                       │     │                   compressed archives into containers created from untrusted
│                       │     │                   images 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-427 
│                       │     ├ VendorSeverity   ╭ alma       : 3 
│                       │     │                  ├ amazon     : 3 
│                       │     │                  ├ ghsa       : 3 
│                       │     │                  ├ oracle-oval: 3 
│                       │     │                  ├ photon     : 3 
│                       │     │                  ├ redhat     : 3 
│                       │     │                  ╰ rocky      : 3 
│                       │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:H/I:H/
│                       │     │                  │        │           A:N 
│                       │     │                  │        ╰ V3Score : 7.2 
│                       │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:H/I:H/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:37387 
│                       │     │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:41030 
│                       │     │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:42852 
│                       │     │                  ├ [3] : https://access.redhat.com/errata/RHSA-2026:44622 
│                       │     │                  ├ [4] : https://access.redhat.com/errata/RHSA-2026:51057 
│                       │     │                  ├ [5] : https://access.redhat.com/errata/RHSA-2026:97229 
│                       │     │                  ├ [6] : https://access.redhat.com/errata/RHSA-2026:97562 
│                       │     │                  ├ [7] : https://access.redhat.com/security/cve/CVE-2026-41567 
│                       │     │                  ├ [8] : https://bugzilla.redhat.com/2485356 
│                       │     │                  ├ [9] : https://bugzilla.redhat.com/show_bug.cgi?id=2467822 
│                       │     │                  ├ [10]: https://bugzilla.redhat.com/show_bug.cgi?id=2485356 
│                       │     │                  ├ [11]: https://creativecommons.org/licenses/by/4.0/ 
│                       │     │                  ├ [12]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                       │     │                  │       6-33811 
│                       │     │                  ├ [13]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                       │     │                  │       6-41567 
│                       │     │                  ├ [14]: https://errata.almalinux.org/10/ALSA-2026-97229.html 
│                       │     │                  ├ [15]: https://errata.rockylinux.org/RLSA-2026:97562 
│                       │     │                  ├ [16]: https://github.com/moby/moby 
│                       │     │                  ├ [17]: https://github.com/moby/moby/security/advisories/GHSA-
│                       │     │                  │       x86f-5xw2-fm2r 
│                       │     │                  ├ [18]: https://linux.oracle.com/cve/CVE-2026-41567.html 
│                       │     │                  ├ [19]: https://linux.oracle.com/errata/ELSA-2026-97562.html 
│                       │     │                  ├ [20]: https://nvd.nist.gov/vuln/detail/CVE-2026-41567 
│                       │     │                  ├ [21]: https://security.access.redhat.com/data/csaf/v2/vex/20
│                       │     │                  │       26/cve-2026-41567.json 
│                       │     │                  ╰ [22]: https://www.cve.org/CVERecord?id=CVE-2026-41567 
│                       │     ├ PublishedDate   : 2026-06-05T02:17:13.817Z 
│                       │     ╰ LastModifiedDate: 2026-09-09T13:19:53.313Z 
│                       ├ [2] ╭ VulnerabilityID : CVE-2026-42306 
│                       │     ├ VendorIDs        ─ [0]: GHSA-rg2x-37c3-w2rh 
│                       │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                       │     ├ PkgName         : github.com/docker/docker 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompat
│                       │     │                  │       ible 
│                       │     │                  ╰ UID : 8fbfbbcb071a760b 
│                       │     ├ InstalledVersion: v28.5.2+incompatible 
│                       │     ├ Status          : affected 
│                       │     ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                       │     │                  │         e575e0dcbe7bd4ca8f7 
│                       │     │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                       │     │                            cbd0643e5b398bfc52f 
│                       │     ├ SeveritySource  : ghsa 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-42306 
│                       │     ├ DataSource       ╭ ID  : ghsa 
│                       │     │                  ├ Name: GitHub Security Advisory Go 
│                       │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
│                       │     │                          osystem%3Ago 
│                       │     ├ Fingerprint     : sha256:0f429109e2c0b1a7de19b3b5fc0eaf8ba31b32b38a41497a9899fa
│                       │     │                   22580f62e0 
│                       │     ├ Title           : github.com/docker/docker: github.com/moby/moby: Moby
│                       │     │                   container framework: Host file overwrite via race condition
│                       │     │                   in docker cp mount setup 
│                       │     ├ Description     : Moby is an open source container framework. In Docker Engine
│                       │     │                   prior to version 29.5.1, Docker Daemon versions 28.5.2 and
│                       │     │                   prior, and Moby Daemon prior to version 2.0.0-beta.14, a race
│                       │     │                    condition during docker cp mount setup allows a malicious
│                       │     │                   container to redirect a bind mount target to an arbitrary
│                       │     │                   host path, potentially overwriting host files or causing
│                       │     │                   denial of service. This issue has been patched in Docker
│                       │     │                   Engine version 29.5.1 and Moby Daemon version
│                       │     │                   2.0.0-beta.14. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ╭ [0]: CWE-61 
│                       │     │                  ╰ [1]: CWE-367 
│                       │     ├ VendorSeverity   ╭ amazon: 3 
│                       │     │                  ├ ghsa  : 3 
│                       │     │                  ├ nvd   : 3 
│                       │     │                  ├ photon: 3 
│                       │     │                  ╰ redhat: 3 
│                       │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:H/
│                       │     │                  │        │           A:H 
│                       │     │                  │        ╰ V3Score : 7.2 
│                       │     │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:H/
│                       │     │                  │        │           A:H 
│                       │     │                  │        ╰ V3Score : 7.2 
│                       │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:H/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.2 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-42306 
│                       │     │                  ├ [1]: https://github.com/moby/moby 
│                       │     │                  ├ [2]: https://github.com/moby/moby/security/advisories/GHSA-r
│                       │     │                  │      g2x-37c3-w2rh 
│                       │     │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-42306 
│                       │     │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-42306 
│                       │     ├ PublishedDate   : 2026-06-12T19:16:27.49Z 
│                       │     ╰ LastModifiedDate: 2026-06-17T10:47:39.96Z 
│                       ├ [3] ╭ VulnerabilityID : CVE-2026-33997 
│                       │     ├ VendorIDs        ─ [0]: GHSA-pxq6-2prw-chj9 
│                       │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                       │     ├ PkgName         : github.com/docker/docker 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompat
│                       │     │                  │       ible 
│                       │     │                  ╰ UID : 8fbfbbcb071a760b 
│                       │     ├ InstalledVersion: v28.5.2+incompatible 
│                       │     ├ FixedVersion    : 29.3.1 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                       │     │                  │         e575e0dcbe7bd4ca8f7 
│                       │     │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                       │     │                            cbd0643e5b398bfc52f 
│                       │     ├ SeveritySource  : ghsa 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-33997 
│                       │     ├ DataSource       ╭ ID  : ghsa 
│                       │     │                  ├ Name: GitHub Security Advisory Go 
│                       │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
│                       │     │                          osystem%3Ago 
│                       │     ├ Fingerprint     : sha256:26a3addc8be9d5e0cfd47422b891f77d5212f1b2f02c42625a0332
│                       │     │                   4bc19fff29 
│                       │     ├ Title           : moby: docker: github.com/moby/moby: Moby: Privilege
│                       │     │                   validation bypass during plugin installation 
│                       │     ├ Description     : Moby is an open source container framework. Prior to version
│                       │     │                   29.3.1, a security vulnerability has been detected that
│                       │     │                   allows plugins privilege validation to be bypassed during
│                       │     │                   docker plugin install. Due to an error in the daemon's
│                       │     │                   privilege comparison logic, the daemon may incorrectly accept
│                       │     │                    a privilege set that differs from the one approved by the
│                       │     │                   user. Plugins that request exactly one privilege are also
│                       │     │                   affected, because no comparison is performed at all. This
│                       │     │                   issue has been patched in version 29.3.1. 
│                       │     ├ Severity        : MEDIUM 
│                       │     ├ CweIDs           ╭ [0]: CWE-193 
│                       │     │                  ╰ [1]: CWE-266 
│                       │     ├ VendorSeverity   ╭ amazon: 2 
│                       │     │                  ├ ghsa  : 2 
│                       │     │                  ├ nvd   : 3 
│                       │     │                  ├ photon: 3 
│                       │     │                  ╰ redhat: 3 
│                       │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/
│                       │     │                  │        │           A:N 
│                       │     │                  │        ╰ V3Score : 6.8 
│                       │     │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/
│                       │     │                  │        │           A:N 
│                       │     │                  │        ╰ V3Score : 8.1 
│                       │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:R/S:C/C:H/I:H/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 8.4 
│                       │     ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:21769 
│                       │     │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:22347 
│                       │     │                  ├ [2] : https://access.redhat.com/errata/RHSA-2026:23345 
│                       │     │                  ├ [3] : https://access.redhat.com/security/cve/CVE-2026-33997 
│                       │     │                  ├ [4] : https://bugzilla.redhat.com/show_bug.cgi?id=2453277 
│                       │     │                  ├ [5] : https://docs.docker.com/engine/extend/legacy_plugins 
│                       │     │                  ├ [6] : https://github.com/moby/moby 
│                       │     │                  ├ [7] : https://github.com/moby/moby/commit/f4d6f25bf0c3fa12d4
│                       │     │                  │       968320a45685947756a22a 
│                       │     │                  ├ [8] : https://github.com/moby/moby/releases/tag/docker-v29.3.1 
│                       │     │                  ├ [9] : https://github.com/moby/moby/security/advisories/GHSA-
│                       │     │                  │       pxq6-2prw-chj9 
│                       │     │                  ├ [10]: https://nvd.nist.gov/vuln/detail/CVE-2026-33997 
│                       │     │                  ├ [11]: https://security.access.redhat.com/data/csaf/v2/vex/20
│                       │     │                  │       26/cve-2026-33997.json 
│                       │     │                  ╰ [12]: https://www.cve.org/CVERecord?id=CVE-2026-33997 
│                       │     ├ PublishedDate   : 2026-03-31T03:15:57.523Z 
│                       │     ╰ LastModifiedDate: 2026-09-09T13:19:32.963Z 
│                       ├ [4] ╭ VulnerabilityID : CVE-2026-41568 
│                       │     ├ VendorIDs        ─ [0]: GHSA-vp62-88p7-qqf5 
│                       │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                       │     ├ PkgName         : github.com/docker/docker 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompat
│                       │     │                  │       ible 
│                       │     │                  ╰ UID : 8fbfbbcb071a760b 
│                       │     ├ InstalledVersion: v28.5.2+incompatible 
│                       │     ├ Status          : affected 
│                       │     ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                       │     │                  │         e575e0dcbe7bd4ca8f7 
│                       │     │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                       │     │                            cbd0643e5b398bfc52f 
│                       │     ├ SeveritySource  : ghsa 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-41568 
│                       │     ├ DataSource       ╭ ID  : ghsa 
│                       │     │                  ├ Name: GitHub Security Advisory Go 
│                       │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
│                       │     │                          osystem%3Ago 
│                       │     ├ Fingerprint     : sha256:ba1025063ee1554a7108d64fee2297f9b6230cf32c058dea6c08de
│                       │     │                   1e9411ab1a 
│                       │     ├ Title           : github.com/docker/docker: github.com/moby/moby: Moby: Denial
│                       │     │                   of Service via race condition in docker cp mount setup 
│                       │     ├ Description     : Moby is an open source container framework. In Docker Engine
│                       │     │                   prior to version 29.5.1, Docker Daemon versions 28.5.2 and
│                       │     │                   prior, and Moby Daemon prior to version 2.0.0-beta.14, a race
│                       │     │                    condition during docker cp mount setup allows a malicious
│                       │     │                   container to create empty files or directories at arbitrary
│                       │     │                   absolute paths on the host filesystem. This issue has been
│                       │     │                   patched in Docker Engine version 29.5.1 and Moby Daemon
│                       │     │                   version 2.0.0-beta.14. 
│                       │     ├ Severity        : MEDIUM 
│                       │     ├ CweIDs           ╭ [0]: CWE-81 
│                       │     │                  ╰ [1]: CWE-367 
│                       │     ├ VendorSeverity   ╭ ghsa  : 2 
│                       │     │                  ╰ redhat: 1 
│                       │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:L/
│                       │     │                  │        │           A:H 
│                       │     │                  │        ╰ V3Score : 6 
│                       │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:L/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.9 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-41568 
│                       │     │                  ├ [1]: https://github.com/moby/moby 
│                       │     │                  ├ [2]: https://github.com/moby/moby/security/advisories/GHSA-v
│                       │     │                  │      p62-88p7-qqf5 
│                       │     │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-41568 
│                       │     │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-41568 
│                       │     ├ PublishedDate   : 2026-06-12T19:16:26.907Z 
│                       │     ╰ LastModifiedDate: 2026-06-17T10:46:51.787Z 
│                       ├ [5] ╭ VulnerabilityID : CVE-2026-92542 
│                       │     ├ VendorIDs        ─ [0]: GHSA-6m9p-4h64-m6vh 
│                       │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                       │     ├ PkgName         : github.com/docker/docker 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompat
│                       │     │                  │       ible 
│                       │     │                  ╰ UID : 8fbfbbcb071a760b 
│                       │     ├ InstalledVersion: v28.5.2+incompatible 
│                       │     ├ FixedVersion    : 25.0.19-0.20260930191804-250d0dd1b699 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                       │     │                  │         e575e0dcbe7bd4ca8f7 
│                       │     │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                       │     │                            cbd0643e5b398bfc52f 
│                       │     ├ SeveritySource  : ghsa 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-92542 
│                       │     ├ DataSource       ╭ ID  : ghsa 
│                       │     │                  ├ Name: GitHub Security Advisory Go 
│                       │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
│                       │     │                          osystem%3Ago 
│                       │     ├ Fingerprint     : sha256:ab8553f5afc58feef497db5d09031975061110cf4fcb4497e1915f
│                       │     │                   8117d263a2 
│                       │     ├ Title           : github.com/moby/moby: Moby: Unauthorized traffic injection
│                       │     │                   via forged VXLAN datagrams 
│                       │     ├ Description     : The firewall rules which mark VXLAN datagrams for encryption
│                       │     │                   indiscriminately match both authentic VXLAN datagrams sent
│                       │     │                   from the kernel and forged datagrams sent by user processes.
│                       │     │                   Any packet sent from the host network namespace of a Linux
│                       │     │                   Swarm node is encrypted with the overlay-network IPsec
│                       │     │                   parameters which meets the following criteria:
│                       │     │                   
│                       │     │                   - UDP datagram
│                       │     │                   - Destination port is the Swarm data-path port
│                       │     │                   - Datagram starts with a VXLAN header for the VNI of an
│                       │     │                   encrypted overlay network which any running container on the
│                       │     │                   node is connected to 
│                       │     ├ Severity        : MEDIUM 
│                       │     ├ CweIDs           ─ [0]: CWE-290 
│                       │     ├ VendorSeverity   ╭ amazon: 3 
│                       │     │                  ├ azure : 2 
│                       │     │                  ├ ghsa  : 2 
│                       │     │                  ╰ redhat: 3 
│                       │     ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:N/V
│                       │     │                  │        │            I:H/VA:H/SC:N/SI:N/SA:N 
│                       │     │                  │        ╰ V40Score : 6.9 
│                       │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:H/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.1 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-92542 
│                       │     │                  ├ [1]: https://github.com/moby/moby 
│                       │     │                  ├ [2]: https://github.com/moby/moby/commit/1150173bb7e8c768661
│                       │     │                  │      25aafe107eb3135e8e6eb 
│                       │     │                  ├ [3]: https://github.com/moby/moby/commit/250d0dd1b69942c9aa0
│                       │     │                  │      5fddd851414d1824c0534 
│                       │     │                  ├ [4]: https://github.com/moby/moby/commit/7661845b294b7dc0dcf
│                       │     │                  │      da5b755cd99a65ef511b8 
│                       │     │                  ├ [5]: https://github.com/moby/moby/releases/tag/docker-v29.8.2 
│                       │     │                  ├ [6]: https://github.com/moby/moby/security/advisories/GHSA-6
│                       │     │                  │      m9p-4h64-m6vh 
│                       │     │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2026-92542 
│                       │     │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2026-92542 
│                       │     ├ PublishedDate   : 2026-10-07T17:17:02.58Z 
│                       │     ╰ LastModifiedDate: 2026-10-08T20:46:35.26Z 
│                       ├ [6] ╭ VulnerabilityID : CVE-2026-39824 
│                       │     ├ VendorIDs        ─ [0]: GO-2026-5024 
│                       │     ├ PkgID           : golang.org/x/sys@v0.24.0 
│                       │     ├ PkgName         : golang.org/x/sys 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/sys@v0.24.0 
│                       │     │                  ╰ UID : e1743119ad8b2b4b 
│                       │     ├ InstalledVersion: v0.24.0 
│                       │     ├ FixedVersion    : 0.44.0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                       │     │                  │         e575e0dcbe7bd4ca8f7 
│                       │     │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                       │     │                            cbd0643e5b398bfc52f 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-39824 
│                       │     ├ DataSource       ╭ ID  : govulndb 
│                       │     │                  ├ Name: The Go Vulnerability Database 
│                       │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                       │     ├ Fingerprint     : sha256:4710eb2981ce7e5eec7178df8dc0f6c6f1c1d90261a477e9274bb0
│                       │     │                   bdd3370c21 
│                       │     ├ Title           : Invoking integer overflow in NewNTUnicodeString in
│                       │     │                   golang.org/x/sys/windows 
│                       │     ├ Description     : NewNTUnicodeString does not check for string length overflow.
│                       │     │                    When provided with a string that overflows the maximum size
│                       │     │                   of a NTUnicodeString (a 16-bit number of bytes), it returns a
│                       │     │                    truncated string rather than an error. 
│                       │     ├ Severity        : UNKNOWN 
│                       │     ├ CweIDs           ─ [0]: CWE-190 
│                       │     ├ References       ╭ [0]: https://advisory.echohq.com/cve/CVE-2026-39824 
│                       │     │                  ├ [1]: https://go.dev/cl/770080 
│                       │     │                  ├ [2]: https://go.dev/issue/78916 
│                       │     │                  ├ [3]: https://groups.google.com/g/golang-announce/c/6MMI8Lj-Atg 
│                       │     │                  ╰ [4]: https://pkg.go.dev/vuln/GO-2026-5024 
│                       │     ├ PublishedDate   : 2026-05-22T20:16:33.057Z 
│                       │     ╰ LastModifiedDate: 2026-07-23T16:10:00.137Z 
│                       ├ [7] ╭ VulnerabilityID : CVE-2026-56851 
│                       │     ├ VendorIDs        ─ [0]: GO-2026-6629 
│                       │     ├ PkgID           : golang.org/x/text@v0.16.0 
│                       │     ├ PkgName         : golang.org/x/text 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/text@v0.16.0 
│                       │     │                  ╰ UID : 38aa1ea8d8327554 
│                       │     ├ InstalledVersion: v0.16.0 
│                       │     ├ FixedVersion    : 0.41.0 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                       │     │                  │         e575e0dcbe7bd4ca8f7 
│                       │     │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                       │     │                            cbd0643e5b398bfc52f 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56851 
│                       │     ├ DataSource       ╭ ID  : govulndb 
│                       │     │                  ├ Name: The Go Vulnerability Database 
│                       │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                       │     ├ Fingerprint     : sha256:1716096bf7d4d87c48ca17f0c39ea624dd01e3009493ee75b10a4d
│                       │     │                   0ab4f757ce 
│                       │     ├ Title           : golang.org/x/text: golang.org/x/text: Denial of Service via
│                       │     │                   out-of-bounds slice error in Nickname profile 
│                       │     ├ Description     : The Nickname profile can panic with an out-of-bounds slice
│                       │     │                   error when transforming crafted input into a short
│                       │     │                   destination buffer. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-787 
│                       │     ├ VendorSeverity   ╭ azure : 3 
│                       │     │                  ├ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-56851 
│                       │     │                  ├ [1]: https://github.com/golang/go/issues/80112 
│                       │     │                  ├ [2]: https://go.dev/cl/793360 
│                       │     │                  ├ [3]: https://go.dev/issue/80112 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-56851 
│                       │     │                  ├ [5]: https://pkg.go.dev/vuln/GO-2026-6629 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-56851 
│                       │     ├ PublishedDate   : 2026-10-07T18:17:20.903Z 
│                       │     ╰ LastModifiedDate: 2026-10-08T21:35:53.89Z 
│                       ╰ [8] ╭ VulnerabilityID : CVE-2026-56852 
│                             ├ VendorIDs        ─ [0]: GO-2026-5970 
│                             ├ PkgID           : golang.org/x/text@v0.16.0 
│                             ├ PkgName         : golang.org/x/text 
│                             ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/text@v0.16.0 
│                             │                  ╰ UID : 38aa1ea8d8327554 
│                             ├ InstalledVersion: v0.16.0 
│                             ├ FixedVersion    : 0.39.0 
│                             ├ Status          : fixed 
│                             ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
│                             │                  │         e575e0dcbe7bd4ca8f7 
│                             │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
│                             │                            cbd0643e5b398bfc52f 
│                             ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56852 
│                             ├ DataSource       ╭ ID  : govulndb 
│                             │                  ├ Name: The Go Vulnerability Database 
│                             │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                             ├ Fingerprint     : sha256:1405be4ebe0d8f5c5fc8237e0124dc3093d81cb05376b72b960e5a
│                             │                   49d4738219 
│                             ├ Title           : golang.org/x/text: golang.org/x/text: Denial of Service via
│                             │                   invalid UTF-8 input 
│                             ├ Description     : A norm.Iter can enter an infinite loop when handling input
│                             │                   containing invalid UTF-8 bytes. 
│                             ├ Severity        : HIGH 
│                             ├ CweIDs           ─ [0]: CWE-835 
│                             ├ VendorSeverity   ╭ alma       : 3 
│                             │                  ├ amazon     : 3 
│                             │                  ├ azure      : 3 
│                             │                  ├ oracle-oval: 3 
│                             │                  ├ redhat     : 3 
│                             │                  ├ rocky      : 3 
│                             │                  ╰ ubuntu     : 2 
│                             ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                             │                           │           A:H 
│                             │                           ╰ V3Score : 7.5 
│                             ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:70201 
│                             │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-56852 
│                             │                  ├ [2] : https://bugzilla.redhat.com/2456335 
│                             │                  ├ [3] : https://bugzilla.redhat.com/2467809 
│                             │                  ├ [4] : https://bugzilla.redhat.com/2504233 
│                             │                  ├ [5] : https://bugzilla.redhat.com/2508234 
│                             │                  ├ [6] : https://bugzilla.redhat.com/2515815 
│                             │                  ├ [7] : https://bugzilla.redhat.com/2515820 
│                             │                  ├ [8] : https://bugzilla.redhat.com/2515827 
│                             │                  ├ [9] : https://bugzilla.redhat.com/2515838 
│                             │                  ├ [10]: https://bugzilla.redhat.com/2515839 
│                             │                  ├ [11]: https://bugzilla.redhat.com/2515840 
│                             │                  ├ [12]: https://bugzilla.redhat.com/show_bug.cgi?id=2456335 
│                             │                  ├ [13]: https://bugzilla.redhat.com/show_bug.cgi?id=2467809 
│                             │                  ├ [14]: https://bugzilla.redhat.com/show_bug.cgi?id=2504233 
│                             │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2508234 
│                             │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2515815 
│                             │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2515820 
│                             │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2515827 
│                             │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2515838 
│                             │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2515839 
│                             │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2515840 
│                             │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2518147 
│                             │                  ├ [23]: https://creativecommons.org/licenses/by/4.0/ 
│                             │                  ├ [24]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-17106 
│                             │                  ├ [25]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-19730 
│                             │                  ├ [26]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-33810 
│                             │                  ├ [27]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-33818 
│                             │                  ├ [28]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-42499 
│                             │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-56852 
│                             │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-56853 
│                             │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-56858 
│                             │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-56859 
│                             │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-56860 
│                             │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
│                             │                  │       6-56862 
│                             │                  ├ [35]: https://errata.almalinux.org/10/ALSA-2026-70201.html 
│                             │                  ├ [36]: https://errata.rockylinux.org/RLSA-2026:70201 
│                             │                  ├ [37]: https://github.com/golang/go/issues/80142 
│                             │                  ├ [38]: https://go.dev/cl/794100 
│                             │                  ├ [39]: https://go.dev/issue/80142 
│                             │                  ├ [40]: https://linux.oracle.com/cve/CVE-2026-56852.html 
│                             │                  ├ [41]: https://linux.oracle.com/errata/ELSA-2026-70201.html 
│                             │                  ├ [42]: https://nvd.nist.gov/vuln/detail/CVE-2026-56852 
│                             │                  ├ [43]: https://pkg.go.dev/vuln/GO-2026-5970 
│                             │                  ╰ [44]: https://www.cve.org/CVERecord?id=CVE-2026-56852 
│                             ├ PublishedDate   : 2026-07-21T20:17:02.867Z 
│                             ╰ LastModifiedDate: 2026-10-24T19:10:00.127Z 
╰ [4] ╭ Target         : usr/bin/pebble 
      ├ Class          : lang-pkgs 
      ├ Type           : gobinary 
      ├ Packages        
      ╰ Vulnerabilities ─ [0] ╭ VulnerabilityID : CVE-2026-97054 
                              ├ VendorIDs        ─ [0]: GO-2026-6859 
                              ├ PkgID           : stdlib@v1.27.3 
                              ├ PkgName         : stdlib 
                              ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
                              │                  ╰ UID : e374b4c8f0056732 
                              ├ InstalledVersion: v1.27.3 
                              ├ FixedVersion    : 1.26.11, 1.27.4 
                              ├ Status          : fixed 
                              ├ Layer            ╭ Digest: sha256:692d93cc7bb3e0127ab3f381518e278338fea41a3e2bc
                              │                  │         e575e0dcbe7bd4ca8f7 
                              │                  ╰ DiffID: sha256:95432874e4b1017dab97fc17288411823f2669581f997
                              │                            cbd0643e5b398bfc52f 
                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97054 
                              ├ DataSource       ╭ ID  : govulndb 
                              │                  ├ Name: The Go Vulnerability Database 
                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
                              ├ Fingerprint     : sha256:ad90a1735458a081b30bfc78b252f123a40486fa7f207842228123
                              │                   f614c537a0 
                              ├ Title           : net/http: golang: net/http: Denial of Service via race
                              │                   condition when handling oversized HTTP/1 requests 
                              ├ Description     : For HTTP/1 servers, when MaxBytesReader's limit is exceeded,
                              │                   "Connection: close" header is automatically set without
                              │                   synchronization, which might race with another header being
                              │                   set explicitly in the server handler. As a result, an HTTP/1
                              │                   server that utilizes MaxBytesReader or MaxBytesHandler can
                              │                   crash due to runtime panic if its handler reads the request
                              │                   body concurrently with writing the response header. 
                              ├ Severity        : MEDIUM 
                              ├ CweIDs           ╭ [0]: CWE-362 
                              │                  ╰ [1]: CWE-820 
                              ├ VendorSeverity   ╭ alma       : 2 
                              │                  ├ amazon     : 2 
                              │                  ├ bitnami    : 2 
                              │                  ├ oracle-oval: 2 
                              │                  ├ photon     : 2 
                              │                  ├ redhat     : 2 
                              │                  ╰ rocky      : 2 
                              ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
                              │                  │         │           /A:H 
                              │                  │         ╰ V3Score : 5.9 
                              │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
                              │                            │           /A:H 
                              │                            ╰ V3Score : 5.9 
                              ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:102586 
                              │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:102592 
                              │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-97054 
                              │                  ├ [3] : https://bugzilla.redhat.com/2571442 
                              │                  ├ [4] : https://bugzilla.redhat.com/2571443 
                              │                  ├ [5] : https://bugzilla.redhat.com/2571444 
                              │                  ├ [6] : https://bugzilla.redhat.com/2571445 
                              │                  ├ [7] : https://bugzilla.redhat.com/2571446 
                              │                  ├ [8] : https://bugzilla.redhat.com/2571447 
                              │                  ├ [9] : https://bugzilla.redhat.com/2571448 
                              │                  ├ [10]: https://bugzilla.redhat.com/2571449 
                              │                  ├ [11]: https://bugzilla.redhat.com/2571450 
                              │                  ├ [12]: https://bugzilla.redhat.com/2571451 
                              │                  ├ [13]: https://bugzilla.redhat.com/2571452 
                              │                  ├ [14]: https://bugzilla.redhat.com/2571453 
                              │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2571442 
                              │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2571443 
                              │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2571444 
                              │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2571445 
                              │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571446 
                              │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571447 
                              │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2571448 
                              │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2571449 
                              │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2571450 
                              │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2571451 
                              │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2571452 
                              │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2571453 
                              │                  ├ [27]: https://creativecommons.org/licenses/by/4.0/ 
                              │                  ├ [28]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97033 
                              │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97034 
                              │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97035 
                              │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97036 
                              │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97037 
                              │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97038 
                              │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97039 
                              │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97040 
                              │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97041 
                              │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97042 
                              │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97043 
                              │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-202
                              │                  │       6-97054 
                              │                  ├ [40]: https://errata.almalinux.org/8/ALSA-2026-102592.html 
                              │                  ├ [41]: https://errata.rockylinux.org/RLSA-2026:102586 
                              │                  ├ [42]: https://go.dev/cl/862185 
                              │                  ├ [43]: https://go.dev/issue/82563 
                              │                  ├ [44]: https://groups.google.com/g/golang-announce/c/iY8TY0wW
                              │                  │       gbM 
                              │                  ├ [45]: https://linux.oracle.com/cve/CVE-2026-97054.html 
                              │                  ├ [46]: https://linux.oracle.com/errata/ELSA-2026-102592.html 
                              │                  ├ [47]: https://nvd.nist.gov/vuln/detail/CVE-2026-97054 
                              │                  ├ [48]: https://pkg.go.dev/vuln/GO-2026-6859 
                              │                  ╰ [49]: https://www.cve.org/CVERecord?id=CVE-2026-97054 
                              ├ PublishedDate   : 2026-11-11T05:19:58.943Z 
                              ╰ LastModifiedDate: 2026-11-16T16:17:56.29Z 
```
