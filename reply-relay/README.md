# aibridge-reply-relay

Holds the owner's sealed phone replies until the bridge fetches them
(DECISIONS Q96; the format and interface are in ../docs/PHONE-PUSH.md,
"Replies"). It has no key and cannot read a reply. One small program, no
database: with `--data` the waiting replies are kept in `boxes.json` (mode 0600).

## Run on the server

The relay listens on local addresses only; the server's HTTPS reverse proxy
gives the phone its public address, and the bridge fetches over the tailnet.

```sh
aibridge-reply-relay --listen 127.0.0.1:48780 --listen <server's tailnet IPv4>:48780 --data /var/lib/aibridge-reply-relay
```

A systemd unit (as its own user, no shell, no home):

```ini
[Unit]
Description=aiBridge reply relay
After=network-online.target tailscaled.service
Wants=network-online.target

[Service]
User=aibridge-relay
ExecStart=/usr/local/bin/aibridge-reply-relay --listen 127.0.0.1:48780 --listen 100.x.y.z:48780 --data /var/lib/aibridge-reply-relay
StateDirectory=aibridge-reply-relay
Restart=on-failure
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

The public path `/aibridge-relay/` goes to `127.0.0.1:48780`, for example
with Caddy:

```
relay.example.com {
    handle_path /aibridge-relay/* {
        reverse_proxy 127.0.0.1:48780
    }
    # ... the rest of the site
}
```

or nginx:

```
location /aibridge-relay/ {
    proxy_pass http://127.0.0.1:48780/;
    proxy_read_timeout 40s;
    client_max_body_size 16k;
}
```

Long polls hold a request up to 25 seconds, so the proxy's read timeout must be
longer than that. Check it with `curl https://relay.example.com/aibridge-relay/healthz`
(answers `"ok"`). In the bridge app, put
`https://relay.example.com/aibridge-relay` in Settings, Phone, **Relay address for the phone**. If the
bridge reaches the relay another way, put that address (for example
`http://<server>.<tailnet>.ts.net:48780`) in **Relay address for this bridge**.
