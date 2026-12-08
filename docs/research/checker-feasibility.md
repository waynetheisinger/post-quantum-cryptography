# Site checker feasibility: post-quantum detection and what is visible from outside

Research for issue #4 (map #3). Checked 8 December 2026.

## Answer in short

- **Yes, a Netlify Function can do the post-quantum (PQ) check.** Netlify Functions are AWS Lambda Node.js functions. Node 24 bundles OpenSSL 3.5, which offers the hybrid group **X25519MLKEM768** by default. A plain `tls.connect()` to the target's port 443 shows whether the server picked it.
- **Recommended:** a Netlify Function (Node 24, the current Netlify fallback default) on the same site as the checker page. It needs no second host.
- **Detection method:** complete one normal TLS handshake (no HTTP request) and read the negotiated group. On Node 24.19+ or 26.5+, use `getEphemeralKeyInfo()`. On older Node with OpenSSL 3.5, offer only `X25519MLKEM768`: a handshake failure means "no PQ".
- **Cloudflare Workers can't do this check:** it can't open sockets to Cloudflare IP ranges, which serve a large share of sites, and it exposes no TLS details. **Netlify Edge Functions and Deno can't do it either:** the TLS socket exposes only the ALPN protocol.
- **Go is an equally good fallback** (`crypto/tls`, X25519MLKEM768 on by default since Go 1.24, `ConnectionState.CurveID`). Use it only if Netlify misbehaves, for example in a small container.

## 1. What runs where

