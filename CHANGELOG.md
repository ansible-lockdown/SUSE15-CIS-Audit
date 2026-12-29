# Changes to SUSE15-CIS-Audit

## CIS Benchmark 2.0.1

## December 2026 - QA fixes

- 6.3.4.2, 6.3.4.3, 6.3.4.4 fail when auditd.conf or its log directory is missing
- 5.2.7 /etc/pam.d/su-l checked, members read from suse15cis_sugroup_members
- 5.4.2.6 any umask 027 or stricter passes, weak value in either file fails
- 5.4.3.3 bashrc and bash.bashrc checked
- 7.1.11, 7.1.12 docker storage skipped
- 7.1.12 subuid and subgid ranges skipped
- run_audit.sh defaults AUDIT_BIN to syver
- README recommends syver 0.23.0 or later (security fix)
- README requirements name syver
- 1.1.1.x deny-list tests read modprobe --showconfig, anchored
- 1.1.1.9 manual review check, no bare modprobe -n -v
- 1.1.2.x mount option tests skip unmounted partitions; fstab patterns anchored
- 1.1.2.1.x /tmp options read from fstab or tmp.mount
- 1.1.2.5.1 NIST800-53R5 meta key
- 1.3.1.2 apparmor=1 and security=apparmor checked on every grub.cfg kernel entry
- 1.4.1 quoted superusers and password_pbkdf2 user matched
- 1.5.1 persistent value read from systemd-sysctl
- 1.6.3 missing /etc/sysconfig/ssh tolerated
- 1.6.4 SHA1 anywhere in hash or sign fails
- 1.6.5 -128 MACs fail
- 1.8.2 banner trimmed, gdm.d file, quoted text accepted
- 1.8.4, 1.8.6, 1.8.8 dconf section headers matched literally
- 1.8.4 idle-delay range fixed
- 1.8.5, 1.8.7, 1.8.9 lock keys found in any locks file
- 1.8.10 Enable=true checked in the xdmcp section only
- 2.1.4 package name bind
- 2.1.19 apache2.socket mask test removed
- 2.1.21 xorg-x11-server* packages, skipped for gui or desktop hosts
- 2.1.22 runs on non-mail servers; postfix main.cf inet_interfaces checked
- 2.3.3.1 chronyd -u root fails
- 3.3.x sysctl config tests anchored per key
- 5.1.x sshd file tests use suse15cis_sshd_config_file
- 5.1.9 ClientAlive values anchored
- 5.1.16 MaxAuthTries anchored
- 5.2.2 use_pty Defaults lists accepted, !use_pty fails
- 5.2.6 timestamp_timeout read from Defaults lines, negative fails
- 5.3.2.1.2 unlock_time 0 or 900 and above
- 5.3.2.1.3 root_unlock_time below 60 fails
- 5.3.2.2.5-5.3.2.2.7 own setting checked, not minlen
- 5.3.2.4.3 yescrypt typo
- 5.4.1.5 INACTIVE range anchored; interactive users checked
- 5.4.1.6 password change dates compared as epoch
- 5.4.2.1, 5.4.2.2 root-only UID and GID 0 checks
- 5.4.2.5 root PATH checked for empty, dot, owner, mode and missing directories
- 5.4.2.7 system accounts read from login.defs UID_MIN, names matched exactly
- 5.4.2.8 no test file written
- 5.4.3.1 commented nologin line passes
- 5.4.3.3 umask patterns anchored
- 6.1.2 AIDE cron line must be uncommented; timer meta fixed
- 6.1.3 audit tool lines anchored
- 6.2.3.6 rsyslog patterns anchored
- 6.3.1.2, 6.3.1.3 every grub.cfg kernel entry checked
- 6.3.2.2, 6.3.2.4 auditd.conf settings anchored
- 6.3.3.x auid from min_int_uid
- 6.3.3.2 rules file check anchored
- 6.3.3.6 privileged command rules checked per SUID/SGID file, on disk and loaded
- 6.3.3.20 immutable check uses benchmark grep
- 6.3.4.3, 6.3.4.4 every file in the audit log directory checked
- 6.3.4.4 log_group read from auditd.conf only
- 6.3.4.5-6.3.4.7 config files checked with find
- 6.3.4.8-6.3.4.10 one file test per audit tool in /usr/sbin
- 7.1.11, 7.1.12 role mount discovery and exclusions, mount filters match the benchmark
- 7.1.13 SUID and SGID files reviewed against package
- 7.2.1 every account shadowed
- 7.2.2 empty password pattern fixed
- 7.2.3 no temp files
- 7.2.9 dot files checked in every interactive home, root excluded as in the role
- vars min_int_uid, suse15cis_sshd_config_file, suse15cis_pass_inactive_lock_days added
- vars journald keepfree 500M/50M
- CISv8 meta keys removed
- syver package discovery added, AUDIT_BIN_MIN_VER 0.16.1
- 1.2.1.1-1.2.2.1, 7.1.11-7.1.13 run_heavy_tests as visible skip
- 1.8.2 banner text matched literally
- 2.1.1-2.1.20 masked services pass when the package is not installed
- 2.1.14 rsync socket test indentation
- 6.3.3.1, 6.3.3.3-6.3.3.19 on-disk rule patterns anchored
- 1.6.2 crypto policy applied, update-crypto-policies --check
- 1.6.6, 1.6.7 effective ssh cipher value, global and openssh scopes included
- 4.2.3 loopback rich rules checked
- 4.2.4 default zone checked
- 5.1.4, 5.1.6 fail when sshd -T returns no value, exact algorithm match
- 5.1.6 umac-128-etm added to the weak MAC list
- 5.4.1.1-5.4.1.3 login.defs checked against the benchmark range
- 6.3.1.4 no task,never rule suppressing syscall auditing
- README variables corrected

