# SOCFortress UBA

**User Behavior Analytics for SOCFortress CoPilot.** UBA learns how each person and computer
normally behaves, from the Wazuh and Microsoft 365 data CoPilot already collects, and raises an alert
when the unusual things it notices add up. Analysts read a handful of alerts that each tell a story,
instead of thousands of events.

This repository is everything needed to run it: a Docker Compose file that pulls the public images,
a settings template, and this guide. Nothing is built here, and nothing is installed on your users'
machines.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/how-it-works-dark.svg">
  <img alt="Endpoints and Microsoft 365 send events to Wazuh and Graylog; Graylog sends a copy of the behavior events to SOCFortress UBA on its own VM, which also reads history from the Wazuh indexer; UBA sends alerts to CoPilot and CoPilot talks to UBA's API" src="docs/images/how-it-works-light.svg">
</picture>

## Why it helps

Attacks rarely trip one loud alarm. An account takeover looks like a sign-in from somewhere new, a
password-only sign-in, a forwarding rule, a burst of downloads: each one ordinary enough to ignore on
its own. UBA scores each unusual thing as a **finding** worth some risk points. Points add up per
person or computer and fade over time; when they reach the threshold, UBA raises **one alert** that
lists every finding behind it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/risk-adds-up-dark.svg">
  <img alt="Step chart of one account's risk over a morning: a new country (+30), a new device type (+10), a first legacy sign-in (+25) and mail forwarding (+30) stay below the 100-point threshold; a download spike (+25) takes it to 118 and UBA raises one alert with all five findings" src="docs/images/risk-adds-up-light.svg">
</picture>

It also turns volume into something a person can read:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/noise-to-signal-dark.svg">
  <img alt="SOCFortress lab, early October 2026, a large Microsoft 365 tenant plus Wazuh endpoints: about 500,000 events a day become about 110 findings a day, plus about 940 Wazuh alerts a day weighed as context, and 14 UBA alerts in 5 days" src="docs/images/noise-to-signal-light.svg">
</picture>

What that means for a SOC:

- **Fewer, better alerts.** One alert per person or computer with its whole story, not one per event.
  Wazuh's own alerts add context with capped points, so a noisy rule cannot raise an alert alone.
- **Each customer's normal, not a generic one.** Baselines are per person, per computer and per
  customer: a sign-in from Lisbon is unusual for one user and routine for another.
- **Explainable.** Every finding says what was unusual and links to the original records.
- **It learns from your verdicts.** Closing an alert as a false positive in CoPilot quiets the rules
  behind it for that person for 30 days.
- **Nothing new to deploy on endpoints.** It reads the events Wazuh and Graylog already collect.
- **Your data stays in your network.** UBA runs on your VM, uses offline location databases, and
  sends nothing to outside services.

## What it watches

50 rules in seven groups. Most first learn what is normal (usually 7 to 14 days) and stay quiet until
then. CoPilot's User Behavior page explains each rule in plain words.

| Group | Rules | Examples |
|---|---|---|
| Sign-ins | 17 | new country or network, impossible travel, password spraying against Microsoft 365, brute force against a real account, failures then a success, first legacy (password-only) sign-in, privileged logon at an unusual hour |
| Accounts and privileges | 9 | added to an admin role or group, a user created by an application that never created one before, MFA method changed after a risky sign-in, privileged password reset, account created and deleted within a day, security log cleared |
| Email | 5 | inbox rule after a sign-in from a new country, forwarding to another address, access to another mailbox, sending as another mailbox |
| Microsoft 365 apps and policies | 5 | consent to an app with mail or file access, credentials added to an application, Conditional Access changed |
| Files and data | 5 | downloads or deletions far above the user's normal, copies to USB or cloud, first anonymous sharing link |
| Programs | 4 | a program never seen on the host or in the organisation, a new software vendor, unusual parent and child processes |
| Computer changes | 5 | new local administrator or account, new auto-start service, new listening port, a browser extension no other computer has |

## How it plugs into CoPilot

1. **Connector.** CoPilot connects to UBA's API with one API key that covers all customers
   (Platform → Connectors → SOCFortress UBA).
2. **One click per customer.** On CoPilot's User Behavior page, **Set up UBA** registers the customer
   with UBA and creates its Graylog routing: a feed stream and pipeline next to the customer's Wazuh
   and Microsoft 365 streams, an output to UBA, and the stream that brings UBA's alerts back. UBA then
   learns from the customer's history (14 days by default, alerting off) and starts scoring new
   activity. If Microsoft 365 is added to the customer later, **Setup → Run setup again** brings it in.
