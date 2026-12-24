# Phone alerts for the owner's mailbox (DECISIONS Q91, Q92, Q94, Q96)

Every message an agent sends to the owner's seat lands in the owner's mailbox
and becomes an Apple push to the owner's paired iPhone. The bridge talks
straight to Apple's push service (APNs). This page gives the exact formats
the iPhone app follows.

## Files in the bridge home

All in `<home>/phone/` (a 0700 folder; files 0600, written atomically):

| File | What it holds |
|---|---|
| `phone.toml` | The Apple settings (below). Written by the owner. |
| `incoming/` | The drop folder for an APNs key (0700; see below). |
| `apns-key.p8` | The APNs auth key (**Import push key** in Settings, Phone, or `mcp-bridge phone import-key <file>`, copies it here after checking that it is a PEM PKCS#8 P-256 private key; at most 16 KiB are read). Never logged or shown. |
| `device.json` | The paired phone: `device_token` (lowercase hex), `paired_at` (RFC 3339, UTC), `key` (the 256-bit seal key, base64url without padding). A new pairing replaces it. |

No `device.json` means no phone is paired. A `device.json` that is damaged,
larger than 16 KiB, open to other accounts or holds a device token of the
wrong shape is reported as `device_unreadable` (pair the phone again); it is
never read as "no phone".

`phone.toml`:

```toml
team_id = "<Apple developer team id>"
key_id = "<APNs key id>"
bundle_id = "<the iPhone app's bundle id>"   # the apns-topic
environment = "production"                   # or "sandbox"
# key_path = "/path/to/AuthKey.p8"           # default: <home>/phone/apns-key.p8
# bridge_url = "https://bridge.example"      # optional; default: pairing over the home network
# seat_name = "Pat"          # the owner's name on the bridge; default "Owner" (Q104)
# seal_label = "aibridge-mail-v1"  # what the paired phone app expects as the label of a sealed alert; this is the default (Q105)
# relay_url = "https://relay.example/aibridge-relay"  # the reply relay; none set = replies and status off (Q104)
# reply_fetch_url = "http://server.tailnet.ts.net:48780"  # optional; where this bridge fetches replies when not at relay_url; "off" stops it (Q96)
```

### The pairing address (DECISIONS Q94)

By default the phone pairs over the home network. While the seed QR code is
shown, and only then, the bridge runs a small listener of its own (not the
HTTP front end, no `/mcp`) on this computer's home network IPv4 address:

- The address is the one the default route leaves from, used only when it
  is private (`10/8`, `172.16/12`, `192.168/16`); never loopback and never a
  Tailscale `100.64/10` address. With none, Settings, Phone says so and no
  code is shown.
- The port is 48766, or a free one when 48766 is taken.
- The QR code's `url` is `http://<ip>:<port>`.
- It serves only `POST /phone/pair`, in plain HTTP, with the same body
  checks, answers and daemon pairing path as the HTTP front end's
  `/phone/pair` (the daemon itself runs it, so no front end proof is
  needed). `Host` must be exactly `<ip>:<port>`; a browser `Origin` is
  refused.
- **Show seed QR** starts it. Everything that drops the QR code stops it:
  **Hide seed QR**, closing the Phone section or Settings, closing, hiding
  or minimizing the window, quitting, and a successful pairing.

The iPhone app needs plain http to a local address allowed
(`NSAllowsLocalNetworking` in its App Transport Security settings) and
asks for the Local Network permission.

**The tradeoff.** The request is plain http. Someone else on the same home
network could see the phone's code while the QR code is on screen (a code
is accepted for about 2 minutes) and send it with a device token of their
own, so the alerts would go to their phone. They could not read them: the
alerts are sealed with the key that is only in the QR code. The listener is
up only while the QR code is on screen, and the Phone section shows when
the phone was paired.

`bridge_url` in `phone.toml`, when set, overrides all of this: the QR
code's `url` is exactly `bridge_url` (port included; `phone.toml` is read at
each press of Show seed QR), no home network listener runs, and the phone
pairs through the HTTP front end's `/phone/pair`. A `phone.toml` that does
not parse is reported in Settings, Phone and stops Show seed QR (it is not
skipped). The Phone section and `mcp-bridge phone status` warn when
`bridge_url` is a loopback address, and show the pairing address
(`phone_status` fields `pairing_url`, `bridge_url_set`, `bridge_url`).

### The APNs key drop folder