## November 2026 - audit test fixes

- 1.3.1.3 checks every loaded profile is in enforce, complain or kill mode
- 1.3.1.4 fails on any profile or process in complain mode
- 1.3.1.3 and 1.3.1.4 fail on unconfined processes
- 2.4.1.8 cron.allow 0640 or more restrictive
- 3.1.1 passes when IPv6 is disabled in the kernel
- 3.1.2 checks each wireless driver module is not loadable, not loaded and deny listed
- 6.2.1 always included
- 6.2.1.4 no longer expects journald stopped when syslog is rsyslog
- 6.2.2 always included, skipped when syslog is rsyslog
- 6.2.2.1.x skipped on suse15cis_system_is_log_server
- 6.2.3.1.1 skipped when no remote log server is set
- 6.2.3.6 skipped on suse15cis_rsyslog_ansiblemanaged
- 6.2.4.1 checks mode, owner and group of every /var/log file
- 6.2.4.1 auditd log_group test removed, covered by 6.3.4.4
- 6.3.3.14 no longer gated on suse15cis_apparmor_disable
- 6.3.4.2 checks every file in the audit log directory
- 7.2.8 checks local interactive users only
- 2.4.1.8 duplicate CIS_ID removed
- suse15cis_rsyslog_ansiblemanaged and suse15cis_system_is_log_server added
- suse15cis_ipv4_required removed

## November 2026 - QA fixes

- 5.1.7 rebuilt, invalid YAML stopped the whole audit
- 1.1.1.1-1.1.1.5 expect install /bin/true or /bin/false
- 1.1.2.7.4, 1.4.1, 1.6.6, 1.6.7 regex closing slash added
- 1.2.1.3 checks repos.d for repo_gpgcheck disabled
- 5.1.3 public host key checks fixed, mode mask 0133
- 5.1.5 weak KEX check matches sshd -T output
- 5.1.8 conf.d Banner grep fixed
- 5.3.2.4.2 remember check fixed
- 5.4.1.1-5.4.1.3 per-user checks list violators, skipped when force_user_* is false
- 5.4.2.6 /root/.bashrc path
- 6.2.2.1.2, 6.2.3.4 read systemd-analyze cat-config
- 6.3.1.2, 6.3.1.3 grub regexes fixed
- 7.2.4-7.2.7 sort before uniq -d
- run_audit.sh OS name and version fallbacks
- goss documentation link updated

# Based on CIS v2.0.1

## September 2026 - assertions that could never pass

- 5.2.4 NOPASSWD entries for suse15cis_sudoers_exclude_nopasswd_list users accepted
- 6.3.4.4 accepted (adm|root); the benchmark says root or audit
- 4.2.2, 4.2.3, 4.2.4 asserted stdout did not contain the text they echo
- 2.1.23 and 7.1.13 asserted no output from commands that always produce some
- 6.2.3.7 asserted stdout did not start with the word it echoes
- manual checks now use stdout: [] and carry an actionable message
- 6.2.1.2 pattern was !/^\d*/, which matches every line; now !/./
- 5.3.2.3.3 second pattern read passwords\*required; now password\s*required
- 2.3.3.1 pointed at /etc/chrony/sources.d and /etc/sysconfig/chrony; now /etc/chrony.d and /etc/sysconfig/chronyd