3. **Alerts in Incident Management.** UBA's alerts appear in CoPilot's Incident Management like any
   other source, with the person or computer, its risk and the findings behind it.
4. **The User Behavior page.** Users and computers ranked by risk, each one's findings and risk over
   time, the original events behind a finding, verdicts and suppressions, backtests of rules over
   recent days, feed health per source, and a plain-language guide to every rule.

## Requirements

- A Linux VM with Docker Engine and Docker Compose v2. Start with **4 vCPU, 8 GB of memory and 50 GB
  of disk**; the stack's memory limits total about 4 GB. Large Microsoft 365 tenants (thousands of
  users) need more disk for Postgres over time.
- The VM on the same private network (VLAN) as Graylog, the Wazuh indexer and CoPilot.
- The indexer must keep at least the history new customers learn from (14 days by default).
- CoPilot with the SOCFortress UBA connector (User Behavior page).
- A larger UDP receive buffer on the VM (step 1). Graylog sends the feed over UDP in bursts, and
  Linux's default buffer loses most of them.

### Network

| From | To | Port | What |
|---|---|---|---|
| CoPilot | UBA VM | 8010/tcp | UBA's API |
| Graylog | UBA VM | 12201/udp (and 12201/tcp for outputs set up before UBA 1.4.6) | the UBA feed (GELF) |
| UBA VM | Graylog | 12204/tcp | UBA's alerts (the "UBA ALERTS" input that setup creates) |
| UBA VM | Wazuh indexer | 9200/tcp | history and evidence |
| UBA VM | CoPilot | 5000/tcp | creating Incident Management alerts |

## Install

### 1. Get this repository on the VM

```bash
git clone https://github.com/socfortress/socfortress-uba-deploy.git /opt/socfortress-uba
cd /opt/socfortress-uba
cp .env.example .env && chmod 600 .env

# Graylog sends the UBA feed over UDP, in bursts: raise the kernel's UDP receive buffer limit.
echo 'net.core.rmem_max = 33554432' > /etc/sysctl.d/90-socfortress-uba.conf
sysctl -p /etc/sysctl.d/90-socfortress-uba.conf
```

Optional: `UBA_GELF_UDP_ALLOWED=["<graylog-ip>/32"]` in `.env` accepts the feed only from Graylog.

### 2. Fill in `.env`

Replace every `<...>` value. `<uba-ip>`, `<graylog-ip>`, `<indexer-ip>` and `<copilot-ip>` are those
hosts' addresses on the private network.

- `POSTGRES_PASSWORD`: `openssl rand -hex 24`
- `UBA_SECRET_KEY`: `openssl rand -base64 32 | tr '+/' '-_'`. Keep it: it encrypts stored secrets
  (such as Entra app secrets), and a new key means entering them again.
- `UBA_INDEXER__PASSWORD`: the Wazuh indexer's admin password.
- `UBA_COPILOT_USERNAME` / `UBA_COPILOT_PASSWORD`: a CoPilot service account for UBA's alerts. Create
  it in CoPilot with the **analyst** role and **without 2FA**.

Optional: put MaxMind **GeoLite2-City.mmdb** and **GeoLite2-ASN.mmdb** (free MaxMind account) in
`data/geoip/`. They add countries and networks to sign-ins; without them the new-country,
new-network and impossible-travel rules stay quiet.

### 3. Start it

```bash
docker compose pull
docker compose up -d
curl -s http://<uba-ip>:8010/healthz          # {"status":"ok","version":"..."}
docker compose ps                             # api, gelf, worker healthy; migrate exited 0
```

### 4. Create CoPilot's API key

One key for all customers, current and future. Scope `admin` lets CoPilot set customers up as well as
read and triage; CoPilot still checks each user's access to each customer.

```bash
docker compose exec api uba-admin api-keys create --name copilot --scope admin --tenants '*'
```

The key is shown once: copy it now.

### 5. Connect CoPilot

In CoPilot: **Platform → Connectors → SOCFortress UBA**. URL `http://<uba-ip>:8010`, the API key from
step 4, then **Verify**. The User Behavior page appears.

### 6. Set each customer up

Provision the customer in CoPilot as usual (Wazuh, and Microsoft 365 if they have it). Then open
**User Behavior**, pick the customer and click **Set up UBA**. The card shows UBA learning from the
customer's history and turns live when it reaches the present.

