# Reverse proxy and TLS

TallyMed does not terminate TLS itself. You run a reverse proxy in front of it that serves HTTPS on your dedicated hostname and forwards requests to the web container on a private port.

## Rules the proxy must follow

The app trusts "forwarded" information (the visitor's address and whether the request was HTTPS) only when the request carries your shared secret. So the proxy must:

1. **Delete** any client-supplied `X-Forwarded-*`, `Forwarded`, `X-Real-IP` and `X-Tallymed-Proxy-Secret` headers.
2. Then **set** `X-Tallymed-Proxy-Secret` to your `TALLYMED_PROXY_SECRET`, `X-Forwarded-For` to the address the proxy actually saw, and `X-Forwarded-Proto` to `https`.
3. Allow request bodies above the document limit (default 10 MB per file, up to 25 MB; the nginx example uses 30 MB) and timeouts long enough for a slow upload.
4. Forward **only** to the web container. Never add a route to the MCP assistant listener.

How the app uses this: it uses the right-most forwarded address, refuses a trusted request that reports `http` for an `https` origin, and builds redirects and cookie settings from `TALLYMED_CANONICAL_ORIGIN`, never from the `Host` header.

> **Upcoming.** An administrator setting for a trusted proxy address (so you can tell TallyMed which proxy server's address to trust) is being built. It is not shipped. Today, trust is established by the shared secret above.

## Status of these examples

The nginx example is the one in the repository's [operations guide](https://github.com/Aulteran/tallymed/blob/dev/docs/operations.md#reverse-proxy-and-supported-topology). The project's CI exercises the app behind a **test** TLS proxy (`npm run test:proxy`), not a specific production product. The Caddy and Traefik examples below are adaptations written for this wiki from the same rules; they have **not** been tested by the project. Treat them as starting points, then run the verification checklist.

## nginx

```nginx
server {
  listen 443 ssl;
  http2 on;
  server_name tallymed.example;
  ssl_certificate     /etc/ssl/tallymed/fullchain.pem;
  ssl_certificate_key /etc/ssl/tallymed/privkey.pem;
  client_max_body_size 30m;
  proxy_read_timeout 120s;
  proxy_send_timeout 120s;
  location / {
    proxy_pass http://127.0.0.1:3001;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP "";
    proxy_set_header Forwarded "";
    proxy_set_header X-Tallymed-Proxy-Secret "<your TALLYMED_PROXY_SECRET>";
  }
}
server { listen 80; server_name tallymed.example; return 301 https://$host$request_uri; }
```

Keep the secret out of any world-readable file; an `include` file with mode 0600 works.

## Caddy (untested adaptation)

Caddy obtains and renews certificates automatically for a public DNS name.

```caddyfile
tallymed.example {
  request_body {
    max_size 30MB
  }
  reverse_proxy 127.0.0.1:3001 {
    header_up -Forwarded
    header_up -X-Real-IP
    header_up X-Forwarded-For {remote_host}
    header_up X-Forwarded-Proto https
    header_up X-Tallymed-Proxy-Secret {env.TALLYMED_PROXY_SECRET}
  }
}
```

Provide `TALLYMED_PROXY_SECRET` to Caddy's environment, not in the file. Verify the headers actually reaching the app with the checklist below, because Caddy has its own defaults for forwarded headers.

## Traefik (untested adaptation)

A file-provider sketch. Setting a request header to an empty string removes it.

```yaml
http:
  routers:
    tallymed:
      rule: Host(`tallymed.example`)
      entryPoints: [websecure]
      tls: { certResolver: letsencrypt }
      middlewares: [tallymed-headers]
      service: tallymed
  middlewares:
    tallymed-headers:
      headers:
        customRequestHeaders:
          Forwarded: ""
          X-Real-IP: ""
          X-Forwarded-Proto: "https"
          X-Tallymed-Proxy-Secret: "<your TALLYMED_PROXY_SECRET>"
  services:
    tallymed:
      loadBalancer:
        servers:
          - url: "http://127.0.0.1:3001"
```

Traefik manages `X-Forwarded-For` itself and, by default, discards forwarded headers from untrusted clients; confirm that behaviour for your entry point settings, and set body size and timeouts as needed. If Traefik runs in a container, point it at the web container over a private Docker network instead of `127.0.0.1`.

## TLS certificates

- **Public DNS name:** Let's Encrypt via Caddy or Traefik, or certbot with nginx.
- **Home lab with a private name:** use a private CA or a DNS-challenge certificate. Browsers must trust the certificate, or sign-in cookies (which use the `Secure` and `__Host-` prefix over HTTPS) will not behave as expected.
- Redirect port 80 to 443. The app refuses a trusted request that claims plain `http` for an `https` origin.

## Verification checklist

After any proxy change, check that:

- sign-in works over HTTPS and `http://` redirects to HTTPS;
- a request with a forged `X-Forwarded-For` does not change the recorded address;
- a large permitted upload and download both succeed;
- `https://your-origin/mcp` does not exist (404).

See [Troubleshooting](Troubleshooting) if sign-in loops or redirects misbehave.
