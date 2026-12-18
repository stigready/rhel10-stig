# RHEL 10 hardening role (`rhel10_stig`)

**Ansible hardening role** for **RHEL 10**, generated from the DISA STIG for Red Hat Enterprise Linux 10 profile (V1R3) in ComplianceAsCode SSG 0.1.83. SSG 0.1.83 implements V1R3 of this STIG. The publisher may have released a newer version, and this role follows ComplianceAsCode, not the publisher's current release.

Part of StigForge, StigReady's public Ansible roles. Role **`rhel10_stig`** · release **`0.3.58`**.

## Before you run this role

Each default below changes how a running host behaves. Read them before you apply the role to a host you depend on.

### The role does not enable FIPS mode on EL10; it only records whether it is on

_Requirement: ComplianceAsCode `stig` profile rule `enable_fips_mode` (CCE-86982-6), severity high._

**What the role does.** Reads /proc/sys/crypto/fips_enabled and prints the value in the run output. It does not enable FIPS mode and does not change the boot configuration.

**Who is affected.** Anyone who expects this role to turn FIPS mode on. On EL10, FIPS mode is set only at install time, by booting the installer with `fips=1`.

**How to change it.** Install the host with `fips=1`. No variable in the role changes this.

**Effect on compliance.** A host installed without `fips=1` is reported as failing the rule by an OpenSCAP scan, whatever this role does.

### Passwords that root sets must meet the password quality rules

_Requirement: RHEL-10-600405 (ComplianceAsCode rule `accounts_password_pam_enforce_root`)._

**What the role does.** Adds `enforce_for_root` to /etc/security/pwquality.conf (creating the file if needed), where the libpwquality package is installed. pam_pwquality then rejects a password root sets (for root or for another user, with passwd) that fails the length and complexity rules, instead of only warning.

**Who is affected.** Administrators and provisioning scripts that set passwords as root through PAM (passwd): a password that does not meet the quality rules in /etc/security/pwquality.conf is now refused.

**How to change it.** Set `rhel10stig_accounts_password_pam_enforce_root: false` (or its STIG id, `rhel10stig_RHEL_10_600405: false`) before the first run. If the role has already run, delete the `enforce_for_root` line from /etc/security/pwquality.conf.

**Effect on compliance.** With `rhel10stig_accounts_password_pam_enforce_root` set to false, the role no longer remediates that STIG rule, and an OpenSCAP scan reports it as failing unless the host already meets it.

### rsyslog logs remote-access activity (auth, authpriv, daemon)

_Requirement: RHEL-10-200647 (ComplianceAsCode rule `rsyslog_remote_access_monitoring`)._

**What the role does.** Where rsyslog is installed, adds `auth.* /var/log/secure`, `authpriv.* /var/log/secure` and `daemon.* /var/log/messages` to /etc/rsyslog.conf if the line is not there. It checks /etc/rsyslog.conf and every *.conf file in /etc/rsyslog.d for a line for each facility, and adds the line when any one of them has none, so a facility already logged from another file can be logged twice. It also writes /etc/rsyslog.d/60-stigready-remote-access.conf with the line `auth.*;authpriv.*;daemon.* /var/log/secure`, and restarts rsyslog when that file changes.

**Who is affected.** Any host running rsyslog: authentication and daemon messages (logins, sudo, sshd) are also written to /var/log/secure and /var/log/messages, which grow faster, and a host that forwards those files sends more. Daemon messages go to /var/log/secure as well as /var/log/messages.

**How to change it.** Set `rhel10stig_rsyslog_remote_access_monitoring: false` (or its STIG id, `rhel10stig_RHEL_10_200647: false`) before the first run. If the role has already run, delete the three lines from /etc/rsyslog.conf, delete /etc/rsyslog.d/60-stigready-remote-access.conf, and restart rsyslog.

**Effect on compliance.** With `rhel10stig_rsyslog_remote_access_monitoring` set to false, the role no longer remediates that STIG rule, and an OpenSCAP scan reports it as failing unless the host already meets it.

### USBGuard allows only the USB devices present when the role runs

_Requirement: RHEL-10-200562 (ComplianceAsCode rule `usbguard_generate_policy`)._