# August 2026: Alignment with CIS v2.0.1
## August 2026: QA pass fixes

- CONTRIBUTING.rst replaced with the canonical CONTRIBUTING.md and a README Contributing
  section added

- 2.3.3.1 and 2.3.3.2 gated on suse15cis_time_sync_tool "chrony"; the variable is
  "chronyd", so both controls emitted zero assertions in a real audit run
- 5.1.7 asserted AllowUsers/AllowGroups/DenyUsers/DenyGroups unconditionally while
  remediation writes each only when its variable is set, so the control always failed.
  The assertions are now gated, and the four variables are '' rather than YAML null
- 6.2.3.3 carried CIS_ID 6.2.3.2
- 5.4.2.4 accepted only a set password (P); CIS also allows a locked root account (L)
- 1.5.2 negative assertion had a stray / after .*: and could never fire
- 3.3.11 used net\.ipv6\conf\. instead of net\.ipv6\.conf\.
- 1.8.2 to 1.8.10 additionally gated on suse15cis_desktop_required, which remediation
  does not use. goss.yml also gated the whole section_1/cis_1.8 glob on the same
  variable, so with the default false the directory was excluded outright. Both the
  per-file gates and the glob gate are removed; each file gates on suse15cis_gui, as
  remediation does
- vars/CIS.yml: nfs_server and rpc_server were false against remediation's true, which
  inverted the 2.1.10 and 2.1.13 gates in a standalone run
- vars/CIS.yml: removed an Ansible Jinja expression goss cannot template, and four
  variables no test references
- .gitignore held only .github/; replaced with the standard Lockdown set
- update vars with company_title: 'MindPoint Group - A Quantum Sky Company'
- removed standalone file

### Titles
- Goss titles resynced to the v2.0.1 benchmark across 20 files, including
  1.2.1.2, 1.2.1.4, 2.1.6, 2.1.13, 2.2.3, 2.3.1.1, 2.4.1.2-2.4.1.7, 3.3.3,
  3.3.10, 5.1.1, 5.1.2, 5.1.3, 5.1.8, 5.4.2.5 and 6.3.3.7

### Profiles
- meta server/workstation corrected on 13 blocks: 1.1.1.9, 1.8.7, 2.1.12, 2.1.21,
  2.2.2, 3.1.1, 3.1.2, 5.1.10, 5.3.2.1.3, 5.4.1.2
- Level gates raised to level_2 on 2.1.21, 2.2.2, 5.3.2.1.3 and 5.4.1.2, which the
  benchmark lists as Level 2 for both Server and Workstation
- 1.8.6, 1.8.7, 2.1.1, 2.1.2 and 3.1.3 are Level 1 - Server and Level 2 -
  Workstation. Their gates are deliberately held at level_1: gating on the higher
  of the two levels would stop a Level 1 Server audit checking controls a Level 1
  Server has to meet

# 2026 July — QA pass: goss update

- README.md: goss requirement updated >= 0.4.4 -> >= 0.5.0
- README.md: goss documentation URL updated goss-org -> krameff
- run_audit.sh: AUDIT_BIN_MIN_VER updated 0.4.4 -> 0.5.0
- run_audit.sh: goss_installed_version awk updated to NR==1 guard to handle multiline goss -v output