Optionally, the same card deploys UBA's Wazuh rules for Windows password changes and resets. That
restarts the Wazuh manager: check afterwards that your log shipper still sends alerts.

## Operate

**Preview Windows services and TCP listeners.** Check whether an automatic service owns
a new TCP listener or a different executable has taken over an existing socket. This
preview leaves scoring and alerts unchanged. The worker needs read access to Wazuh
agent monitoring, customer labels, services and ports.

**Schedule hourly captures (1.13.0 or later).** Collection is off by default. After upgrading,
replace `CUSTOMER_CODE` with an active customer's code and add this line to `.env`.

```dotenv
UBA_SERVICE_LISTENER_TENANTS=["CUSTOMER_CODE"]
```

List only customers that have opted in. Use explicit codes, for example `["lab","branch-2"]`.
From the deployment directory, run `docker compose up -d --no-deps worker` to apply the change.
The worker checks the current UTC hour on startup and again each hour. It skips recorded
attempts after a restart. Wazuh only has current inventory, so missed hours stay empty.
This schedule is independent of `UBA_INVENTORY_EVERY_S`.

Postgres retains the current hour and the previous 719 hours. To stop collecting, remove
a code or set the list to `[]` and apply the change again. Hourly cleanup continues after
opt-out. During downtime, reports and exports still exclude expired data. Cleanup resumes
when the worker starts.

**Check coverage and replay.** Replace `CUSTOMER_CODE` in the commands below. Check coverage
before interpreting results. Both `coverage` and `export` accept 1 to 30 days and default to 30.

```sh
docker compose exec -T worker uba-admin service-listeners coverage --tenant CUSTOMER_CODE --days 7
```

The report separates missing hours, failed scans, empty scans and incomplete inventories.
`usable_hours` counts hours with at least one host reporting both services and listeners.
The window includes the current hour and time before opt-in. Use `compressed_bytes` to
estimate storage, allowing extra space for database overhead and backups.

After the same host appears in at least two usable captures, export the customer's history
to a new file and run the offline comparison. Keep each customer's files separate. They contain hostnames,
executable paths and network addresses. Protect exports and backups as SIEM data and
manage their retention separately.

```sh
umask 077
mkdir -p "$HOME/uba-previews"
history_file=$(mktemp "$HOME/uba-previews/CUSTOMER_CODE-export.jsonl.XXXXXX") &&
docker compose exec -T worker uba-admin service-listeners export --tenant CUSTOMER_CODE \
  > "$history_file" && \
docker compose exec -T worker uba-admin service-listeners replay --tenant CUSTOMER_CODE \
  < "$history_file"
```

From UBA 1.14.0, you can replay the retained history directly, with no export file.

```sh
docker compose exec -T worker uba-admin service-listeners replay --tenant CUSTOMER_CODE \
  --from-history --days 7
```

Both replays report `host_coverage`: how many Windows hosts were seen, how many could be
compared at least once, and why the others were skipped. Check it first. A host that never
appears in two captures in a row is never compared, even when every hour is usable.

For manual collection (1.12.0 or later), append one observation per run to a separate
file. Use that file as input to `replay`. The manual command writes only to standard output.

```sh
umask 077
mkdir -p "$HOME/uba-previews"
docker compose exec -T worker uba-admin service-listeners capture --tenant CUSTOMER_CODE \
  >> "$HOME/uba-previews/CUSTOMER_CODE.jsonl"
```

A gap over two hours resets the baseline. Review `samples.additional` for changes missed
by both built-in inventory rules and `peer_context` for possible software rollouts.
A PID change alone produces no candidate. Inventory cannot establish who installed a
service or whether the listener is reachable through a firewall.

**Review users created by applications.** Starting with UBA 1.14.0,
`account.created_by_new_app` opens an alert the first time an application creates a
Microsoft 365 user for a customer. Directory sync, guest invitations and mailboxes created
in Exchange or Bookings are left out. After you upgrade, each application that creates users
is reported once per customer, the next time it does. If nobody recognizes the application,
disable it and the new account, then review the application's permissions and secrets. The
rules for application credentials, permissions, consents and password resets report
applications too, starting with this version.

**Review Microsoft 365 sign-ins after a password spray.** Starting with UBA 1.11.0,
`auth.legacy_success_after_spray` shows whether the sign-in IP also failed against the
same account in the same tenant during the preceding 24 hours. A match links to the
earlier failure when its Graylog ID is available. The score stays at 60 base points by
default, regardless of the IP comparison.