`<home>/phone/incoming/` (0700, made by the bridge when it starts): an agent
may write the `.p8` there. When exactly one `*.p8` is in it,
`phone_status` lists it in `incoming_keys` and Settings, Phone shows
**Import push key (<name>)**. One owner click (the owner op
`phone_import_incoming`, the same owner check as `phone_import_key`) runs
the same checks as `mcp-bridge phone import-key`, saves the key as
`apns-key.p8` (0600), drops the cached provider token and deletes the
incoming file. A file that is not a PEM PKCS#8 P-256 private key gets the
fixed error and stays where it is.

## Pairing (format version 2, DECISIONS Q92)

The phone pairs with the bridge's **join seed** (the seed agents rejoin with,
bridgejoin.md section 6) and its rotating code. There is no one-use pairing
code any more.

1. The owner presses **Show seed QR** in the app's Settings, Phone section. This is an owner
   action with the same check as **Copy seed**. The window shows a QR code with
   this JSON (only in the window: never copied, logged or sent; held in
   `Zeroizing` and dropped when the owner presses **Hide seed QR**, closes the
   Phone section or Settings, hides, closes or minimizes the window, quits,
   or the phone pairs):

   ```json
   {"v":2,"url":"http://192.168.1.20:48766","seed":"mbrj1-<52 symbols>","key":"<43 characters, base64url, no padding>"}
   ```

   - `url` is where the phone sends its pairing request: the home network
     listener's `http://<ip>:<port>`, or `bridge_url` exactly when it is set
     (see "The pairing address").
   - `relay` (optional, after `url`) is the public address of the reply relay
     (`relay_url`); left out when none is set (Q104).
   - `seed` is the bridge's current join seed, exactly as **Copy seed** gives it
     after `MCP_BRIDGE_REJOIN_SEED=`: `mbrj1-` and 52 symbols.
   - `key` is the 256-bit seal key for the alerts (below). The bridge makes a
     new one for each new seed and shows the same one in every QR code of that
     seed, holding it in memory only. A phone that pairs again without scanning
     (a new device token) therefore still holds the right key.
   - With no seed (after a bridge restart, until the owner approves one Claude
     Code agent by hand) the window shows the same message as **Copy seed**:
     "The bridge has no join seed (it restarted, or none was made yet). Approve
     one Claude Code agent by hand to make one."

   The app saves `seed`, `key` and `url` in the iPhone's Keychain.

2. To pair, the app computes the seed's current code (below) and sends:

   ```http
   POST <url>/phone/pair
   Content-Type: application/json

   {"code":"XXXX-XXXX","device_token":"<APNs device token, hex>"}
   ```

   The device token is the hex text of the token Apple gives the app: an even
   number of hex digits, 64 to 200 of them (either case; the bridge stores it
   in lowercase).

   A later app version may add a `"proof"` field; this version ignores it
   (and any other extra field).

   No bearer token is needed: the code of the seed is the key. The home
   network listener (run by the daemon) or, with `bridge_url`, the HTTP front
   end checks Host and Origin and the body's shape first; through the front
   end, only the front end (which proves to the daemon that it holds the HTTP
   access token) can finish a pairing.

   The daemon judges the code with the **same window and limits as a rejoin
   code**: steps 4 before to 1 after the current one, at most 4 tries a minute
   for the phone (it counts as one HTTP presenter), and HTTP presenters' shared
   limit of 12 wrong codes a minute. Since DECISIONS Q96 the phone's code has
   **its own formula** (below), so a phone code never works as a join code for
   an AI session, and **each phone code works once**: a code that paired is
   refused after that. The home network listener stops after 10 minutes at the
   latest, even when the app could not say the QR code is gone. On success
   it saves `device.json` with the token and the seal key of the seed QR code.

   `/phone/pair` is separate from the HTTP seed join switch (DECISIONS Q43,
   `mcp-bridge enroll http-seed` and `mcp-bridge http --seed-join`): it works
   whether that switch is on or off, and a pairing never approves an agent.

3. The phone may pair again any number of times while the seed stays the same,
   for example when iOS gives the app a new device token after a restore. It
   only sends a fresh code; it does not need to scan again.

4. After a bridge restart, alerts keep working with no seed: `device.json` and
   the APNs key are on disk. Only pairing again needs a fresh scan, once the
   owner has made a new seed (pairing answers `no_seed` until then).

### The code

The phone's code is the rejoin code of bridgejoin.md section 6 with one change
(DECISIONS Q96): in step 4 the HMAC message is the 22 ASCII bytes
`aibridge-phone-pair-v1` followed by the 8 step bytes. The rejoin code, a
TOTP-like code:

