---
title: "Releases/3.4.1"
---

389 Directory Server 3.4.1
--------------------------

The 389 Directory Server team is proud to announce 389-ds-base version 3.4.1.

The new package and version is:

- 389-ds-base-3.4.1

Source tarball: [GitHub Releases](https://github.com/389ds/389-ds-base/releases/tag/389-ds-base-3.4.1)

### Highlights in 3.4.1

- Security fixes for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422), [CVE-2026-117548](https://access.redhat.com/security/cve/CVE-2026-117548), [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469), [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472), [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474), [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584), and [CVE-2026-86344](https://access.redhat.com/security/cve/CVE-2026-86344).
- Fix memory leaks in the content-sync plugin, schema replication, search referral handling, replication initialization, DNA extended operations, VLV searches, and import.
- Make dse.ldif writes durable, back up the backend before bulk import, and log the total number of entries in each backend.
- Reduce lock contention in object extensions and access logging, and copy attribute syntax hashtables per worker thread.
- Fix StartTLS plaintext buffer handling, outbound SASL bind hangs, persistent-search thread slot leaks, and a crash on abrupt disconnect with PROXY protocol.
- Add openldap_to_ds legacy .schema conversion, internal suffixes in namingContexts, and a healthcheck for an invalid nsslapd-localuser; update jemalloc to 5.4.0.

See [Download](https://www.port389.org/docs/389ds/download.html) for package installation and [Install Guide](https://www.port389.org/docs/389ds/howto/howto-install-389.html) for setup.

Changelog between 389-ds-base-3.3.2 and 389-ds-base-3.4.1:

- Bump version to 3.4.1
- Security fix for [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584)
- Security fix for [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474)
- Security fix for [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469)
- Security fix for [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Issue [8146](https://github.com/389ds/389-ds-base/issues/8146) - Fix parsing of backend booleans in setup.inf [#8159](https://github.com/389ds/389-ds-base/pull/8159)
- Update cockpit-389-ds-npm [#8194](https://github.com/389ds/389-ds-base/pull/8194)
- Issue [8175](https://github.com/389ds/389-ds-base/issues/8175) - Memory ownership leaks in the content-sync plugin [#8177](https://github.com/389ds/389-ds-base/pull/8177)
- Issue [7942](https://github.com/389ds/389-ds-base/issues/7942) - Accept successful early USN cleanup completion [#8127](https://github.com/389ds/389-ds-base/pull/8127)
- Issue [8128](https://github.com/389ds/389-ds-base/issues/8128) - Stabilize replication log filter combinations test [#8129](https://github.com/389ds/389-ds-base/pull/8129)
- Issue [6753](https://github.com/389ds/389-ds-base/issues/6753) - Remove ticket 48637 test [#8187](https://github.com/389ds/389-ds-base/pull/8187)
- Issue [8103](https://github.com/389ds/389-ds-base/issues/8103) - dsconf backend vlv-index add-index --index-it fails to resolve backend [#8104](https://github.com/389ds/389-ds-base/pull/8104)
- Update cockpit-389-ds-npm
- Update rust-dependencies to v1.11.3
- Update github/codeql-action digest to 1bd86f2
- Issue [8149](https://github.com/389ds/389-ds-base/issues/8149) - Report the task DN for database compaction [#8150](https://github.com/389ds/389-ds-base/pull/8150)
- Issue [8154](https://github.com/389ds/389-ds-base/issues/8154) - memory leak when binding with large invalid multi-valued dn
- Issue [8131](https://github.com/389ds/389-ds-base/issues/8131) - Stabilize initial DNA shared configuration convergence [#8132](https://github.com/389ds/389-ds-base/pull/8132)
- Issue [7943](https://github.com/389ds/389-ds-base/issues/7943) -  Fix NULL pointer dereference when using the result of pw\_name2scheme() in pwenc
- Issue [7951](https://github.com/389ds/389-ds-base/issues/7951) - Fix NULL pointer dereference when passing ldap\_utf8strtok\_r() result to atoi()
- Issue [7743](https://github.com/389ds/389-ds-base/issues/7743) - Memory leak during import when parent is not in private DB yet
- Issue [7538](https://github.com/389ds/389-ds-base/issues/7538) - Fix flaky async replication wait test [#8133](https://github.com/389ds/389-ds-base/pull/8133)
- Bump minimatch and glob in /src/cockpit/389-console
- Update Rust crate cc to v1.11.2
- Update korthout/backport-action action to v5
- Update korthout/backport-action digest to 42c9c2a
- Update cockpit-389-ds-npm
- Issue [7950](https://github.com/389ds/389-ds-base/issues/7950) - StartTLS: keep conn unreadable until upgrade decision [#8027](https://github.com/389ds/389-ds-base/pull/8027)
- Issue [8084](https://github.com/389ds/389-ds-base/issues/8084) - Add openldap\_to\_ds legacy .schema conversion
- Issue [2556](https://github.com/389ds/389-ds-base/issues/2556) - nsds5replicabinddngroupcheckinterval should default to 0 [#7963](https://github.com/389ds/389-ds-base/pull/7963)
- Issue [4051](https://github.com/389ds/389-ds-base/issues/4051) - Add lib389 RetroChangelogEntries helper [#8066](https://github.com/389ds/389-ds-base/pull/8066)
- Issue [8071](https://github.com/389ds/389-ds-base/issues/8071) - Prevent Enter from reloading the Cockpit UI
- Update rust-dependencies to v1.11.1
- Update cockpit-389-ds-npm
- Update github-actions
- Issue [2689](https://github.com/389ds/389-ds-base/issues/2689) - Add internal suffixes to namingContexts [#8067](https://github.com/389ds/389-ds-base/pull/8067)
- Issue [6231](https://github.com/389ds/389-ds-base/issues/6231) - Document slapd log levels in ns-slapd(8) [#8045](https://github.com/389ds/389-ds-base/pull/8045)
- Issue [2314](https://github.com/389ds/389-ds-base/issues/2314) - Add healthcheck for invalid nsslapd-localuser [#8068](https://github.com/389ds/389-ds-base/pull/8068)
- Issue [7221](https://github.com/389ds/389-ds-base/issues/7221) - Stabilize online import timing test [#8092](https://github.com/389ds/389-ds-base/pull/8092)
- Issue [7221](https://github.com/389ds/389-ds-base/issues/7221) - Stabilize replication log monitoring test [#8093](https://github.com/389ds/389-ds-base/pull/8093)
- Issue [6753](https://github.com/389ds/389-ds-base/issues/6753) - Port ticket 48325 test [#8077](https://github.com/389ds/389-ds-base/pull/8077)
- Issue [8087](https://github.com/389ds/389-ds-base/issues/8087) - Propagate error return codes in dbmdb\_open\_subcount\_cursor() [#8089](https://github.com/389ds/389-ds-base/pull/8089)
- Issue [8088](https://github.com/389ds/389-ds-base/issues/8088) - Preserve final logical line at EOF in db2ldif\_read\_ldif\_line() [#8090](https://github.com/389ds/389-ds-base/pull/8090)
- Issue [6753](https://github.com/389ds/389-ds-base/issues/6753) - Port ticket 47988 test [#8076](https://github.com/389ds/389-ds-base/pull/8076)
- Issue [7679](https://github.com/389ds/389-ds-base/issues/7679) - Clarify branch names and commit trailers [#8046](https://github.com/389ds/389-ds-base/pull/8046)
- Update cockpit-389-ds-npm
- Update rust-dependencies
- Issue: #8061 - CVE 2026-117548 - NULL pointer dereference via ModifyDN [#8062](https://github.com/389ds/389-ds-base/pull/8062)
- Issue [6753](https://github.com/389ds/389-ds-base/issues/6753) - Port ticket 48212 test [#8060](https://github.com/389ds/389-ds-base/pull/8060)
- Issue [8058](https://github.com/389ds/389-ds-base/issues/8058) - ds-replcheck should ignore the virtual shadowAccount attributes
- Bump fast-uri from 3.1.7 to 3.1.9 in /src/cockpit/389-console
- Issue [8006](https://github.com/389ds/389-ds-base/issues/8006) - Backup backend before bulk import and restore on failure
- Update rust-dependencies to v1.10.0
- Update github-actions
- Update dependency sass to v1.106.1
- Issue [7917](https://github.com/389ds/389-ds-base/issues/7917) - Potential NULL dereference when using slapi\_dn\_parent() result [#7931](https://github.com/389ds/389-ds-base/pull/7931)
- Issue [7994](https://github.com/389ds/389-ds-base/issues/7994) - Remove shared lock contention in object extensions and access logging [#7995](https://github.com/389ds/389-ds-base/pull/7995)
- Issue [7978](https://github.com/389ds/389-ds-base/issues/7978) - Persistent search never gives back its max threads per connection slot [#7985](https://github.com/389ds/389-ds-base/pull/7985)
- Issue [7996](https://github.com/389ds/389-ds-base/issues/7996) - Connection flags cleared without c\_mutex in bind and fast add [#7997](https://github.com/389ds/389-ds-base/pull/7997)
- Issue [7595](https://github.com/389ds/389-ds-base/issues/7595) - Skip redundant CI run when only UI tests are modified [#8034](https://github.com/389ds/389-ds-base/pull/8034)
- Issue [7221](https://github.com/389ds/389-ds-base/issues/7221) - Fix flaky webui/ldap\_browser test [#8033](https://github.com/389ds/389-ds-base/pull/8033)
- Issue [6202](https://github.com/389ds/389-ds-base/issues/6202) - Fix broken link in certmap.conf.5 man page [#8005](https://github.com/389ds/389-ds-base/pull/8005)
- Issue [7979](https://github.com/389ds/389-ds-base/issues/7979) - Worker leaves its connection held when it sees shutdown [#7986](https://github.com/389ds/389-ds-base/pull/7986)
- Issue [8001](https://github.com/389ds/389-ds-base/issues/8001) - RFE - log total number of entries in each backend
- Issue [8017](https://github.com/389ds/389-ds-base/issues/8017) - Server can hang at shutdown after an aborted import [#8026](https://github.com/389ds/389-ds-base/pull/8026)
- Update rust-dependencies
- Update github/codeql-action digest to 6f2ac81
- Update cockpit-389-ds-npm
- Issue [7919](https://github.com/389ds/389-ds-base/issues/7919) - Coordinate PDU writer handoff and buffered reads
- Issue [7919](https://github.com/389ds/389-ds-base/issues/7919) - [CVE-2026-86344](https://access.redhat.com/security/cve/CVE-2026-86344) - Fix worker pool exhaustion via partial LDAP messages (DoS)
- Issue [8014](https://github.com/389ds/389-ds-base/issues/8014) - Fix PEP701 f-string violation [#8015](https://github.com/389ds/389-ds-base/pull/8015)
- Issue [7993](https://github.com/389ds/389-ds-base/issues/7993) - dynamic\_plugins test suite: server crashes when the Retro Changelog plugin is re-enabled
- Update github-actions
- Issue [7965](https://github.com/389ds/389-ds-base/issues/7965) - Make dse.ldif writes durable [#7966](https://github.com/389ds/389-ds-base/pull/7966)
- Update cockpit-389-ds-npm
- Update rust-dependencies to v1.8.0
- Issue [7877](https://github.com/389ds/389-ds-base/issues/7877) - UI - add view raw entry action [#7878](https://github.com/389ds/389-ds-base/pull/7878)
- Issue [7953](https://github.com/389ds/389-ds-base/issues/7953) - dsrate - should use server's ldif directory location [#7954](https://github.com/389ds/389-ds-base/pull/7954)
- Issue [7921](https://github.com/389ds/389-ds-base/issues/7921) - Fix StartTLS plaintext buffer handling [#7922](https://github.com/389ds/389-ds-base/pull/7922)
- Issue [7938](https://github.com/389ds/389-ds-base/issues/7938) - Adapt dsrate to python 3.14 [#7940](https://github.com/389ds/389-ds-base/pull/7940)
- Issue [7941](https://github.com/389ds/389-ds-base/issues/7941) - Man: Improvement in man page comments. [#7935](https://github.com/389ds/389-ds-base/pull/7935)
- Bump source-map-js from 1.2.1 to 1.2.2 in /src/cockpit/389-console
- Update cockpit-389-ds-npm
- Update rust-dependencies
- Fix typo in ns-slapd.8 man page [#7934](https://github.com/389ds/389-ds-base/pull/7934)
- Issue [7915](https://github.com/389ds/389-ds-base/issues/7915) - UI - Reindexing single attribute does not show progress in modal [#7916](https://github.com/389ds/389-ds-base/pull/7916)
- Issue [7879](https://github.com/389ds/389-ds-base/issues/7879) - Outbound SASL bind waits forever while holding krb5\_lock [#7881](https://github.com/389ds/389-ds-base/pull/7881)
- Issue [7861](https://github.com/389ds/389-ds-base/issues/7861) - Skip badly formatted entries in bdb\_index\_producer() [#7862](https://github.com/389ds/389-ds-base/pull/7862)
- Issue [6948](https://github.com/389ds/389-ds-base/issues/6948) - out-of-bounds read in ISEOV() [#7882](https://github.com/389ds/389-ds-base/pull/7882)
- Issue [7885](https://github.com/389ds/389-ds-base/issues/7885) - out-of-bounds read in normalize\_dir() [#7886](https://github.com/389ds/389-ds-base/pull/7886)
- Issue [7731](https://github.com/389ds/389-ds-base/issues/7731) - ns-slapd crashes (SIGSEGV) on abrupt client disconnect with PROXY protocol enabled [#7896](https://github.com/389ds/389-ds-base/pull/7896)
- Issue [7912](https://github.com/389ds/389-ds-base/issues/7912) - dsidm role create-filtered ignores --nsrolefilter and forces an interactive prompt [#7913](https://github.com/389ds/389-ds-base/pull/7913)
- Issue [7908](https://github.com/389ds/389-ds-base/issues/7908) - dsctl cockpit open-firewall --zone passes a malformed argument [#7909](https://github.com/389ds/389-ds-base/pull/7909)
- Issue [7905](https://github.com/389ds/389-ds-base/issues/7905) - man: fix dropped line in 99user.ldif(5) example [#7906](https://github.com/389ds/389-ds-base/pull/7906)
- Issue [7742](https://github.com/389ds/389-ds-base/issues/7742) - memory leak in schema replication [#7894](https://github.com/389ds/389-ds-base/pull/7894)
- Update cockpit-389-ds-npm
- Update github-actions
- Update Rust crate cc to v1.5.1
- Issue [7848](https://github.com/389ds/389-ds-base/issues/7848) - Reject incomplete MD5 and GOST-YESCRYPT hashes [#7849](https://github.com/389ds/389-ds-base/pull/7849)
- Issue [7744](https://github.com/389ds/389-ds-base/issues/7744) - memory leak in search referral handling [#7884](https://github.com/389ds/389-ds-base/pull/7884)
- Issue [7702](https://github.com/389ds/389-ds-base/issues/7702) - memory leak in send\_specific\_attrs() [#7883](https://github.com/389ds/389-ds-base/pull/7883)
- Issue [7745](https://github.com/389ds/389-ds-base/issues/7745) - memory leak in replication replica init [#7892](https://github.com/389ds/389-ds-base/pull/7892)
- Issue [7887](https://github.com/389ds/389-ds-base/issues/7887) - Prevent password reuse when changing multiple passwords [#7888](https://github.com/389ds/389-ds-base/pull/7888)
- Issue [3555](https://github.com/389ds/389-ds-base/issues/3555) - UI - Fix audit issue with npm - colord [#7900](https://github.com/389ds/389-ds-base/pull/7900)
- Issue [4598](https://github.com/389ds/389-ds-base/issues/4598) - Copy attribute syntax hashtables to each worker thread [#5693](https://github.com/389ds/389-ds-base/pull/5693)
- Issue [7701](https://github.com/389ds/389-ds-base/issues/7701) - incorrect operator precedence in snmp\_collator\_start() [#7891](https://github.com/389ds/389-ds-base/pull/7891)
- Issue [7738](https://github.com/389ds/389-ds-base/issues/7738) - memory leak in DNA when it does an extended op [#7893](https://github.com/389ds/389-ds-base/pull/7893)
- Issue [7741](https://github.com/389ds/389-ds-base/issues/7741) - memory leak in VLV search [#7895](https://github.com/389ds/389-ds-base/pull/7895)
- Issue [7835](https://github.com/389ds/389-ds-base/issues/7835) -  rdn can be NULL when passed to bdb\_has\_spaces() in bdb\_upgradedn\_producer()
- Issue [6645](https://github.com/389ds/389-ds-base/issues/6645) - Fix backend state toggle attribute [#7876](https://github.com/389ds/389-ds-base/pull/7876)
- Issue [7837](https://github.com/389ds/389-ds-base/issues/7837) - importing ldif with entry with long attribute name and subtype causes stack-buffer-overflow [#7838](https://github.com/389ds/389-ds-base/pull/7838)
- Issue [6270](https://github.com/389ds/389-ds-base/issues/6270) - heap-use-after-free with pwp dictionary path [#7791](https://github.com/389ds/389-ds-base/pull/7791)
- Issue [7874](https://github.com/389ds/389-ds-base/issues/7874) - Update jemalloc to 5.4.0 [#7875](https://github.com/389ds/389-ds-base/pull/7875)
- Update dependency ubuntu to v26
- Update Rust crate cc to v1.4.7
- Update github/codeql-action digest to 1c5b675
- Fix: DEREF\_AFTER\_NULL [#7868](https://github.com/389ds/389-ds-base/pull/7868)
- Issue [7627](https://github.com/389ds/389-ds-base/issues/7627) - compilation warning [#7869](https://github.com/389ds/389-ds-base/pull/7869)
- Issue [7830](https://github.com/389ds/389-ds-base/issues/7830) - Instance creation fails when `/usr/lib` is read-only [#7831](https://github.com/389ds/389-ds-base/pull/7831)
- Issue [7827](https://github.com/389ds/389-ds-base/issues/7827) - Preserve dsEntryDN case from DN cache [#7828](https://github.com/389ds/389-ds-base/pull/7828)
- Issue [7595](https://github.com/389ds/389-ds-base/issues/7595) - Sync the agent docs with the current CI workflows
- Issue [7863](https://github.com/389ds/389-ds-base/issues/7863) - remove redundant strcmp's in schema superset checking
- Update rust-dependencies to v1.4.6
- Issue [7843](https://github.com/389ds/389-ds-base/issues/7843) - SyntaxWarning in the test suite [#7856](https://github.com/389ds/389-ds-base/pull/7856)
- Issue [7227](https://github.com/389ds/389-ds-base/issues/7227) - Fix dynamic certificates crashes [#7813](https://github.com/389ds/389-ds-base/pull/7813)
- Issue [7506](https://github.com/389ds/389-ds-base/issues/7506) - CLI/UI - Add option to list accounts by status [#7818](https://github.com/389ds/389-ds-base/pull/7818)
- Issue [7627](https://github.com/389ds/389-ds-base/issues/7627) - When it exists configured matching rule for an [#7628](https://github.com/389ds/389-ds-base/pull/7628)
- Issue [7843](https://github.com/389ds/389-ds-base/issues/7843) - SyntaxWarning in lib389/lint.py [#7844](https://github.com/389ds/389-ds-base/pull/7844)
- Issue [7832](https://github.com/389ds/389-ds-base/issues/7832) - remove instance monitor directory when server is removed [#7839](https://github.com/389ds/389-ds-base/pull/7839)
- Issue [7772](https://github.com/389ds/389-ds-base/issues/7772) - double-free when processing an invalid Session Tracking control [#7773](https://github.com/389ds/389-ds-base/pull/7773)
- Issue [7400](https://github.com/389ds/389-ds-base/issues/7400) - 389-ds handles " *" as "*" in ldapsearch command and ignore space characters [#7727](https://github.com/389ds/389-ds-base/pull/7727)
- iadvisories/GHSA-rgxx-hcc4-x3h4 / heap-buffer-overflow in rdn\_av\_swap [#7826](https://github.com/389ds/389-ds-base/pull/7826)
- Issue [7821](https://github.com/389ds/389-ds-base/issues/7821) - Fix Packit release archive sync [#7822](https://github.com/389ds/389-ds-base/pull/7822)
- Bump js-yaml from 4.3.1 to 4.3.2 in /src/cockpit/389-console
- Issue [7823](https://github.com/389ds/389-ds-base/issues/7823) - CI: stabilize test\_controltype\_expired\_grace\_limit [#7824](https://github.com/389ds/389-ds-base/pull/7824)
- rpm: fix ELN build [#7829](https://github.com/389ds/389-ds-base/pull/7829)
- Issue [7815](https://github.com/389ds/389-ds-base/issues/7815) - Support nsslapd-attribute-name-exceptions when adding entries
- Issue [7757](https://github.com/389ds/389-ds-base/issues/7757) - stack-buffer-overflow caused by slapi\_attr\_init\_syntax() [#7759](https://github.com/389ds/389-ds-base/pull/7759)
- Issue [7796](https://github.com/389ds/389-ds-base/issues/7796) - A large received replicaID can overflow the storage buffer [#7797](https://github.com/389ds/389-ds-base/pull/7797)
- Update Rust crate cc to v1.4.5