To see what would change if the rule required a match, replace `CUSTOMER_CODE` with
the tenant code and run this in the deployment directory.

```sh
docker compose exec worker uba-admin backtest --tenant CUSTOMER_CODE --days 7 --preview-spray-ip
```

The preview compares findings, effective points and alert counts without changing live
scoring. Check `truncated` and `office365_docs` before interpreting the results. Review
both `unmatched` and `unknown` examples. A sign-in can use a different address, and
incomplete evidence can prevent a comparison.

**Preview unusual mailbox access by applications.** Starting with UBA 1.14.0, a backtest can
show hours when a Microsoft 365 application read many more distinct mailboxes than it
usually does. Replace `CUSTOMER_CODE` and run this in the deployment directory.

```sh
docker compose exec worker uba-admin backtest --tenant CUSTOMER_CODE --days 1 --preview-app-mailbox-access
```

It needs `MailItemsAccessed` records in the customer's Office 365 feed and at least seven
earlier active days for each application. Check `coverage` first. Zero comparable hours means
nothing could be assessed, and says nothing about whether access was normal. Compare
`expanded` hours with the customer's backup and retention schedules before drawing
conclusions. Live scoring and alerts are unchanged.

For customers with more than about 60,000 Microsoft 365 records a day, add
`--filter 'data_office365_Operation:MailItemsAccessed'`. Without it the replay can reach its
limit of 2 million records. The report then says `truncated` and leaves out the comparison.

**Review Wazuh findings on Office 365 users.** Starting with UBA 1.10.0, a qualifying
Wazuh rule on an Office 365 audit record adds risk to the user and keeps the Graylog
evidence ID. For example, rule `91724` on a level-10 download contributes 20 points by
default. Repeated verdicts receive fewer points and share the user's native risk cap.
To tune that rule for one customer's Office 365 feed, use
`uba-admin overrides set --tenant <customer> --integration office365 --rule 91724 --score <points>`.

**Tune repeat alert openings.** With UBA 1.9.0 or later, a tenant can require new risk points
before an alert reopens on accumulated risk after its 24-hour cooldown. The minimum defaults
to zero. Read `reopening_minimum` in `GET /v1/tenants/{customer_code}/rule-settings`.
Set `min_fresh_risk` with `PUT /v1/tenants/{customer_code}/risk-policy/reopening` using a
tenant-authorized write key. Setting it to zero disables the minimum.

**Correct an account link.** With UBA 1.8.0 or later and a compatible CoPilot build, admins can
open **Correct link** on a computer or **Unlink or move** on an identity. Select the aliases and
choose a separate account or an existing account in the same customer. Future events use the
corrected owner. Earlier findings keep their recorded owner. **Directory → Identity review**
lists changes, lets admins cancel a queued request, and offers **Undo merge** when the UBA
worker recorded enough history to restore the original identities.

**Health.** CoPilot's User Behavior page shows each source's feed health (lagging, quiet, repeating).
On the VM:

```bash
docker compose ps
docker compose logs --tail 50 worker          # a "stats" line every minute
docker compose exec api uba-admin tenants list   # each customer: live, or how far its history replay got
```

**Monitoring (Prometheus).** UBA serves metrics at `http://<uba-ip>:8010/metrics`: whether the worker
and GELF receiver are running, documents and findings per customer, the event queue, and each
customer's onboarding, processing lag and feed health. Create a read-only key for Prometheus and add a
scrape job:

```bash
docker compose exec api uba-admin api-keys create --name prometheus --scope read --tenants '*'
```

```yaml
# prometheus.yml
scrape_configs:
  - job_name: socfortress-uba
    authorization: { credentials: "<the uba_ key>" }
    static_configs: [{ targets: ["<uba-ip>:8010"] }]
```

