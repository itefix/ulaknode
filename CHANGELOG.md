# Changelog

Versions are [semver](https://semver.org/) and match the Docker Hub image
tags (`ghcr.io/itefix/ulaknode:<version>`).

## 2.11.1 - 2026-12-01

Fixes SMTP bans missing many password guessers. Upgrade recommended.

- The SMTP filter now counts failed logins from clients with a `-` in their host
  name. Before, such clients were never banned, however often they tried.
- Text chosen by the client, such as the user name, can no longer get another
  address banned.
- Upgrading: the filter in an existing volume is replaced at startup if it is
  unchanged. Look for `ulaknode-ban: WARNING` in `docker logs ulaknode`: it
  means a customised `/etc/fail2ban/filter.d/ulaknode-smtp.conf` was left alone.
  Copy the `failregex` lines from
  `/etc/fail2ban.defaults/filter.d/ulaknode-smtp.conf` into it.

## 2.11.0 - 2026-11-30

Fixes Fail2ban, which did not stop password guessing, and adds log rotation.
Upgrade recommended.

- `docker stop` now shuts the services down and exits. Before, the container
  did not exit and was killed when the stop timeout ran out.
- Fixed mail delivery breaking when a sidecar mounted a mail volume that was
  still empty, which changed the ownership of `/var/mail`. The volume now
  holds a `.ulaknode` file, so it is never empty.

- Logs in `/var/log` are now rotated: weekly, or sooner once a log reaches
  100 MB, keeping 4 compressed generations. Before, they grew without limit.
  `ulaknode-logrotate --force` rotates on demand. On the first start after an
  upgrade, logs already over 100 MB are rotated at once, and only the last 4
  generations of any older rotated files are kept.

- SMTP bans are now enforced. Banned clients could still try passwords on
  ports 587 and 25; they are now refused at connect time
  (`smtpd_delay_reject = no`).
- IMAP bans now work. The filter did not match Dovecot 2.4 log lines, and
  Dovecot rejected the configuration written for a ban. Bans are now kept in
  `/etc/dovecot/fail2ban_clients`. An IMAP ban also refuses SMTP login from
  the same address.
- Failed logins are counted over 1 day instead of 10 minutes, so slow guessing
  is caught. Five failures in a day now ban an address for `bantime`.
- The container health check no longer reports a running server as unhealthy.
- Stopping the container no longer logs Fail2ban unban errors.
- Upgrading: settings in existing volumes are updated at startup if they still
  have the shipped values, including `findtime` in
  `/etc/fail2ban/jail.d/ulaknode.conf` if it is `10m`. Look for
  `ulaknode-ban: WARNING` in `docker logs ulaknode`: it means customised
  settings were left alone and need a manual change, see
  [docs/fail2ban.md](docs/fail2ban.md). To exempt your own networks from bans,
  set `ignoreip` in the jails.

## 2.10.0 - 2026-11-26

- `ulaknode-agent` can now use TLS: set `ULAKNODE_AGENT_TLS=yes` to encrypt the
  sidecar channel with the mail certificate. A renewed certificate is picked up
  within a minute. The default stays plaintext on loopback.
- Upgrading: nothing to do. To turn TLS on, the sidecar must support it
  (`ulaknode-web` 1.4.0 or later).

## 2.9.0 - 2026-11-26

- New `ulaknode-block` command: reject mail by sender address, sender domain
  (including subdomains) or a regex on the From header. It refuses blocks that
  would cover a local domain or a large mail provider unless given `--force`.
- Upgrading: the block files are created and added to an existing
  `/etc/postfix/main.cf` at startup. Existing `smtpd_sender_restrictions` and
  `header_checks` entries are kept.

## 2.8.0 - 2026-11-25

- Removed SpamAssassin (spamd and spamass-milter): content scoring is gone;
  inbound filtering is now postscreen/DNSBL, SPF, DKIM and DMARC. Smaller
  image, two fewer daemons. `ulaknode-service`, `ulaknode-errlog` and
  `ulaknode-version` no longer know about it.
- Upgrading: the `ulak_spamassassin` volume (`-v ulak_spamassassin:/etc/spamassassin`)
  is no longer used and can be dropped from your run command / compose file
  and deleted. The obsolete spamass-milter socket is removed automatically from
  an existing `/etc/postfix/master.cf` at startup.

## 2.7.0 - 2026-11-19

- Removed Postgrey (greylisting): the retry delay was too intrusive for
  mail-based OTP and password-reset flows. Smaller image, one less daemon.
  `ulaknode-service`, `ulaknode-errlog` and `ulaknode-version` no longer
  know about it.
- Upgrading: the `ulak_postgrey` volume (`-v ulak_postgrey:/etc/postgrey`) is
  no longer used and can be dropped from your run command / compose file and
  deleted. The obsolete `check_policy_service inet:127.0.0.1:10023` entry is
  removed automatically from an existing `/etc/postfix/main.cf` at startup.

## 2.6.1 - 2026-10-27

- `ULAKNODE_VERSION` is now set correctly inside the image (it was `dev`), so
  `ulaknode-version` reports the real release.
- Image rebuilds run monthly instead of weekly to pick up Debian security
  updates.
- Build summary lists the installed component versions for each architecture.
- Untagged package versions older than one year are pruned automatically.
- Updated support information.

## 2.6.0 - 2026-10-18

- Removed ClamAV: it blocked nothing real in production and cost ~1 GB RAM.
  Smaller image, no signature-update daemon, less attack surface.
- `postscreen_greet_action = enforce`: clients that talk before the banner
  (PREGREET) are now rejected.
- `ulaknode-agent` requires a shared-secret token (`ULAKNODE_AGENT_TOKEN`).

## 2.5.0

- Fail2ban, Unbound-backed DNSBL checks (Spamhaus, SpamCop), opendkim/opendmarc
  logging fixes.

## 2.0.0

- Initial tracked release: Postfix, Dovecot, OpenDKIM/OpenDMARC, policyd-spf,
  Postgrey, SpamAssassin in a single container.
