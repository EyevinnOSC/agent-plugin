---
name: open-intercom
description: Set up Open Intercom on Liivo Cloud, a browser-based intercom for live production crews. Use this skill when the user wants their own Open Intercom with WebRTC audio.
---

# Open Intercom Setup

This skill deploys Open Intercom on Liivo Cloud. It needs three services, created in this order and wired together:

1. `eyevinn-docker-wrtc-sfu`: carries the real-time audio (WebRTC SFU, Symphony Media Bridge)
2. `apache-couchdb`: stores productions and lines
3. `eyevinn-intercom-manager`: the intercom itself, connected to the other two

The intercom manager fails to start if the other two are not running when it is created.

## Before you begin

**TLS certificate delay.** A new instance can report ready before its TLS certificate is issued. If the first HTTPS
request returns a certificate or connection error, wait about 60 seconds and retry the same request unchanged.

**Token cost and plans.** The three services together cost up to 50 tokens a day: 30 for the SFU, 10 for CouchDB and
10 for the intercom manager. Call `estimate-service-cost` for the current figures.

- Basic: 100 tokens once, no daily refill. The stack runs for about 2 days.
- Personal: refills 40 tokens a day, which does not cover a stack that runs around the clock.
- Professional: refills 300 tokens a day. The least expensive plan for continuous use.

If a create call returns `card_required`, that service was not created. Secrets you have already stored are kept. Give the user the console link from the result, tell them that
adding a card costs nothing, and retry once they have added it. A plan change does not clear this error.

If a call fails on plan or token grounds, tell the user which plan covers the cost and stop. Do not retry the call.

## Calling the tools

Use `osc_call_tool` for read-only tools (`estimate-service-cost`, `get-service-schema`, `list-service-instances`,
`list-service-secrets`, `wait-for-service-ready`, `get-instance-status`, `describe-service-instance`,
`get-logs-for-instance`) and `osc_write_tool` for the others
(`create-service-secret`, `create-service-instance`).

Three things apply to every create call:

- Settings go inside `config`, not next to `serviceId`.
- The first `create-service-instance` call returns a cost estimate and creates nothing. Show the cost to the user, and
  when they agree make the same call again with `"costConfirmed": true`. `create-service-secret` works the same way
  with `"confirmed": true`.
- Instance names may contain lowercase letters and digits only, at most 20 characters.

If a create call times out or gives no answer, it may still have worked. Check with `get-instance-status` before you
create anything again.

## Secrets

You choose the SFU key and the database password yourself: random, at least 20 characters, letters and digits only.
Do not ask the user for them, and never write them in the chat.

A secret reference must be the **whole** value of a field: `"dbUrl": "{{secrets.intercomdburl}}"`. A reference inside a
longer address is refused. Do not write a password directly in the field either: store the full address as a secret.

## Steps

1. Call `list-service-instances` for each of the three services, so that you do not reuse a name that is taken or a
   database that another intercom already uses. Call `list-service-secrets` for `eyevinn-docker-wrtc-sfu` and
   `eyevinn-intercom-manager` too: storing a secret under a name that exists overwrites it. If a name below is taken,
   choose another.
2. Store the SFU key twice with `create-service-secret`, with the same `secretName` (for example `intercom-sfu-key`)
   and the same value: once for `eyevinn-docker-wrtc-sfu` and once for `eyevinn-intercom-manager`.
3. Create the SFU:

   ```json
   {
     "serviceId": "eyevinn-docker-wrtc-sfu",
     "config": { "name": "intercomsfu", "ApiKey": "{{secrets.intercom-sfu-key}}" }
   }
   ```

4. Create the database, with the password you chose as `AdminPassword`:

   ```json
   {
     "serviceId": "apache-couchdb",
     "config": { "name": "intercomdb", "AdminPassword": "<password>" }
   }
   ```

5. Call `wait-for-service-ready` for both and continue only when both are ready.
6. Call `describe-service-instance` for both and note:
   - The SFU's HTTPS address, exactly as shown. Do not add a port. Port 8080 is not reachable from outside.
   - The CouchDB HTTPS address. The password is stored as a secret and is not shown.
7. Build the database address from the password you chose in step 4 and a database name, for example
   `intercom-manager`: `https://admin:<password>@<couchdb-host>/intercom-manager`. The part after the last `/` is the
   database name and must be there. Store the full address with `create-service-secret` on `eyevinn-intercom-manager`,
   for example as `intercomdburl`.
8. Create the intercom manager:

   ```json
   {
     "serviceId": "eyevinn-intercom-manager",
     "config": {
       "name": "myintercom",
       "smbUrl": "https://<sfu-host>",
       "smbApiKey": "{{secrets.intercom-sfu-key}}",
       "dbUrl": "{{secrets.intercomdburl}}"
     }
   }
   ```

9. Call `wait-for-service-ready`, then `get-logs-for-instance`. `Using database intercom-manager` in the log means that
   the database connection works.
10. Give the user the intercom address. They open it in a browser, sign in to Liivo Cloud if asked, allow the
    microphone and create a production with its lines. If the page only shows `ok`, the intercom is still starting:
    reload after a few seconds.
11. Crew members do not need a Liivo account. The user shares a line from the intercom, and each crew member opens the
    link, allows the microphone and joins.

## If it fails

- **`CouchDB credential check failed (HTTP 401)`**: the password in the stored address is not the database password.
  Store a corrected address in a new secret and create the intercom manager again. Restarting CouchDB does not help.
- **`CouchDB credential check failed (HTTP 403)`**: repeated failed sign-ins may have locked the admin account. If you
  created this CouchDB in this setup and it holds no data, ask the user before you delete and recreate it. Otherwise
  offer a new CouchDB for the intercom.
- **SFU unreachable**: check that `smbUrl` is the plain HTTPS address, without a port and without the key in it.
- **Database errors at startup**: check that the stored address ends in a database name, and not in the placeholder
  `/DBNAME`.
- **A second intercom**: give it its own database name. Two intercom managers must not share one.