| Runtime | TLS library | PQ client support | Can report negotiated group? | Source |
|---|---|---|---|---|
| Netlify Functions | AWS Lambda Node.js (`nodejs22.x`, `nodejs24.x`, `nodejs26.x` on Amazon Linux 2023). Default is the build's Node version, falling back to **Node 24**. Override with `AWS_LAMBDA_JS_RUNTIME` set in the UI, CLI or API (not `netlify.toml`). | depends on Node version (below) | yes (below) | [Netlify functions config][nf-config], [Lambda runtimes][lambda-runtimes] |
| Node 24.5.0+ | bundled OpenSSL 3.5.x | yes, X25519MLKEM768 in OpenSSL 3.5 default groups | `getEphemeralKeyInfo()` returns `{type:'TLSGroup', name:'X25519MLKEM768'}` from **24.19.0** | [Node 24.5.0][node-24.5], [nodejs/node#64119][node-pr], release [24.19.0][node-24.19-pr] |
| Node 22.20.0+ | bundled OpenSSL 3.5.2 | yes | no `TLSGroup` reporting (#64119 landed in 26.5.0 and 24.19.0 only); use the PQ-only handshake | [Node 22.20.0][node-22.20] |
| Node 26.5.0+ | OpenSSL 3.5.x | yes | yes | [Node 26.5.0 release PR][node-26.5-pr] |
| Go 1.24+ `crypto/tls` | Go's own | yes, default since 1.24 (`GODEBUG=tlsmlkem=0` disables it). From 1.26 the defaults also include SecP256r1MLKEM768 and SecP384r1MLKEM1024. | `ConnectionState().CurveID` | [crypto/tls docs][go-tls] |
| Netlify Edge Functions | Deno, `fetch` only per Netlify docs, 50 ms CPU | n/a | no | [Edge limits][nf-edge] |
| Deno (incl. Deno Deploy) | rustls | n/a | no: `TlsHandshakeInfo` has only `alpnProtocol` | [Deno TlsHandshakeInfo][deno-tls] |
| Cloudflare Workers `connect()` | Cloudflare | n/a | no: `SocketInfo` has only addresses. **Outbound connections to Cloudflare IP ranges are blocked.** | [Workers TCP sockets][cf-tcp] |

The hybrid groups are standardised in [RFC 10024][rfc10024] (August 2026).

**Caveat (unverified on Lambda itself):** the table assumes Lambda's Node runtime uses Node's bundled OpenSSL. First deploy a throwaway function that returns `process.versions` (`node`, `openssl`) and confirm OpenSSL is 3.5.x. If it isn't, use the Go fallback.

## 2. Proof of concept (run locally)

These probes ran locally on Node v24.23.0 (OpenSSL 3.5.9) and Go 1.27.0, on 8 December 2026.

Node, default `ecdhCurve: 'auto'`:

```js
import tls from 'node:tls';
const s = tls.connect({ host, port: 443, servername: host, ALPNProtocols: ['h2', 'http/1.1'], timeout: 8000 }, () => {
  const c = s.getPeerCertificate();
  console.log({ protocol: s.getProtocol(), group: s.getEphemeralKeyInfo(), issuer: c.issuer?.O, validTo: c.valid_to, authorized: s.authorized });
  s.end();
});
```

| Host | Protocol | Negotiated group (Node) | Go `CurveID` |
|---|---|---|---|
| cloudflare.com | TLS 1.3 | X25519MLKEM768 | X25519MLKEM768 |
| pq.cloudflareresearch.com | TLS 1.3 | X25519MLKEM768 | X25519MLKEM768 |
| google.com | TLS 1.3 | X25519MLKEM768 | X25519MLKEM768 |
| www.gov.uk | TLS 1.3 | X25519MLKEM768 | X25519MLKEM768 |
| netlify.com | TLS 1.3 | X25519MLKEM768 | X25519MLKEM768 |
| example.com | TLS 1.3 | X25519MLKEM768 | X25519MLKEM768 |
| digitalorchid.co.uk (Netlify) | TLS 1.3 | X25519MLKEM768 | |
| bbc.co.uk, tesco.com, microsoft.com, wordpress.org, apache.org | TLS 1.3 | X25519MLKEM768 | |
| amazon.co.uk | TLS 1.3 | X25519 (classical) | |
| github.com | TLS 1.3 | X25519 (classical) | |
| nginx.org | **TLS 1.2** | X25519 (classical) | |

PQ-only handshake (`ecdhCurve: 'X25519MLKEM768'`): cloudflare.com succeeds. github.com, amazon.co.uk and nginx.org fail with alert 40 (`handshake_failure`). This gives a yes/no answer on any OpenSSL 3.5 build. It costs a second handshake only when the first answer is unclear.

Each handshake took 30–220 ms from a UK connection.

Go:

```go
c, _ := tls.DialWithDialer(&net.Dialer{Timeout: 8 * time.Second}, "tcp", host+":443", &tls.Config{ServerName: host})
fmt.Println(c.ConnectionState().CurveID) // X25519MLKEM768
```

## 3. What the PQ result means (and doesn't)

- It describes **the edge the visitor's browser talks to**, not the origin. A site behind Cloudflare, Fastly, CloudFront or Netlify reports what the CDN supports. That matches what browsers get, so it is the right thing to report. Phrase it as "your website's front door".
- The result is per hostname: `example.co.uk` and `www.example.co.uk` can differ. Check the hostname the user typed. Optionally also check where it redirects to.
- A classical X25519 result is not a vulnerability. In line with the NCSC's calm framing, say "not yet using the new post-quantum handshake, which usually comes with updating your server/hosting".

## 4. What else is visible from outside, and whether to report it

Everything below comes from one TLS handshake plus **one** ordinary `GET /` with redirects followed, which is what any browser visit does. Nothing probes paths, ports or versions.

| Signal | How | Reliability | Report it? |
|---|---|---|---|
| TLS version (1.3 / 1.2) | `getProtocol()` / `ConnectionState().Version` | High (exact, for the edge) | **Yes.** TLS 1.2-only is a simple "keep your stack upgraded" message (nginx.org above). |
| PQ key exchange | as above | High | **Yes**, the headline result. |
| Certificate issuer, expiry, chain valid, names | `getPeerCertificate()`, `authorized` | High | **Yes**: issuer and days to expiry. Expiry is a useful, friendly nudge. |
| HTTP/2 (ALPN) / HTTP/3 (`alt-svc`) | ALPN result; `alt-svc` header | High | Optional, as a "modern stack" signal. |
| HSTS | `Strict-Transport-Security` header | High (present or absent; max-age, preload) | **Yes**, a gentle best-practice item. |
| CDN / host | `Server` (`Netlify`, `cloudflare`, `BunnyCDN-…`), `cf-ray`, `x-served-by`/`x-cache` (Fastly/Varnish), `x-amz-cf-id`, `x-vercel-id`, `x-nf-request-id` | Medium–high: vendors set these deliberately, but proxies can strip them | **Yes**, as context ("served via Cloudflare"). It explains a PQ yes or no. |
| Server software name | `Server` header (`nginx`, `Apache`, `nginx/1.31.8`) | Medium: often generic, hidden or the CDN's name | Report only the name, neutrally. |
| Server / framework **version** | `Server: nginx/1.31.8`, `X-Powered-By: PHP/8.x` | Low–medium: frequently suppressed or backported by distros, so a version is not proof of being outdated | **Careful.** Don't list it as "vulnerable". At most: "your server advertises its version number; that's worth hiding, and worth checking it's current." Never match against CVE lists. That would look like a scan. |
| CMS | `<meta name="generator">` (wordpress.org: `WordPress 7.3-alpha…`), `/wp-content/` in HTML, `Link: …wp-json`, `x-generator`, `x-drupal-cache`, `x-shopify-stage` | Medium: high when present, often removed | **Yes**, name only ("Looks like WordPress"). It is a natural hook for "keep core and plugins updated". Mention a version only if the site itself publishes one. |
| Security headers (CSP etc.) | response headers | High (present/absent) | Probably not in v1. A grade list drifts toward "security scan" styling. |

**Not to do** (looks like a scan or pentest, or is intrusive): requesting known paths (`/wp-login.php`, `/readme.html`, `/.git/`), port scans, cipher-suite enumeration (dozens of handshakes, as SSL Labs does), version-to-CVE matching, repeated or concurrent hits, or anything beyond one handshake plus one page load. Send an honest User-Agent (for example `post-quantum-encryption.co.uk site checker (+URL)`) so site owners can see what it was.

Third-party APIs: none are needed. Qualys SSL Labs runs a full multi-minute assessment and is the "security scan" look this project avoids.

## 5. Limits, cost and abuse protection

- **Timeouts:** Netlify synchronous functions have a 60 s limit that can't be changed ([config docs][nf-config]). Use an 8–10 s socket timeout for each step. A full check (1–2 handshakes plus 1 GET) normally finishes in under 2 s.
- **Region:** the default is `cmh` (Ohio). It can be set per function, for example `dub` for lower latency to UK sites ([config docs][nf-config]).
- **Cost:** Netlify credits cost 10 credits per GB-hour of compute and 2 credits per 10k requests ([pricing][nf-pricing]). At 1 GB memory and about 2 s per check, that is roughly 0.006 credits per check, so the Free plan's 300 credits a month covers tens of thousands of checks.
- **Abuse:** code-based rate limits are available on all plans (2 rules per project on Free/Personal), set in the function's exported `config.rateLimit`, for example `windowLimit: 10, windowSize: 60, aggregateBy: ['ip','domain']` ([rate limiting][nf-rate]). Enforcement can lag by up to 10 s.
- **Further validation in the function:** accept a hostname only (no paths, no ports, no IP literals). Resolve DNS and refuse private, loopback and link-local ranges (SSRF). Allow only port 443. Cache each result per hostname for a few minutes so repeated clicks don't re-hit the target site.

## Sources

[nf-config]: https://docs.netlify.com/build/functions/optional-configuration/
[nf-edge]: https://docs.netlify.com/build/edge-functions/limits/
[nf-rate]: https://docs.netlify.com/manage/security/secure-access-to-sites/rate-limiting/
[nf-pricing]: https://www.netlify.com/pricing/
[lambda-runtimes]: https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html
[node-24.5]: https://nodejs.org/en/blog/release/v24.5.0
[node-22.20]: https://nodejs.org/en/blog/release/v22.20.0
[node-pr]: https://github.com/nodejs/node/pull/64119
[node-24.19-pr]: https://github.com/nodejs/node/pull/64654
[node-26.5-pr]: https://github.com/nodejs/node/pull/64329
[go-tls]: https://pkg.go.dev/crypto/tls
[deno-tls]: https://docs.deno.com/api/deno/~/Deno.TlsHandshakeInfo
[cf-tcp]: https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/
[rfc10024]: https://www.rfc-editor.org/rfc/rfc10024

- Netlify Functions configuration (runtime, timeouts, region, memory): <https://docs.netlify.com/build/functions/optional-configuration/>
- Netlify Edge Functions limits: <https://docs.netlify.com/build/edge-functions/limits/>
- Netlify rate limiting: <https://docs.netlify.com/manage/security/secure-access-to-sites/rate-limiting/>
- Netlify pricing (credits): <https://www.netlify.com/pricing/>
- AWS Lambda runtimes: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html>
- Node.js 24.5.0 (OpenSSL 3.5.1): <https://nodejs.org/en/blog/release/v24.5.0>
- Node.js 22.20.0 (OpenSSL 3.5.2): <https://nodejs.org/en/blog/release/v22.20.0>
- Node.js `tls` API (`getEphemeralKeyInfo`, `TLSGroup`): <https://nodejs.org/api/tls.html>
- nodejs/node#64119 "tls: report negotiated TLS groups" (merged 2026-07-01; in 26.5.0 and 24.19.0): <https://github.com/nodejs/node/pull/64119>
- Go `crypto/tls`: <https://pkg.go.dev/crypto/tls>
- Deno `TlsHandshakeInfo`: <https://docs.deno.com/api/deno/~/Deno.TlsHandshakeInfo>
- Cloudflare Workers TCP sockets: <https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/>
- RFC 10024, PQ/T hybrid key agreement for TLS 1.3: <https://www.rfc-editor.org/rfc/rfc10024>