**What the role does.** If /etc/usbguard/rules.conf is missing or empty, runs `usbguard generate-policy` and writes its output there (mode 0600): a policy that allows the USB devices connected at that moment and blocks every other one. A non-empty policy is left as it is. It then enables and starts the usbguard service.

**Who is affected.** A host where USB devices are connected later (keyboards, storage, security keys, smart-card readers, USB passthrough on a virtual machine): while the usbguard service runs, such a device is blocked until it is allowed. A cloud instance with no USB devices at hardening blocks every USB device.

**How to change it.** Set `rhel10stig_usbguard_generate_policy: false` (or its STIG id, `rhel10stig_RHEL_10_200562: false`) before the first run. If the role has already run, allow a device with `usbguard allow-device <id> -p`, or regenerate the policy with the devices attached: `usbguard generate-policy > /etc/usbguard/rules.conf`, then restart usbguard.

**Effect on compliance.** With `rhel10stig_usbguard_generate_policy` set to false, the role no longer remediates that STIG rule, and an OpenSCAP scan reports it as failing unless the host already meets it.

### sudo asks for the password again on every command

_Requirement: RHEL-10-600540 (ComplianceAsCode rule `sudo_require_reauthentication`)._

**What the role does.** Writes `Defaults timestamp_timeout=0` to /etc/sudoers (the value of `rhel10stig_var_sudo_timestamp_timeout`), checking that edit with visudo, and deletes every `Defaults ... timestamp_timeout` line from the files in /etc/sudoers.d (those deletions are not checked with visudo). With 0, sudo never caches a password: every sudo command prompts for it.

**Who is affected.** Administrators, and scripts or automation, that run sudo with a password: they are prompted on every command. A timestamp_timeout someone set in /etc/sudoers.d is removed. Users whose sudoers entry is NOPASSWD are not prompted either way.

**How to change it.** Set `rhel10stig_var_sudo_timestamp_timeout` to the number of minutes sudo should cache a password; the role writes that value. To leave sudo's timeout alone, set `rhel10stig_sudo_require_reauthentication: false` (or its STIG id, `rhel10stig_RHEL_10_600540: false`) before the first run.

**Effect on compliance.** With `rhel10stig_sudo_require_reauthentication` set to false, the role no longer remediates that STIG rule, and an OpenSCAP scan reports it as failing unless the host already meets it. A `rhel10stig_var_sudo_timestamp_timeout` other than the profile's value is written as set; a scan checks the profile's value, so it reports the rule as failing unless the scan is tailored to the same value.

### The role removes nfs-utils, gssproxy, tuned, unbound and gdm

_Requirement: RHEL-10-200010 (package_nfs-utils_removed), RHEL-10-200030 (package_gssproxy_removed), RHEL-10-200040 (package_tuned_removed), RHEL-10-200060 (package_unbound_removed), RHEL-10-200080 (package_gdm_removed)._

**What the role does.** Removes the nfs-utils, gssproxy, tuned, unbound and gdm packages if they are installed. dnf also removes any installed package that requires one of them.

**Who is affected.** A host that mounts NFS shares (nfs-utils), uses Kerberos-secured NFS or other GSS-proxied services (gssproxy), depends on a tuned profile (the kernel defaults return), runs unbound as its DNS resolver, or logs in graphically (gdm: the host boots to a text console).

**How to change it.** Before the first run, set the variable for the package to keep to false (`rhel10stig_package_nfs_utils_removed: false`, `rhel10stig_package_gssproxy_removed: false`, `rhel10stig_package_tuned_removed: false`, `rhel10stig_package_unbound_removed: false`, `rhel10stig_package_gdm_removed: false`), or set the matching STIG id (`rhel10stig_RHEL_10_200010`, `rhel10stig_RHEL_10_200030`, `rhel10stig_RHEL_10_200040`, `rhel10stig_RHEL_10_200060`, `rhel10stig_RHEL_10_200080`) to false. Removing gssproxy also removes every installed package that requires it (list them with `rpm -q --whatrequires gssproxy`; on RHEL 9 that includes nfs-utils), so to keep such a package keep gssproxy too. If the role has already run, reinstall the package with `dnf install`.

**Effect on compliance.** With a variable set to false, the role no longer remediates that STIG rule, and an OpenSCAP scan reports it as failing.

### Failed passwords lock root too, and a locked account stays locked until an administrator unlocks it

