---
title: "Releases/1.4.3.42"
---

389 Directory Server 1.4.3.42
-----------------------------

The 389 Directory Server team is proud to announce 389-ds-base version 1.4.3.42.

The new package and version is:

- 389-ds-base-1.4.3.42

Source tarball: [GitHub Releases](https://github.com/389ds/389-ds-base/releases/tag/389-ds-base-1.4.3.42)

### Highlights in 1.4.3.42

- Security fixes for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422), [CVE-2026-117548](https://access.redhat.com/security/cve/CVE-2026-117548), [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469), [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472), [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474), [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584), and [CVE-2026-86344](https://access.redhat.com/security/cve/CVE-2026-86344).
- Fix StartTLS plaintext buffer handling and range searches that returned empty results or failed under write load.
- Fix a heap-use-after-free with the password policy dictionary path and a stack buffer overflow in slapi_attr_init_syntax().
- Reject incomplete MD5 and GOST-YESCRYPT hashes and a large received replicaID that can overflow the storage buffer.
- Fix a build break caused by the password policy dictionary fix on the 1.4.3 branch.
- Migrate pwdchan to the base64 0.23 Engine API.

See [Download](https://www.port389.org/docs/389ds/download.html) for package installation and [Install Guide](https://www.port389.org/docs/389ds/howto/howto-install-389.html) for setup.

Changelog between 389-ds-base-1.4.3.41 and 389-ds-base-1.4.3.42:

- Bump version to 1.4.3.42
- Security fix for [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584)
- Security fix for [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474)
- Security fix for [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469)
- Security fix for [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Issue [3555](https://github.com/389ds/389-ds-base/issues/3555) - UI - Fix audit issue with npm - cockpit console dependencies
- Issue [8157](https://github.com/389ds/389-ds-base/issues/8157) - Build break on 389-ds-base-1.4.3 after Issue [6270](https://github.com/389ds/389-ds-base/issues/6270) [#8158](https://github.com/389ds/389-ds-base/pull/8158)
- Issue [8103](https://github.com/389ds/389-ds-base/issues/8103) - dsconf backend vlv-index add-index --index-it fails to resolve backend [#8185](https://github.com/389ds/389-ds-base/pull/8185)
- Issue [7950](https://github.com/389ds/389-ds-base/issues/7950) - StartTLS: keep conn unreadable until upgrade decision
- Issue [7919](https://github.com/389ds/389-ds-base/issues/7919) - Coordinate PDU writer handoff and buffered reads
- Issue [7919](https://github.com/389ds/389-ds-base/issues/7919) - [CVE-2026-86344](https://access.redhat.com/security/cve/CVE-2026-86344) - Fix worker pool exhaustion via partial LDAP messages (DoS)
- Issue [7921](https://github.com/389ds/389-ds-base/issues/7921) - Fix StartTLS plaintext buffer handling [#7922](https://github.com/389ds/389-ds-base/pull/7922) [#8114](https://github.com/389ds/389-ds-base/pull/8114)
- Issue [7848](https://github.com/389ds/389-ds-base/issues/7848) - Reject incomplete MD5 and GOST-YESCRYPT hashes [#7849](https://github.com/389ds/389-ds-base/pull/7849)
- Issue [6270](https://github.com/389ds/389-ds-base/issues/6270) - heap-use-after-free with pwp dictionary path [#7791](https://github.com/389ds/389-ds-base/pull/7791)
- Issue [7627](https://github.com/389ds/389-ds-base/issues/7627) - When it exists configured matching rule for an [#7628](https://github.com/389ds/389-ds-base/pull/7628)
- iadvisories/GHSA-rgxx-hcc4-x3h4 / heap-buffer-overflow in rdn\_av\_swap [#7826](https://github.com/389ds/389-ds-base/pull/7826)
- Migrate pwdchan to base64 0.23 Engine API
- Update rust-dependencies
- Issue [7723](https://github.com/389ds/389-ds-base/issues/7723) - Range search returns an empty result when its start key is removed [#7724](https://github.com/389ds/389-ds-base/pull/7724)
- Issue [7670](https://github.com/389ds/389-ds-base/issues/7670) - BDB range searches intermittently fail with err=1 under write load [#7671](https://github.com/389ds/389-ds-base/pull/7671)
- Issue [7757](https://github.com/389ds/389-ds-base/issues/7757) - stack-buffer-overflow caused by slapi\_attr\_init\_syntax() [#7759](https://github.com/389ds/389-ds-base/pull/7759)
- Issue [7796](https://github.com/389ds/389-ds-base/issues/7796) - A large received replicaID can overflow the storage buffer [#7797](https://github.com/389ds/389-ds-base/pull/7797)
