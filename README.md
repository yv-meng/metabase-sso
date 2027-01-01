# Metabase Analytics Hub (metabase-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Metabase.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/api/health` probes the configured upstream Metabase
  `/api/health` endpoint (default `http://127.0.0.1:3000`).
- **Webhook bridge**: `POST /v2/proxy/metabase-sso/api/webhook` normalizes Metabase event payloads
  (`type`/`action` or `event` strings; `dashboard`/`card`/`question`/`collection`/`database`/`alert`/`pulse`/`user`/`data` blocks):
  - dashboards: `dashboard-created`/`dashboard-updated` (low), `dashboard-deleted`/`dashboard-event` (medium), `dashboard-error` (high)
  - questions/cards: `question-created`/`question-updated` (low), `question-deleted`/`question-event` (medium), `question-error` (high)
  - collections: `collection-created`/`collection-updated` (low), `collection-deleted`/`collection-event` (medium)
  - databases / alerts / subscriptions: `database-created`/`database-updated`/`alert-created`/`alert-updated`/`subscription-created`/`subscription-updated` (low); `*-deleted` (medium); `database-error`/`alert-failed`/`subscription-failed` (high)
  - users / groups / auth: `user-*`, `group-*`, `login-failed` (high), `login-success` (low), `error`
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=metabase-sso --name="Metabase Analytics Hub" \
  --adapter=metabase --upstream=http://127.0.0.1:3000 \
  --repo=https://github.com/yv-meng/metabase-sso --version=1.0.0
python3 test_deb_local.py metabase-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/metabase-sso.sock` | TOS platform proxy |
| `/usr/local/metabase-sso/data`, `logs` | config + audit logs |
| system user/group `metabase-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