_Profiles: stig. Requirement: RHEL-10-600415 (ComplianceAsCode rule `accounts_passwords_pam_faillock_deny_root`), RHEL-10-600425 (`accounts_passwords_pam_faillock_unlock_time`)._

**What the role does.** Configures pam_faillock to lock an account after `rhel10stig_var_accounts_passwords_pam_faillock_deny` (3) failed password attempts within `rhel10stig_var_accounts_passwords_pam_faillock_fail_interval` (900) seconds, adds `even_deny_root` so that root is locked the same way, and sets `unlock_time = 0` (the value of `rhel10stig_var_accounts_passwords_pam_faillock_unlock_time`), so a locked account is never unlocked automatically.

**Who is affected.** Any host where someone can reach a password prompt: the console, a serial console, SSH with password authentication on, and sudo and su, which ask for a password through the same PAM stack. Three wrong passwords, by mistake or on purpose, lock that account, root included, until an administrator runs `faillock --user <name> --reset`. Anyone who can reach the prompt can lock every account whose name they know. Keep a way in that does not need a locked account, or set a non-zero unlock time.

**How to change it.** Set `rhel10stig_var_accounts_passwords_pam_faillock_unlock_time` to a number of seconds (for example `900`) to unlock accounts automatically after that time; the role writes the value you set. To leave root out of the lockout, set `rhel10stig_accounts_passwords_pam_faillock_deny_root: false` (or its STIG id, `rhel10stig_RHEL_10_600415: false`) before the first run. To leave unlock_time alone, set `rhel10stig_accounts_passwords_pam_faillock_unlock_time: false`. If an account is already locked, unlock it with `faillock --user <name> --reset`.

**Effect on compliance.** The STIG check text for RHEL-10-600425 requires `unlock_time = 0`, so another value is a finding against the STIG. The OpenSCAP check of this profile accepts 0 or any larger value, so a scan still reports that rule as passing. With either variable set to false, the role no longer remediates that rule, and an OpenSCAP scan reports it as failing unless the host already meets it.

## Variables

- Per-rule toggles (not every task has one; `defaults/main.yml` lists those that do): `rhel10stig_<rule_id>: true|false`, with each `-` in the rule id written as `_`, e.g. `rhel10stig_firewalld_backend` for rule `firewalld-backend`; or by STIG id with `-` as `_`, e.g. `rhel10stig_<STIG_ID>: false`; global `stigforge_rules_enabled`
- Settings (the ComplianceAsCode `var_*` values): `rhel10stig_var_<name>`, listed in `defaults/main.yml`. The old unprefixed `var_<name>` is deprecated; it is still read when the prefixed variable is not set. `rhel10stig__ssg_default_var_<name>` holds the ComplianceAsCode value the setting falls back to; set the setting, not that key
- Errors: a rule task that raises an error is skipped and the run goes on to the next rule. Every such rule is recorded in `stigforge_failed_rules`, counted in `stigforge_failed_rule_count`, and reported at the end of the run by a task that shows CHANGED with a message starting `WARNING: N STIG/CIS rule(s) failed and were NOT applied:` followed by the list. By default (`stigforge_strict: false`) the play still succeeds, so check that task's result. Set `stigforge_strict: true` to fail the play when any rule failed; use it in CI and image builds so a rule that was not applied fails the build. Gathering package and service facts is not a rule: if it fails, the run stops, because no rule can be applied without them

## Prefer a ready-made image?

