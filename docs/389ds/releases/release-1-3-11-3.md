---
title: "Releases/1.3.11.3"
---

389 Directory Server 1.3.11.3
-----------------------------

The 389 Directory Server team is proud to announce 389-ds-base version 1.3.11.3.

The new package and version is:

- 389-ds-base-1.3.11.3

Source tarball: [GitHub archive](https://github.com/389ds/389-ds-base/archive/refs/tags/389-ds-base-1.3.11.3.tar.gz)

### Highlights in 1.3.11.3

- Security fixes for [CVE-2025-14905](https://access.redhat.com/security/cve/CVE-2025-14905), [CVE-2026-9064](https://access.redhat.com/security/cve/CVE-2026-9064), [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422), [CVE-2026-11770](https://access.redhat.com/security/cve/CVE-2026-11770), [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469), [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472), [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474), [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584).
- Limit the number of controls per operation.
- Fix str2filter matching rule handling and allow the Attribute Uniqueness plugin to specify match rules in the filter.
- Fix an IPA user-del --preserve failure and Attribute Uniqueness plugin subtree handling on ModRDN.
- Add the missing pamModuleIsThreadSafe schema attribute and validate passwordInHistory for local password policies.

See [Download](https://www.port389.org/docs/389ds/download.html) for package installation and [Install Guide](https://www.port389.org/docs/389ds/howto/howto-install-389.html) for setup.

Changelog between 389-ds-base-1.3.11.2 and 389-ds-base-1.3.11.3:

- Bump version to 1.3.11.3
- Security fix for [CVE-2026-119584](https://access.redhat.com/security/cve/CVE-2026-119584)
- Security fix for [CVE-2026-118474](https://access.redhat.com/security/cve/CVE-2026-118474)
- Security fix for [CVE-2026-118469](https://access.redhat.com/security/cve/CVE-2026-118469)
- Security fix for [CVE-2026-118472](https://access.redhat.com/security/cve/CVE-2026-118472)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- Security fix for [CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- [CVE-2026-11770](https://access.redhat.com/security/cve/CVE-2026-11770) - Fix StartReplicationRequest auth gate response format
- Security fix for [CVE-2026-11770](https://access.redhat.com/security/cve/CVE-2026-11770)
- Issue [7774](https://github.com/389ds/389-ds-base/issues/7774) - Add backport action [#7775](https://github.com/389ds/389-ds-base/pull/7775)
- Issue [7503](https://github.com/389ds/389-ds-base/issues/7503) - Change variable names in libglobs.c to match their definitions [#7564](https://github.com/389ds/389-ds-base/pull/7564)
- Fix build failure: remove merge conflict markers
- Issue [7503](https://github.com/389ds/389-ds-base/issues/7503) - [CVE-2026-9064](https://access.redhat.com/security/cve/CVE-2026-9064) - Fix cherry-pick error
- Issue [7503](https://github.com/389ds/389-ds-base/issues/7503) - [CVE-2026-9064](https://access.redhat.com/security/cve/CVE-2026-9064) - Add a limit to the number controls per operation
- Issue [7284](https://github.com/389ds/389-ds-base/issues/7284) - Creating local password policy succeeds with incorrect passwordInHistory value [#7285](https://github.com/389ds/389-ds-base/pull/7285)
- Security fix for [CVE-2025-14905](https://access.redhat.com/security/cve/CVE-2025-14905)
- Issue [6859](https://github.com/389ds/389-ds-base/issues/6859) - str2filter is not fully applying matching rules
- Issue [6857](https://github.com/389ds/389-ds-base/issues/6857) - uiduniq: allow specifying match rules in the filter
- Issue [4894](https://github.com/389ds/389-ds-base/issues/4894) - IPA failure in ipa user-del --preserve [#4907](https://github.com/389ds/389-ds-base/pull/4907)
- Issue [4763](https://github.com/389ds/389-ds-base/issues/4763) - Attribute Uniqueness Plugin uses wrong subtree on ModRDN [#4871](https://github.com/389ds/389-ds-base/pull/4871)
- Issue [5920](https://github.com/389ds/389-ds-base/issues/5920) - pamModuleIsThreadSafe is missing in the schema
- Issue [6295](https://github.com/389ds/389-ds-base/issues/6295) - test\_password\_modify\_non\_utf8 should set default password storage scheme
- Avoid to use f-strings in 1.3.11
