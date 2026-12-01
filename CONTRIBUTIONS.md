# Merged pull requests

Pull requests merged into projects I don't own, as of December 2026.

## ComplianceAsCode/content

- [#15379](https://github.com/ComplianceAsCode/content/pull/15379) Require openssh-server for sshd_limit_user_access on all Ubuntu releases
- [#15378](https://github.com/ComplianceAsCode/content/pull/15378) Check dot directories at any depth below interactive users' homes
- [#15347](https://github.com/ComplianceAsCode/content/pull/15347) Install Debian test packages without recommends in Automatus
- [#15346](https://github.com/ComplianceAsCode/content/pull/15346) Retry the release download in Gate Fedora once
- [#15345](https://github.com/ComplianceAsCode/content/pull/15345) Fix DHCP server package mapping on Debian 13
- [#15344](https://github.com/ComplianceAsCode/content/pull/15344) Fix dconf package detection on Debian 12 and 13
- [#15343](https://github.com/ComplianceAsCode/content/pull/15343) Run the Fedora Automatus tests on ubuntu-24.04
- [#15341](https://github.com/ComplianceAsCode/content/pull/15341) Fix the Automatus SLE15 job on the SLE 16 base image
- [#15337](https://github.com/ComplianceAsCode/content/pull/15337) Install ShellCheck from PyPI in the SLE gate job
- [#15336](https://github.com/ComplianceAsCode/content/pull/15336) Run the Debian Automatus jobs on ubuntu-24.04
- [#15335](https://github.com/ComplianceAsCode/content/pull/15335) Fix permissions_local_var_log test scenarios on Debian
- [#15301](https://github.com/ComplianceAsCode/content/pull/15301) Use the isc-dhcp-server names on Ubuntu 22.04 for the DHCP service rules
- [#15274](https://github.com/ComplianceAsCode/content/pull/15274) Write Ubuntu 26.04 sysctl remediations to /etc/sysctl.d
- [#15272](https://github.com/ComplianceAsCode/content/pull/15272) Map the dconf package to dconf-cli on Debian
- [#15264](https://github.com/ComplianceAsCode/content/pull/15264) Fix aide_build_database on Debian
- [#15160](https://github.com/ComplianceAsCode/content/pull/15160) Fix Debian 12 package names and Debian 13 sysctl remediation
- [#15097](https://github.com/ComplianceAsCode/content/pull/15097) Add CIS Level 1 profiles for Ubuntu 26.04

## QtKeychain

- [#311](https://github.com/frankosterfeld/qtkeychain/pull/311) Fix libsecret deletion of locked entries
- [#304](https://github.com/frankosterfeld/qtkeychain/pull/304) Don't block the GUI thread on KWallet availability probe
- [#300](https://github.com/frankosterfeld/qtkeychain/pull/300) Fix missing Map case in modeToString and stringToMode

## sos

- [#4467](https://github.com/sosreport/sos/pull/4467) &#91;landscape&#93; obfuscate registration_key in client.conf

## OpenSCAP and Debian

- Fixed the Debian packaging with a debdiff so SCE checks work on a `noexec` `/tmp` with only the scanner installed (openscap 1.4.5+dfsg-1). Reported upstream as [OpenSCAP #2414](https://github.com/OpenSCAP/openscap/issues/2414).
