# Brute-force protection with Fail2ban

ulaknode runs Fail2ban **inside** the container as one of its supervised
services — no separate install, no host bind-mounts. It starts
automatically with the rest of the stack.

Fail2ban's default ban action writes `iptables` rules, which don't work
from inside a container's network namespace. Instead, ulaknode's Fail2ban
is configured with a custom action that bans at the application layer:
it edits the same access-control tables Postfix and Dovecot already read
(a Postfix `cidr` access table for SMTP, a Dovecot `deny` passdb keyed on
the client address for IMAP) rather than touching the network stack. That means it
needs no elevated container privileges (`NET_ADMIN`/`--privileged`) — it
only needs what it already has: read access to `/var/log` and write
access to `/etc/postfix`/`/etc/dovecot`.

```
attacker → Postfix/Dovecot reject at the application layer (Fail2ban bans here)
```

**This stops credential-stuffing and brute-force login attempts, not
volumetric floods.** A banned IP still completes the TCP handshake and
is then refused — that's fine for repeated bad logins, but actual
flood/DoS protection is a host- or network-edge concern (rate-limiting
at your firewall or provider), outside what an application-layer ban can
do.

What's already protecting you in addition to this:

- **Dovecot `auth_failure_delay`** — slows down IMAP password guessing
- **Postfix connection/rate limits** (`smtpd_client_connection_rate_limit`,
  `smtpd_client_message_rate_limit`, etc.) — caps how much a single IP can
  do even before Fail2ban reacts

> RBL/DNSBL blocklist checking (Spamhaus Zen, SpamCop) runs via `postscreen`
> ahead of Fail2ban, backed by a dedicated Unbound resolver so queries
> aren't misclassified as coming from a shared/open resolver. See
> `docs/self-hosted.md` for details.

---

## The two jails

| Jail | Watches | Triggers on |
|---|---|---|
| `ulaknode-smtp` | `/var/log/mail.log` | SASL auth failures, unauthorized RCPT attempts |
| `ulaknode-imap` | `/var/log/dovecot.log` | IMAP login failures |

Both default to `maxretry = 5`, `findtime = 1d`, `bantime = 1h`. The long
window is deliberate: password guessing is often spread over many addresses,
each trying only a few times an hour. It also means five wrong passwords in a
day from one address are enough, for example from a device that still has an
old password.

What a banned address gets:

| Jail | Effect |
|---|---|
| `ulaknode-smtp` | Postfix refuses the connection on 25 and 587 before `AUTH`. IMAP is not affected. |
| `ulaknode-imap` | Dovecot rejects every login, even with the right password. This covers IMAP (993) and SMTP `AUTH` (25/587), since Postfix authenticates through Dovecot. Inbound mail is not affected. |

### How SMTP bans are enforced

The ban table is checked in `smtpd_client_restrictions`, both in `main.cf` and
in the `submission` service in `master.cf`, with `smtpd_delay_reject = no` so
that the check runs at connect time. With the Postfix default (`yes`) it would
only run at `RCPT TO`, which a password-guessing client never reaches.

If you customise these settings:

- Keep `check_client_access cidr:/etc/postfix/fail2ban_clients` first in every
  `smtpd_client_restrictions`, including per-service overrides.
- While `smtpd_delay_reject = no`, don't put `permit_sasl_authenticated,reject`
  (or anything else that depends on authentication) in client or HELO
  restrictions. Nobody has authenticated at that point, so **every user would be
  locked out**. Require authentication in `smtpd_relay_restrictions` instead.

---

## Inspecting and managing bans

The ban *mechanism* changed, but the Fail2ban CLI you'd normally reach
for is unchanged — it's just running inside the container now:

```bash
docker exec ulaknode fail2ban-client status
docker exec ulaknode fail2ban-client status ulaknode-smtp
docker exec ulaknode fail2ban-client status ulaknode-imap
```

To unban an IP manually:

```bash
docker exec ulaknode fail2ban-client set ulaknode-smtp unbanip <ip>
docker exec ulaknode fail2ban-client set ulaknode-imap unbanip <ip>
```

To see exactly what's being enforced at the Postfix/Dovecot layer:

```bash
docker exec ulaknode cat /etc/postfix/fail2ban_clients
docker exec ulaknode cat /etc/dovecot/fail2ban_clients
```

The Dovecot list holds one hex-encoded address per line. To decode it:

```bash
docker exec ulaknode python3 -c \
  'for l in open("/etc/dovecot/fail2ban_clients"):
    if l[0] != "#": print(bytes.fromhex(l.strip().rstrip(":")).decode())'
```

---

## Tuning

Edit `/etc/fail2ban/jail.d/ulaknode.conf` (persisted in the
`ulak_fail2ban` volume, survives restarts and upgrades), then reload:

```bash
docker exec ulaknode vi /etc/fail2ban/jail.d/ulaknode.conf
docker exec ulaknode ulaknode-service reload fail2ban
```

### Exempting your own networks

Add `ignoreip` to each jail to keep trusted addresses from being banned:

```ini
ignoreip = 127.0.0.1/8 ::1 192.0.2.0/24
```

### Persistent, escalating bans

By default, `bantime` is fixed and bans reset on their own after it
expires. For repeat offenders, add progressive escalation:

```ini
# /etc/fail2ban/jail.d/ulaknode.conf — add to each jail:
bantime.increment = true
bantime.maxtime = 30d
```

Each further ban of the same address then lasts twice as long as the one
before, up to `bantime.maxtime`. With `bantime = 1h`: 1h, 2h, 4h, 8h, and so
on, up to 30 days.

Earlier versions of this guide also listed `bantime.multiplier = 24`. Fail2ban
has no such option and ignores it, so you can remove the line.

---

## Troubleshooting

- **A ban isn't clearing / a legitimate IP got stuck banned:** first try
  the normal unban command above. If that doesn't work (e.g. Fail2ban's
  own state and the enforcement files have gotten out of sync), remove
  the entry directly and reload:

  ```bash
  docker exec ulaknode ulaknode-ban unban <ip> smtp
  docker exec ulaknode ulaknode-ban unban <ip> imap
  ```

- **Fail2ban isn't banning anything:** check it's running
  (`docker exec ulaknode ulaknode-service status fail2ban`) and check its
  own log for filter/action errors:
  `docker exec ulaknode ulaknode-errlog fail2ban`.

- **`ulaknode-ban: WARNING` in `docker logs ulaknode`:** the startup check
  found customised settings that it won't change on its own. Until you adjust
  them as described under [How SMTP bans are
  enforced](#how-smtp-bans-are-enforced), the ban the warning describes is not
  fully effective. If the warning names a filter file, copy the `failregex`
  lines from the same file under `/etc/fail2ban.defaults/filter.d/` into it,
  then run `ulaknode-service reload fail2ban`.

- **Bans don't survive a container restart the way you'd expect:**
  confirm the `ulak_fail2ban` volume is actually mounted — without it,
  Fail2ban's ban-tracking database resets on every restart and it will
  never issue the matching unban for anything it forgot about.