StigReady Applied AMIs for AWS are built with a pinned release of this role, scored with OpenSCAP in the
build, and come with a per-version evidence bundle on request. See [https://stigready.com/applied/](https://stigready.com/applied/).

## Requirements

- ansible-core 2.16 or later on the control node, and root on the target (`become: true`).
- These collections, which the role's tasks call. StigForge syntax-checks the role against these versions:

```bash
ansible-galaxy collection install ansible.posix:1.6.2 community.general:10.7.0
```

Example playbook:

```yaml
- hosts: hardened
  become: true
  roles:
    - rhel10_stig
```

The role has no rollback. Take a snapshot of the host first, and run the play with `--check` before you apply it.

## Install

This repository root **is** the Ansible role (Galaxy-style layout). Release metadata and the
scoring helper live under `compliance/` and are not loaded when the role runs.

From **GitHub** (public):

```yaml
# requirements.yml
roles:
  - src: https://github.com/stigready/rhel10-stig
    scm: git
    version: v0.3.58   # or an immutable commit SHA
    name: rhel10_stig
```

```bash
ansible-galaxy role install -r requirements.yml -p ./roles
ansible-playbook -i inventory site.yml   # role: rhel10_stig
```

## Verification status (this release)

This release carries no per-role OpenSCAP score, and no OpenSCAP results ship with it. A container
cannot evaluate most hardening rules, so the role is not scored here. To score a host you hardened
with it, see *Score it yourself*. `compliance/releases/0.3.58/manifest.json` records this.

## Exceptions (excluded from the score gate)

These rules are excluded from the OpenSCAP score gate. Most depend on the network or organization the AMI is deployed into, so the role leaves them to the AMI owner; where the role does enforce a control and only the scanner cannot confirm it, the table says so. Each is tracked in the StigForge policy for this role and listed in the image's POA&M. The shared cloud policy strips a further documented set (for example the bootloader password and smartcard rules).

| Rule | Requirement | What this role does | What the AMI owner does |
|---|---|---|---|
| `network_configure_name_resolution` | RHEL-10-800060 | Keeps `dns` in the `hosts:` line of /etc/nsswitch.conf and leaves /etc/resolv.conf as the build network provided it. It never empties the file and never writes a resolver address. | Configure at least two nameservers for your network after launch (a DHCP option set with two DNS servers, or NetworkManager / resolv.conf settings), as RHEL-10-800060 requires. |
| `selinux_context_elevation_for_sudo` | RHEL-10-700410 | Adds no sudoers line. SSG ships no Ansible remediation for this rule, so the role has nothing to strip; it deliberately does not write the line from the STIG fix text. | Map the administrator login to `sysadm_u` (`semanage login -a -s sysadm_u -r s0-s0:c0.c1023 %wheel`), allow SSH logins for it (`setsebool -P ssh_sysadm_login on`), then add the sudoers line from the STIG. |

## Reports & review

- **[reports/index.html](reports/index.html)** — HTML report index
- **[CHANGELOG.md](CHANGELOG.md)** — release notes

## Score it yourself

This repository ships no OpenSCAP results (see *Verification status*). To score a host you
hardened with this role, run `oscap xccdf eval` on it and score the `results.xml` with this role's
exception list: see **[compliance/README.md](compliance/README.md)**.

## Notices

StigForge and StigReady are independent. They are not affiliated with, endorsed by or certified by the Center for Internet Security, Inc. (CIS), the Defense Information Systems Agency (DISA), the U.S. Department of Defense, NIST, Red Hat or the ComplianceAsCode project. "CIS" and "CIS Benchmarks" are trademarks of the Center for Internet Security, Inc. DISA STIGs are DISA publications. Red Hat and Red Hat Enterprise Linux are trademarks or registered trademarks of Red Hat, Inc. or its subsidiaries in the United States and other countries. Linux is the registered trademark of Linus Torvalds in the U.S. and other countries. All trademarks are the property of their respective owners. This role applies ComplianceAsCode (SSG 0.1.83) remediation from SSG's DISA STIG for Red Hat Enterprise Linux 10 profile. An OpenSCAP score is a measurement, not a certification.

**Login banner.** `dconf_login_banner_contents` and `login_banner_contents` in `defaults/main.yml` default to the DoD Notice and Consent Banner (a U.S. Government information system warning). If the system is not a U.S. Government system, override them with your organization's own text. Overriding the banner text makes the OpenSCAP banner rules fail unless the scan's `login_banner_text` value is tailored to match it or those rules are recorded as exceptions.

## License

Copyright (c) 2026 StigReady.

SPDX licence expression: `MIT AND BSD-3-Clause`.

- **[LICENSE](LICENSE)** — the full text of both licences: MIT for StigReady's role packaging, and
  BSD-3-Clause for the task files derived from [ComplianceAsCode/content](https://github.com/ComplianceAsCode/content)
  (Copyright (c) 2012-2017, Red Hat, Inc.).
- **[NOTICE](NOTICE)** — which files carry the BSD-3-Clause terms, and third-party attribution

## Catalog

- [https://stigready.com/#stigforge](https://stigready.com/#stigforge)

