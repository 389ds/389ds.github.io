---
title: "Releases/2.8.3"
---

389 Directory Server 2.8.3
--------------------------

The 389 Directory Server team is proud to announce 389-ds-base version 2.8.3.

The new package and version is:

- 389-ds-base-2.8.3

Source tarball: [GitHub Releases](https://github.com/389ds/389-ds-base/releases/tag/389-ds-base-2.8.3)

### Highlights in 2.8.3

- Security fixes for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422), [CVE-2026-117548](https://access.redhat.com/security/cve/CVE-2026-117548), [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469), [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472), [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474), [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584), and [CVE-2026-86344](https://access.redhat.com/security/cve/CVE-2026-86344).
- Fix memory leaks in schema replication, search referral handling, replication initialization, and import.
- Preserve dsEntryDN case and return the exact DN during export.
- Fix LMDB replication core dumps and a stack buffer overflow in slapi_attr_init_syntax().
- Back up the backend before bulk import and fix a shutdown hang after an aborted import.
- Fix StartTLS plaintext buffer handling and outbound SASL bind hangs, and reject invalid PBKDF2 iteration counts.

See [Download](https://www.port389.org/docs/389ds/download.html) for package installation and [Install Guide](https://www.port389.org/docs/389ds/howto/howto-install-389.html) for setup.

Changelog between 389-ds-base-2.8.2 and 389-ds-base-2.8.3:

- Bump version to 2.8.3
- Security fix for [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584)
- Security fix for [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474)
- Security fix for [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469)
- Security fix for [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Issue [3555](https://github.com/389ds/389-ds-base/issues/3555) - UI - Fix audit issue with npm - cockpit console dependencies
- Issue [8103](https://github.com/389ds/389-ds-base/issues/8103) - dsconf backend vlv-index add-index --index-it fails to resolve backend [#8181](https://github.com/389ds/389-ds-base/pull/8181)
- Issue [8154](https://github.com/389ds/389-ds-base/issues/8154) - memory leak when binding with large invalid multi-valued dn
- Issue [7950](https://github.com/389ds/389-ds-base/issues/7950) - StartTLS: keep conn unreadable until upgrade decision
- Issue [7743](https://github.com/389ds/389-ds-base/issues/7743) - Memory leak during import when parent is not in private DB yet
- Issue: #8061 - CVE 2026-117548 - NULL pointer dereference via ModifyDN [#8062](https://github.com/389ds/389-ds-base/pull/8062) [#8091](https://github.com/389ds/389-ds-base/pull/8091)
- Issue [8058](https://github.com/389ds/389-ds-base/issues/8058) - ds-replcheck should ignore the virtual shadowAccount attributes
- Issue [7919](https://github.com/389ds/389-ds-base/issues/7919) - Coordinate PDU writer handoff and buffered reads
- Issue [7919](https://github.com/389ds/389-ds-base/issues/7919) - [CVE-2026-86344](https://access.redhat.com/security/cve/CVE-2026-86344) - Fix worker pool exhaustion via partial LDAP messages (DoS)
- Issue [7263](https://github.com/389ds/389-ds-base/issues/7263) - UI - Use cockpit.file API for temporary file writes [#7590](https://github.com/389ds/389-ds-base/pull/7590)
- Issue [8017](https://github.com/389ds/389-ds-base/issues/8017) - Server can hang at shutdown after an aborted import [#8026](https://github.com/389ds/389-ds-base/pull/8026)
- Issue [7531](https://github.com/389ds/389-ds-base/issues/7531) - Fix LMDB replication regression\_m2 failures and core dumps [#7575](https://github.com/389ds/389-ds-base/pull/7575) [#8011](https://github.com/389ds/389-ds-base/pull/8011)
- Issue [7827](https://github.com/389ds/389-ds-base/issues/7827) - (fix backport) Preserve dsEntryDN case from DN cache [#8004](https://github.com/389ds/389-ds-base/pull/8004)
- Issue [7827](https://github.com/389ds/389-ds-base/issues/7827) - Preserve dsEntryDN case from DN cache [#7828](https://github.com/389ds/389-ds-base/pull/7828) [#7961](https://github.com/389ds/389-ds-base/pull/7961)
- Issue [7806](https://github.com/389ds/389-ds-base/issues/7806) - Preserve dsEntryDN case on modify [#7807](https://github.com/389ds/389-ds-base/pull/7807) [#7971](https://github.com/389ds/389-ds-base/pull/7971)
- Issue [7339](https://github.com/389ds/389-ds-base/issues/7339) - Return the exact DN during export [#7956](https://github.com/389ds/389-ds-base/pull/7956)
- Issue [7921](https://github.com/389ds/389-ds-base/issues/7921) - Fix StartTLS plaintext buffer handling [#7922](https://github.com/389ds/389-ds-base/pull/7922) [#7947](https://github.com/389ds/389-ds-base/pull/7947)
- Issue [7912](https://github.com/389ds/389-ds-base/issues/7912) - dsidm role create-filtered ignores --nsrolefilter and forces an interactive prompt [#7913](https://github.com/389ds/389-ds-base/pull/7913)
- Issue [7908](https://github.com/389ds/389-ds-base/issues/7908) - dsctl cockpit open-firewall --zone passes a malformed argument [#7909](https://github.com/389ds/389-ds-base/pull/7909)
- Issue [7905](https://github.com/389ds/389-ds-base/issues/7905) - man: fix dropped line in 99user.ldif(5) example [#7906](https://github.com/389ds/389-ds-base/pull/7906)
- Issue [7742](https://github.com/389ds/389-ds-base/issues/7742) - memory leak in schema replication [#7894](https://github.com/389ds/389-ds-base/pull/7894)
- Issue [7848](https://github.com/389ds/389-ds-base/issues/7848) - Reject incomplete MD5 and GOST-YESCRYPT hashes [#7849](https://github.com/389ds/389-ds-base/pull/7849)
- Issue [7744](https://github.com/389ds/389-ds-base/issues/7744) - memory leak in search referral handling [#7884](https://github.com/389ds/389-ds-base/pull/7884)
- Issue [7702](https://github.com/389ds/389-ds-base/issues/7702) - memory leak in send\_specific\_attrs() [#7883](https://github.com/389ds/389-ds-base/pull/7883)
- Issue [7745](https://github.com/389ds/389-ds-base/issues/7745) - memory leak in replication replica init [#7892](https://github.com/389ds/389-ds-base/pull/7892)
- Issue [7837](https://github.com/389ds/389-ds-base/issues/7837) - importing ldif with entry with long attribute name and subtype causes stack-buffer-overflow [#7838](https://github.com/389ds/389-ds-base/pull/7838)
- Issue [6270](https://github.com/389ds/389-ds-base/issues/6270) - heap-use-after-free with pwp dictionary path [#7791](https://github.com/389ds/389-ds-base/pull/7791)
- Issue [6596](https://github.com/389ds/389-ds-base/issues/6596) - BUG - Compilation Regresion [#6597](https://github.com/389ds/389-ds-base/pull/6597) [#7866](https://github.com/389ds/389-ds-base/pull/7866)
- Issue [7627](https://github.com/389ds/389-ds-base/issues/7627) - When it exists configured matching rule for an [#7628](https://github.com/389ds/389-ds-base/pull/7628)
- [Backport 389-ds-base-2.8] Issue [7611](https://github.com/389ds/389-ds-base/issues/7611) - PBKDF2 password verification should reject invalid iteration counts [#7852](https://github.com/389ds/389-ds-base/pull/7852)
- iadvisories/GHSA-rgxx-hcc4-x3h4 / heap-buffer-overflow in rdn\_av\_swap [#7826](https://github.com/389ds/389-ds-base/pull/7826)
- Migrate pwdchan to base64 0.23 Engine API
- Update rust-dependencies
- Issue [7823](https://github.com/389ds/389-ds-base/issues/7823) - CI: stabilize test\_controltype\_expired\_grace\_limit [#7824](https://github.com/389ds/389-ds-base/pull/7824)
- Issue [7815](https://github.com/389ds/389-ds-base/issues/7815) - Support nsslapd-attribute-name-exceptions when adding entries
- Issue [7757](https://github.com/389ds/389-ds-base/issues/7757) - stack-buffer-overflow caused by slapi\_attr\_init\_syntax() [#7759](https://github.com/389ds/389-ds-base/pull/7759)
- Issue [7796](https://github.com/389ds/389-ds-base/issues/7796) - A large received replicaID can overflow the storage buffer [#7797](https://github.com/389ds/389-ds-base/pull/7797)