# 2026 May QA Updates
- Fix benchmark_version: corrected to 'v2.0.1' (was '2.0.0')
- Fix run_audit.sh BENCHMARK_VER: added v prefix (was '2.0.1')
- Fix LICENSE: copyright year updated to 2026, MindPoint capitalisation corrected
- Fix section_6/cis_6.2.3/cis_6.2.3.1.2.yml: goss test guarded on rule_6_2_3_1_1 instead of rule_6_2_3_1_2
- Fix goss.yml: section_1/cis_1.8/*.yml glob was missing `: {}` value
- Fix goss.yml: added missing section_5/cis_5.3.1/*.yml glob (directory existed but was never included)
- Fix templates/ansible_vars_goss.yml.j2: uncommented suse15cis_remote_log_host (was commented out; referenced by cis_6.2.3.1.1 goss test)
- Removed rule_1_1_1_10, rule_2_2_6, rule_2_3_3_3, rule_7_2_10 from vars/CIS.yml (none exist in benchmark v2.0.1)
- Fixed 36 goss test title: fields to match benchmark v2.0.1 wording: "permissions on" -> "access to" (2.4.1.x, 5.1.1-3), "SSH" -> "sshd" (5.1.7/12/17/18/19/20/21), "recorded" -> "collected" (6.3.3.15-18), "are configured" -> "is configured" (7.1.4-10), typo "recieve" -> "receive" (6.2.3.1.2), and others
- Contributing added
- updated run_audit.sh for less risk of incorrect OS being discovered
- suse15cis_firewall variable renamed to suse15cis_firewall_package inline with remediation


## February 2026: QA Fixes

### README.md
- Fixed "Suse" to "SUSE" (proper acronym) in title and benchmark reference
- Fixed "This repository is set of" to "This repository is a set of" (missing article)
- Capitalized "## variables" heading to "## Variables"
- Fixed "can be turned on/off or section" to "can be turned on/off per section"
- Fixed "so maybe different" to "so it may be different" (grammar)
- Fixed "remedation" typo to "remediation"
- Fixed "Fot" typo to "For"
- Fixed broken markdown link reference for goss documentation (removed erroneous parentheses)

### run_audit.sh
- Fixed "Script need to run" to "Script needs to run" (subject-verb agreement)
- Fixed "does not met minimum" to "does not meet minimum" (verb tense)

### vars/CIS.yml
- Fixed comment "cryptopolicy" to "Crypto Policy" (section 1.6 heading)
- Fixed section comment "# 1.7" to "# 1.8" for GNOME Display Manager rules (rules are 1.8.x)
- Fixed "pam_quality" to "pam_pwquality" (correct PAM module name, section 5.3.2.2)
- Fixed "This are added" to "These are added" (grammar, section 5.3.2.3)
- Fixed comment "# 5.4.2" to "# 5.4.3" for user default environment (rules are 5.4.3.x)
- Fixed comments "# 6.2.1" to "# 6.3.1" for auditd services (rules are 6.3.1.x)
- Fixed comments "# 6.2.2" to "# 6.3.2" for auditd data retention (rules are 6.3.2.x)
- Fixed comments "# 6.2.3" to "# 6.3.3" for auditd rules (rules are 6.3.3.x)
- Fixed comments "# 6.2.4" to "# 6.3.4" for audit file access (rules are 6.3.4.x)
- Fixed "Noe that" typo to "Note that" (banner text comment)
- Fixed "choses" typo to "chooses" (time sync tool comment)
- Fixed "list of of" to "list of" (duplicate word, 2 occurrences in time server comments)
- Fixed "if exists not changes take place" to "if it exists, no changes take place" (2 occurrences)
- Fixed "dependancy" typo to "dependency" (2 occurrences)
- Fixed "managaed" typo to "managed" (bluetooth service comment)
- Fixed "This control managed" to "This control manages" (bluetooth comment grammar)
- Fixed "aline" typo to "alive" (SSH client alive interval comment)
- Fixed "can must be" to "must be" (AIDE cron day comment)
- Fixed "can must be" to "must be" (AIDE cron month comment)
- Fixed "shoud" typo to "should" (journal config comment)
- Fixed "parctice" typo to "practice" (journald config comment)

### goss.yml
- Fixed missing `: {}` on section_1/cis_1.8/*.yml gossfile entry (syntax consistency)

### Section YAML Files - Spelling Fixes
- section_3/cis_3.3/cis_3.3.11.yml: Fixed "acceptedd" to "accepted" (2 occurrences)
- section_6/cis_6.2.3/cis_6.2.3.1.2.yml: Fixed "recieve" to "receive" (2 occurrences)
- section_3/cis_3.3/cis_3.3.10.yml: Standardized "syn Cookies"/"synCookies" to "SYN Cookies"

### Section YAML Files - CIS ID Corrections
- section_2/cis_2.1/cis_2.1.22.yml: Added missing "|" pipe separator in title
- section_1/cis_1.2.x/cis_1.2.1.2.yml: Fixed incorrect CIS number "1.2.2" to "1.2.1.2" in title
- section_5/cis_5.1/cis_5.1.8.yml: Fixed incorrect CIS number "5.1.5" to "5.1.8" in title and CIS_ID meta

### YAML Lint Summary
- All 287 section YAML files report syntax errors from Go template expressions ({{ }}) -
  this is expected behavior for Goss template files and not actual YAML errors
- standalone.yml has a similar template-related syntax error at line 3 (expected)
- 163 indentation warnings across section files (inherent to the Goss template structure)
- 2 line-length warnings: cis_1.3.1.3.yml (line 9, 336 chars) and cis_7.2.8.yml (line 26, 262 chars)
- vars/CIS.yml passes YAML lint cleanly