1. Take the seed text, drop a leading `MCP_BRIDGE_REJOIN_SEED=`, any double
   quotes and the `mbrj1-` prefix, and uppercase it. It must then be 52
   symbols.
2. Decode the 52 symbols with the alphabet `0123456789ABCDEFGHJKMNPQRSTVWXYZ`
   (Crockford base32: no I, L, O, U). Each symbol is 5 bits, most significant
   first. That gives 260 bits; the first 256 are the 32-byte seed (the last 4
   are zero).
3. `step = floor(unix_seconds / 30)`, written as 8 bytes big-endian.
4. `mac = HMAC-SHA-256(key = the 32 seed bytes, message = those 8 bytes)`.
5. Take the first 5 bytes of `mac` (40 bits), most significant first, and
   write them as 8 symbols of the same alphabet, 5 bits each.
6. The code is the first 4 symbols, `-`, the last 4 (`XXXX-XXXX`).

Test vectors (seed bytes `00 01 02 … 1f`, a public test value, never a real
seed; its text is `mbrj1-000G40R40M30E209185GR38E1W8124GK2GAHC5RR34D1P70X3RFG`):

| Unix time | Step | Code |
|---|---|---|
| 1793750400 | 59791680 | `1BG1-3QY3` |
| 1797000000 | 59900000 | `CYJ1-SGYD` |

Those are join codes. The phone's code for the same seed at 1797000000 is
`HY2K-92MT`.

The bridge's tests check both. The bash + openssl script of bridgejoin.md
section 6, with `$(date +%s)` replaced by the time, prints the same codes.

The phone's clock must be within about 2 minutes behind or 30 seconds ahead
of the bridge's (the window).

### Answers

Every answer from `POST /phone/pair` is one of these. JSON bodies come with
`Content-Type: application/json`, the plain ones with `text/plain;
charset=utf-8`:

| Status | Body | Meaning |
|---|---|---|
| 200 | `{"paired":true}` | Saved (it replaces an earlier phone). |
| 403 | `{"paired":false,"reason":"code_refused"}` | The code is not a code of the bridge's seed now (wrong seed, clock off, or not `XXXX-XXXX` of the code alphabet). |
| 403 | `{"paired":false,"reason":"no_seed"}` | The bridge has no join seed (it restarted). The owner approves one Claude Code agent by hand, then shows a new seed QR code. |
| 403 | `{"paired":false,"reason":"key_unknown"}` | The code is right, but no seed QR code was shown for this seed since the bridge started, so the bridge does not know the phone's seal key. Show the seed QR code and scan it again. |
| 403 | `{"paired":false,"reason":"bad_device_token"}` | The device token is not 64 to 200 hex digits of even length. |
| 429 | `{"paired":false,"reason":"rate_limited"}` | Too many code tries in the last minute (rejoin's limits); wait a minute. |
| 400 | `{"paired":false,"reason":"bad_request"}` | The body is not that JSON (both fields are strings and required; other fields are ignored). |
| 500 | `{"paired":false,"reason":"write_failed"}` | The bridge could not save `device.json`; try again with a fresh code. |
| 503 | `{"paired":false,"reason":"bridge_unavailable"}` | The bridge is not running, did not answer within 10 seconds, or the HTTP access token is missing. |
| 400 | `Bad Request` (plain text) | The body could not be read. |
| 403 | `Forbidden: Host not allowed` (plain text) | The `Host` is not loopback or an `--allow-host` name. |
| 403 | plain text about the `Origin` | A browser `Origin` that is not allowed. |
| 405 | `Method Not Allowed` (plain text, `Allow: POST`) | Not a `POST`. |
| 408 | `Request Timeout` (plain text) | The body did not arrive in time. |
| 413 | `Payload Too Large` (plain text) | The body is larger than the front end takes. |

The app should match on the status and, for JSON bodies, on `reason`.

Format version 1 (the one-use pairing code of 0.3.27-beta) is gone. The
endpoint takes only the `XXXX-XXXX` code of the seed.

## The push

`POST https://api.push.apple.com/3/device/<device_token>` over HTTP/2
(`api.sandbox.push.apple.com` with `environment = "sandbox"`), with no
redirects followed, headers:

| Header | Value |
|---|---|
| `authorization` | `bearer <provider token>` |
| `apns-topic` | `bundle_id` |
| `apns-push-type` | `alert` |
| `apns-priority` | `10` |
| `apns-expiration` | Unix seconds: now plus the time the owner's box keeps the message (below), so Apple keeps the alert that long for a phone that is off or offline. |

The provider token is an ES256 JSON Web Token: header `{"alg":"ES256","kid":"<key_id>"}`,
claims `{"iat":<seconds>,"iss":"<team_id>"}`, signed with the `.p8` key. The bridge
makes a new one every 50 minutes (Apple refuses tokens older than 60), at once
when the key, key id or team id changes, and after Apple answers
`ExpiredProviderToken` or `InvalidProviderToken`, but then never sooner than
20 minutes after the last one (Apple's rule for remaking tokens).

### Payload

```json
{
  "aps": {
    "alert": {"title": "aiBridge", "body": "New message"},
    "sound": "default",
    "interruption-level": "time-sensitive",
    "mutable-content": 1,
    "category": "GENE_MAIL"
  },
  "v": 1,
  "sealed": "<base64 (standard, padded) of nonce || ciphertext || tag>",
  "message_id": "<the bridge message id>"
}
```

The visible alert is a fixed fallback. The app's Notification Service Extension
opens `sealed` and replaces the title with the sender and the body with the text.

The outer `message_id` and the `message_id` inside `sealed` are always the
same string.

### The sealed part

- Cipher: AES-256-GCM with the `key` from pairing.
- Nonce: 12 random bytes, new for every message; each nonce seals exactly one
  plaintext.
- Additional authenticated data: the 16 ASCII bytes `aibridge-mail-v1`, or `seal_label` in
  `phone.toml` when the paired phone app expects another.
- Layout: `nonce (12) || ciphertext || tag (16)`, which is CryptoKit's
  `AES.GCM.SealedBox(combined:)`.
- Plaintext (UTF-8 JSON, keys in this order, no spaces):

  ```json
  {"sender":"<sender's bridge name>","text":"<message text>","message_id":"<id>","sent_at":"2026-12-15T18:00:00Z"}
  ```

  `sent_at` is when the message was sent: RFC 3339 in UTC, whole seconds,
  ending in `Z` (`YYYY-MM-DDTHH:MM:SSZ`, no fraction, no offset). A message
  with a subject has `text` = `<subject>: <body>`.

Test vector (the bridge's tests and the app's agree on it): key bytes
`00 01 … 1f`, nonce `a0 a1 … ab`, AAD `aibridge-mail-v1`, plaintext
`{"sender":"Builder","text":"Hello ai4coo: the build is done","message_id":"m-0001","sent_at":"2026-12-15T18:00:00Z"}`
(116 bytes) gives

```text
oKGio6SlpqeoqaqrnToPSCuvZ81AX6WRchOsuhXeezywwycU6CwcpDfOGW29ViaWm0E8UmW8cKBsWuGMLnciaAujOhouMG58iFLo1cfP5AhV+o2E1tjddaL+/Ir8KYeGtqT3DrEUSriLuH+kvbIGmjGDvq7K6j5qtbjXGBQKQ9Ml/B6jV+7fnLEKeV3asd2V
```

(tag `25fc1ea357eedf9cb10a795ddab1dd95`).

Opening in Swift:

```swift
let box = try AES.GCM.SealedBox(combined: Data(base64Encoded: sealed)!)
let plain = try AES.GCM.open(box, using: SymmetricKey(data: key),
                             authenticating: Data("aibridge-mail-v1".utf8))
```

### Apple's 4096-byte limit

Apple refuses payloads over 4096 bytes. The bridge cuts `text` at a UTF-8
character boundary and ends it with `…`, as little as needed for the whole
payload to fit. The fit is worked out from the lengths before the one seal
(the ciphertext is as long as the plaintext). The full text stays in the
owner's mailbox.

## What the sender is told

The `send_message` answer for mail to the owner has `phone_push`:

| Value | Meaning |
|---|---|
| `pushed` | Apple accepted the alert. |
| `pushed_earlier` | Apple accepted an alert with the same text from the same sender less than 10 minutes ago (counted from when Apple accepted it); not pushed again (owner proposal P2). A copy sent while the first is still on its way to Apple is pushed on its own. |
| `sending` | Apple had not answered within 5 seconds; the push goes on in the background. |
| `push_failed` | See `phone_push_error`. |
| `no_phone_paired` | No phone is paired. |

`phone_push_error` (fixed kinds): `not_configured`, `key_unreadable`,
`key_invalid`, `pairing_damaged`, `device_unreadable`, `payload_failed`,
`network`, `apple_auth_refused`, `device_token_rejected`, `apple_refused`.

In every case the message is in the owner's mailbox; the sender does not send it
again.

## The owner's mailbox

- The seat's name is `seat_name` in `phone.toml` (Settings, Phone, **Your name on the bridge**):
  letters, `-` and `_`, no digits, at most 32 characters; `Owner` when not set. Saving renames
  the seat at once and keeps its mail. The category `GENE_MAIL` is a
  fixed part of the format, not the name.
- A message is marked read when Apple accepts its alert (or, for
  `pushed_earlier`, the alert with its text), and when the owner sees it in
  the app's Settings, Phone section. Read mail frees room in the box and never becomes
  `undelivered`.
- Unread mail becomes `undelivered` (reason `owner_box_expired`) after
  `hold_minutes` (24 hours by default, DECISIONS Q81); when `hold_minutes` is
  0 (offline boxes switched off) the owner's box still keeps unread mail 24 hours.
  Such mail cannot be sent again with `resend_message`.
- Unread mail is kept when the bridge restarts.
- The box takes up to 1 MiB of unread mail, like an offline agent's box.
- Relay seats (remote agents) can never mail the owner, whatever their
  `initiate_targets` list says.

## Replies and new messages (DECISIONS Q96, Q99)

The phone seals what the owner types and posts it to the reply relay; the daemon fetches the box with
long polls (`reply_fetch_url`) and hands each item on as the owner's seat.

- Box id: lowercase hex of HMAC-SHA256(seal key, `aibridge-reply-box-v1`); key: HMAC-SHA256(seal key,
  `aibridge-reply-key-v1`); body: base64 (standard, padded) of `nonce || ciphertext || tag`,
  AES-256-GCM, additional data `aibridge-reply-v1`.
- Plaintext JSON: `v` (1), `reply_id` (a UUID), `text` (at most 4000 bytes), `sent_ms`, and exactly one
  of `in_reply_to` (a reply to that message to the owner) and `to` (a new message to that agent's bridge name,
  Q99). Items older than 7 days, more than 5 minutes ahead, or seen before are dropped.
- What cannot be handed on (the message is gone, the agent's name changed) comes back to the phone
  as an alert.

## Status (DECISIONS Q97)

Every 15 minutes (first 90 s after a start) the daemon posts a sealed snapshot of itself to the
reply relay, in a box of its own, and removes the older copies; the phone reads the newest one when
its Status tab opens. No push and no alert go to the phone, and the phone never reaches the bridge.
The relay address is `reply_fetch_url`, else `relay_url` (the same as for replies; with neither, or
`off`, both stop).

- Box id: lowercase hex of HMAC-SHA256(seal key, `aibridge-status-box-v1`).
- Key: HMAC-SHA256(seal key, `aibridge-status-key-v1`).
- Body: base64 (standard, padded) of `nonce || ciphertext || tag`, AES-256-GCM, additional data
  `aibridge-status-v1`.
- Plaintext JSON: `v` (1), `version`, `started_ms` (bridge start, ms since 1970; the phone counts the
  uptime from it), `captured_ms`, `agents_online`, `agents_more` (left out past 40), and `agents`:
  `name`, `kind`, `kind_verified`, `status`, `pending`. Optional `seat`: the owner's name on the
  bridge (Q104).

Vector (`a_status_vector_for_the_phone`): seal key 32 bytes of `0x11`, nonce 12 bytes of `0x22`,
version `0.3.33-beta`, started_ms 1800000000000, captured_ms 1800000900000, agents_online 2, agents
EmailBot07 (grok, claimed, online) and Owner (other, verified, online). Box
`209a4da9e2949fd7d01c6de9b84915c12617b35a7aed5c50c34eb8560a09d9d2`.

## Names from outside formats

These JSON and TOML keys and HTTP headers belong to Apple's formats or to the
bridge/iPhone app contract above, so they keep their names instead of the `a_`
prefix: `aps`, `alert`, `title`, `body`, `sound`, `interruption-level`,
`mutable-content`, `alg`, `kid`, `iss`, `iat`, `reason`, `v`, `sealed`,
`message_id`, `sender`, `text`, `sent_at`, `url`, `code`, `key`,
`device_token`, `paired_at`, `paired`, `team_id`, `key_id`, `bundle_id`,
`environment`, `key_path`, `bridge_url`, `phone_push`, `phone_push_error`,
`device_error`, `bridge_url_warning`, `apns-expiration`, `seed`, and since
Q94 the `phone_status`, `phone_seed_qr`, `phone_seed_qr_closed` and
`phone_import_incoming` fields `incoming_keys`, `pairing_url`,
`bridge_url_set`, `no_lan`, `closed`, `imported`, and the folder name
`incoming`.