Worth alerting on: `uba_worker_up == 0` or `uba_gelf_up == 0` (a process stopped),
`uba_feed_status{status!="ok"} == 1` (a customer's data is late or missing),
`uba_tenant_onboarding{status="error"} == 1`, a growing `uba_queue_lag`, and
`rate(uba_gelf_dropped_total[5m]) > 0`.

**Upgrade.** UBA runs the version in `UBA_TAG` (`.env`). Releases and their notes are listed on this
repository's [Releases](https://github.com/socfortress/socfortress-uba-deploy/releases) page. To
upgrade, pull this repository, set `UBA_TAG` to the new version and restart. Compose runs database
migrations before starting the API and worker.

Back up Postgres before upgrading. Version 1.13.0 adds a separate table for hourly service
and listener history in migration `0021`. Compose applies it before the worker starts, even
when collection is off. Downgrading the schema to `0020` drops the preview history. Export
any observations you need before a downgrade.

Versions 1.10.0 through 1.12.0 use schema `0020`. Version 1.14.0 uses the same schema as
1.13.0. Upgrading from 1.12.0 to 1.13.0 or 1.14.0 keeps the recovery checkpoint format
unchanged. If you use the opt-in exact-recovery worker, versions 1.11.0 through 1.14.0 can
read 1.10.0 spray checkpoints. Version 1.10.0 rejects
checkpoints containing newer spray evidence fields, so keep a pre-upgrade backup for rollback.

When upgrading from 1.9.0 to 1.10.0 or later, installations using the opt-in exact-recovery worker
with an initialized epoch need a compatible epoch migration first. The Office 365 normalizer
version changes from 1.0.0 to 1.1.0. The same applies when upgrading to 1.14.0, where it changes
to 1.2.0.

```bash
cd /opt/socfortress-uba
git pull
sed -i 's/^UBA_TAG=.*/UBA_TAG=<new version>/' .env
docker compose pull
docker compose up -d
curl -s http://<uba-ip>:8010/healthz          # reports the new version
```

**Back up.** Postgres holds what UBA has learned, its identities and its alerts. Back it up nightly,
for example with this crontab line (`%` must be written `\%` in crontab):

```cron
30 2 * * * cd /opt/socfortress-uba && docker compose exec -T postgres pg_dump -U uba -Fc uba > /backup/uba-$(date +\%F).dump
```

Restore onto a fresh install (after `docker compose up -d` created the database):

```bash
docker compose stop api gelf worker
docker compose exec -T postgres pg_restore -U uba -d uba --clean --if-exists < /backup/uba-YYYY-MM-DD.dump
docker compose start api gelf worker
```

**API keys.**

```bash
docker compose exec api uba-admin api-keys list
docker compose exec api uba-admin api-keys revoke --name copilot
```

**Entra ID directory sync (optional).** Without it, UBA learns admin roles and group memberships from
audit events as they happen. With it, UBA also knows who already held a privileged role before it
started. Create an app registration in the customer's Entra ID with the application permissions
`User.Read.All`, `GroupMember.Read.All` and `RoleManagement.Read.Directory` (admin consent), then:

```bash
# the client secret is read from stdin and stored encrypted
docker compose exec -T worker uba-admin identity-sources add --tenant <customer code> \
    --entra-tenant <directory id> --client-id <application id> < secret.txt
docker compose exec worker uba-admin identity-sources test --id <id>
```

CoPilot's User Behavior page (Directory tab) shows each source's last sync.

## Troubleshooting

| Symptom | Check |
|---|---|
| CoPilot: "not connected" or the key is rejected | the connector URL `http://<uba-ip>:8010`; `curl` it from the CoPilot host; the key from step 4 |
| Set up UBA: "set UBA_PROVISION_FEED_HOST ..." | that value in `.env`, then `docker compose up -d` |
| A customer stays "pending" | `docker compose logs worker`: the worker picks new customers up within a minute |
| A customer shows "error" | the reason is on the card; usually the indexer (address, password). UBA retries every 10 minutes |
| No findings for a customer | `docker compose logs worker` stats line (`raw=` grows when events arrive); in Graylog, the customer's "UBA FEED" streams receive messages and the "UBA GELF" output is running |
| No UBA alerts in Incident Management | `UBA_COPILOT_*` in `.env`; the service account has the analyst role and no 2FA |
| Findings late, `uba_gelf_udp_kernel_dropped_total` rising (`/metrics`), or the gelf log warns about its receive buffer | `net.core.rmem_max` was not raised (step 1): raise it, then `docker compose restart gelf`. What was lost is replayed from the indexer |
| Graylog stopped indexing while UBA was down | the customer's "UBA GELF" output is still TCP (set up before UBA 1.4.6): in CoPilot, run **Set up UBA** again for each customer to move it to UDP |
| Feed "lagging" for Microsoft 365 | Microsoft's audit log normally trails by one to two hours; longer delays come from Wazuh's Office 365 module |

## License

GNU Affero General Public License v3.0, like [CoPilot](https://github.com/socfortress/CoPilot). See
[LICENSE](LICENSE).
