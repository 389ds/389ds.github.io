---
title: "Releases/3.2.4"
---

389 Directory Server 3.2.4
--------------------------

The 389 Directory Server team is proud to announce 389-ds-base version 3.2.4.

The new package and version is:

- 389-ds-base-3.2.4

Source tarball: [GitHub Releases](https://github.com/389ds/389-ds-base/releases/tag/389-ds-base-3.2.4)

### Highlights in 3.2.4

- Security fixes for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422), [CVE-2026-117548](https://access.redhat.com/security/cve/CVE-2026-117548), [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469), [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472), [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474), [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584), and [CVE-2026-86344](https://access.redhat.com/security/cve/CVE-2026-86344).
- Fix StartTLS plaintext buffer handling and memory leaks in schema replication, search referral handling, replication initialization, and import.
- Back up the backend before bulk import, log the total number of entries in each backend, and fix a shutdown hang after an aborted import.
- Preserve dsEntryDN case, harden the systemd service unit, and add an EPEL 10 target to Packit COPR builds.
- Fix outbound SASL bind hangs and Content Sync plugin queue growth.
- Improve the Cockpit raw-entry view and reindex progress, and fix dsconf vlv-index, dsidm role create-filtered, and dsctl cockpit open-firewall.

See [Download](https://www.port389.org/docs/389ds/download.html) for package installation and [Install Guide](https://www.port389.org/docs/389ds/howto/howto-install-389.html) for setup.

Changelog between 389-ds-base-3.2.3 and 389-ds-base-3.2.4:

- Bump version to 3.2.4
- Security fix for [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584)
- Security fix for [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474)
- Security fix for [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469)
- Security fix for [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Issue [8014](https://github.com/389ds/389-ds-base/issues/8014) - Fix PEP701 f-string violation [#8015](https://github.com/389ds/389-ds-base/pull/8015)
- Issue [3555](https://github.com/389ds/389-ds-base/issues/3555) - UI - Fix audit issue with npm - cockpit console dependencies
- Issue [8103](https://github.com/389ds/389-ds-base/issues/8103) - dsconf backend vlv-index add-index --index-it fails to resolve backend [#8178](https://github.com/389ds/389-ds-base/pull/8178)
- Issue [8154](https://github.com/389ds/389-ds-base/issues/8154) - memory leak when binding with large invalid multi-valued dn
- Issue [8149](https://github.com/389ds/389-ds-base/issues/8149) - Report the task DN for database compaction [#8150](https://github.com/389ds/389-ds-base/pull/8150)
- Issue [7950](https://github.com/389ds/389-ds-base/issues/7950) - StartTLS: keep conn unreadable until upgrade decision
- Issue [7743](https://github.com/389ds/389-ds-base/issues/7743) - Memory leak during import when parent is not in private DB yet
- Issue [8084](https://github.com/389ds/389-ds-base/issues/8084) - Add openldap\_to\_ds legacy .schema conversion
- Issue [8071](https://github.com/389ds/389-ds-base/issues/8071) - Prevent Enter from reloading the Cockpit UI
- Issue [2689](https://github.com/389ds/389-ds-base/issues/2689) - Add internal suffixes to namingContexts [#8067](https://github.com/389ds/389-ds-base/pull/8067)
- Issue: #8061 - CVE 2026-117548 - NULL pointer dereference via ModifyDN [#8062](https://github.com/389ds/389-ds-base/pull/8062) [#8080](https://github.com/389ds/389-ds-base/pull/8080)
- Issue [8058](https://github.com/389ds/389-ds-base/issues/8058) - ds-replcheck should ignore the virtual shadowAccount attributes
- Issue [7919](https://github.com/389ds/389-ds-base/issues/7919) - Coordinate PDU writer handoff and buffered reads
- Issue [8006](https://github.com/389ds/389-ds-base/issues/8006) - Backup backend before bulk import and restore on failure
- Issue [8001](https://github.com/389ds/389-ds-base/issues/8001) - RFE - log total number of entries in each backend
- Issue [8017](https://github.com/389ds/389-ds-base/issues/8017) - Server can hang at shutdown after an aborted import [#8026](https://github.com/389ds/389-ds-base/pull/8026)
- Issue [7531](https://github.com/389ds/389-ds-base/issues/7531) - Fix LMDB replication regression\_m2 failures and core dumps [#7575](https://github.com/389ds/389-ds-base/pull/7575)
- Issue [7879](https://github.com/389ds/389-ds-base/issues/7879) - Outbound SASL bind waits forever while holding krb5\_lock [#7881](https://github.com/389ds/389-ds-base/pull/7881) [#7923](https://github.com/389ds/389-ds-base/pull/7923)
- Issue [7827](https://github.com/389ds/389-ds-base/issues/7827) - Preserve dsEntryDN case from DN cache [#7828](https://github.com/389ds/389-ds-base/pull/7828)
- Issue [2779](https://github.com/389ds/389-ds-base/issues/2779) - Streamline SPEC file for potential inclusion in Fedora [#7784](https://github.com/389ds/389-ds-base/pull/7784)
- Issue [7391](https://github.com/389ds/389-ds-base/issues/7391) - Harden systemd service unit [#7392](https://github.com/389ds/389-ds-base/pull/7392)
- Issue [7709](https://github.com/389ds/389-ds-base/issues/7709) - Add EPEL 10 target to Packit COPR builds [#7721](https://github.com/389ds/389-ds-base/pull/7721)
- Issue [7806](https://github.com/389ds/389-ds-base/issues/7806) - Preserve dsEntryDN case on modify [#7807](https://github.com/389ds/389-ds-base/pull/7807)
- Issue [7877](https://github.com/389ds/389-ds-base/issues/7877) - UI - add view raw entry action [#7878](https://github.com/389ds/389-ds-base/pull/7878)
- Issue [7915](https://github.com/389ds/389-ds-base/issues/7915) - UI - Reindexing single attribute does not show progress in modal [#7916](https://github.com/389ds/389-ds-base/pull/7916)
- Issue [7953](https://github.com/389ds/389-ds-base/issues/7953) - dsrate - should use server's ldif directory location [#7954](https://github.com/389ds/389-ds-base/pull/7954)
- Issue [7921](https://github.com/389ds/389-ds-base/issues/7921) - Fix StartTLS plaintext buffer handling [#7922](https://github.com/389ds/389-ds-base/pull/7922) [#7943](https://github.com/389ds/389-ds-base/pull/7943)
- Issue [7912](https://github.com/389ds/389-ds-base/issues/7912) - dsidm role create-filtered ignores --nsrolefilter and forces an interactive prompt [#7913](https://github.com/389ds/389-ds-base/pull/7913)
- Issue [7908](https://github.com/389ds/389-ds-base/issues/7908) - dsctl cockpit open-firewall --zone passes a malformed argument [#7909](https://github.com/389ds/389-ds-base/pull/7909)
- Issue [7905](https://github.com/389ds/389-ds-base/issues/7905) - man: fix dropped line in 99user.ldif(5) example [#7906](https://github.com/389ds/389-ds-base/pull/7906)
- Issue [7742](https://github.com/389ds/389-ds-base/issues/7742) - memory leak in schema replication [#7894](https://github.com/389ds/389-ds-base/pull/7894)
- Issue [7848](https://github.com/389ds/389-ds-base/issues/7848) - Reject incomplete MD5 and GOST-YESCRYPT hashes [#7849](https://github.com/389ds/389-ds-base/pull/7849)
- Issue [7744](https://github.com/389ds/389-ds-base/issues/7744) - memory leak in search referral handling [#7884](https://github.com/389ds/389-ds-base/pull/7884)
- Issue [7702](https://github.com/389ds/389-ds-base/issues/7702) - memory leak in send\_specific\_attrs() [#7883](https://github.com/389ds/389-ds-base/pull/7883)
- Issue [7745](https://github.com/389ds/389-ds-base/issues/7745) - memory leak in replication replica init [#7892](https://github.com/389ds/389-ds-base/pull/7892)
- Issue [7887](https://github.com/389ds/389-ds-base/issues/7887) - Prevent password reuse when changing multiple passwords [#7888](https://github.com/389ds/389-ds-base/pull/7888)
- Issue [4598](https://github.com/389ds/389-ds-base/issues/4598) - Copy attribute syntax hashtables to each worker thread [#5693](https://github.com/389ds/389-ds-base/pull/5693)
- Issue [7835](https://github.com/389ds/389-ds-base/issues/7835) -  rdn can be NULL when passed to bdb\_has\_spaces() in bdb\_upgradedn\_producer()
- Issue [7837](https://github.com/389ds/389-ds-base/issues/7837) - importing ldif with entry with long attribute name and subtype causes stack-buffer-overflow [#7838](https://github.com/389ds/389-ds-base/pull/7838)
- Issue [6270](https://github.com/389ds/389-ds-base/issues/6270) - heap-use-after-free with pwp dictionary path [#7791](https://github.com/389ds/389-ds-base/pull/7791)
- Issue [7863](https://github.com/389ds/389-ds-base/issues/7863) - remove redundant strcmp's in schema superset checking
- Issue [7506](https://github.com/389ds/389-ds-base/issues/7506) - CLI/UI - Add option to list accounts by status [#7818](https://github.com/389ds/389-ds-base/pull/7818)
- Issue [7627](https://github.com/389ds/389-ds-base/issues/7627) - When it exists configured matching rule for an [#7628](https://github.com/389ds/389-ds-base/pull/7628)
- Issue [7772](https://github.com/389ds/389-ds-base/issues/7772) - double-free when processing an invalid Session Tracking control [#7773](https://github.com/389ds/389-ds-base/pull/7773)
- iadvisories/GHSA-rgxx-hcc4-x3h4 / heap-buffer-overflow in rdn\_av\_swap [#7826](https://github.com/389ds/389-ds-base/pull/7826)
- Issue [7823](https://github.com/389ds/389-ds-base/issues/7823) - CI: stabilize test\_controltype\_expired\_grace\_limit [#7824](https://github.com/389ds/389-ds-base/pull/7824)
- Issue [7815](https://github.com/389ds/389-ds-base/issues/7815) - Support nsslapd-attribute-name-exceptions when adding entries
- Issue [7757](https://github.com/389ds/389-ds-base/issues/7757) - stack-buffer-overflow caused by slapi\_attr\_init\_syntax() [#7759](https://github.com/389ds/389-ds-base/pull/7759)
- Issue [7796](https://github.com/389ds/389-ds-base/issues/7796) - A large received replicaID can overflow the storage buffer [#7797](https://github.com/389ds/389-ds-base/pull/7797)
- Issue [7567](https://github.com/389ds/389-ds-base/issues/7567) - Content Sync plugin unbounded queue growth and race conditions [#7568](https://github.com/389ds/389-ds-base/pull/7568)
