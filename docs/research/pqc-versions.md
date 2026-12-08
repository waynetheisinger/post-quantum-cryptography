# Which versions bring post-quantum encryption, and when?

Research for [#6](https://github.com/waynetheisinger/post-quantum-cryptography/issues/6) (map [#3](https://github.com/waynetheisinger/post-quantum-cryptography/issues/3)). Compiled 8 December 2026. Fact base for the site checker's "what's holding you back" advice, the guide and the follow-up emails.

**Confidence markers.** Unmarked claims are taken from the vendor's or standards body's own page, linked inline. *(secondary)* means the claim comes from a third-party compatibility table (mostly Cloudflare's, which its maintainers keep up to date but which is not the vendor's own word). *(date approx.)* means the release date is from general knowledge, not from a page fetched for this research. Re-check those before quoting them as exact.

## The short answer

- **What "post-quantum encryption on the web" means today:** a *hybrid key exchange* in TLS 1.3. The browser and server agree a session key using both a classical method (X25519) and a post-quantum one (ML-KEM-768). The standard name is **X25519MLKEM768**, now an IETF Proposed Standard: [RFC 10024](https://datatracker.ietf.org/doc/rfc10024/) (August 2026), which also defines SecP256r1MLKEM768 and SecP384r1MLKEM1024.
- **Browsers are done.** Chrome and Edge 131+, Firefox 132+ and Safari 26+ offer it by default. Every up-to-date visitor is already asking for it.
- **The server side is the gap.** A website gets post-quantum key exchange when the thing that terminates TLS (CDN, load balancer or web server) is recent enough: in practice **OpenSSL 3.5+** (April 2025) underneath nginx/Apache, **Go 1.24+** (Caddy 2.10+, Traefik), **Java 27**, **Node 22.20+/24.5+**, or a CDN that has switched it on (Cloudflare, Netlify, Fastly, CloudFront).
- **TLS 1.3 is mandatory.** The NCSC: "TLS 1.3 is the only version that supports PQC; earlier versions will not be upgraded."
- **Certificates are still classical.** No browser accepts post-quantum certificates on the public web yet. That is the next stage (Merkle Tree Certificates, first issuance planned 2027), and nobody can buy their way into it today.
- **The UK line is calm.** NCSC timelines: discovery and planning by 2028, highest-priority migration by 2031, complete by 2035. The NCSC says data in transit is likely high priority for many organisations and "you should be aiming to make this move now". For smaller firms on commodity IT, migration "should happen seamlessly" as vendors update. Keeping software upgraded is the route.

## Checker table: what's holding you back

For the checker's advice. "Default" means on with no configuration once you are on that version.

| Where TLS ends | Post-quantum by default from | Released | What holds sites back |
|---|---|---|---|
| **Cloudflare** (proxied, orange cloud) | Visitor side on by default since 2022, all plans | 2022 | Nothing for the visitor leg. Origin leg uses PQ when the origin supports it. |
| **Netlify** | Every site on Standard and High-Performance Edge | 2026 | Nothing for the visitor leg; your own origins and Functions' outbound calls are yours to upgrade. |
| **Fastly** | TLS 1.3 clients, rollout from April 2025; origin-side toggle from January 2026 | 2025 | Delivery (VCL) services may need the setting on; origin leg is opt-in. |
| **AWS CloudFront** | Viewer connections prefer hybrid PQ, no customer action | Sept 2025 | Old TLS 1.2-only clients. |
| **nginx** | Any build linked against OpenSSL 3.5+ | from Apr 2025 | Old OS (Ubuntu 22.04/24.04, Debian 12 ship OpenSSL 3.0); an explicit `ssl_ecdh_curve` list that omits the hybrid group. |
| **Apache httpd** | Any build linked against OpenSSL 3.5+ *(by inheritance from OpenSSL's default group list; no Apache-specific doc found)* | from Apr 2025 | Same as nginx; an explicit `SSLOpenSSLConfCmd Curves/Groups` list that omits the hybrid group. |
| **Caddy** | 2.10.0+ | Apr 2025 *(date approx.)* | Running an older Caddy. |
| **Traefik** | 3.4.2+ / 2.11.26+ *(secondary)* | 2025 | Running an older Traefik. |
| **IIS / Windows Server** | Windows Server 2025 with KB5099536 (14 July 2026), **off by default** | Jul 2026 | Must be enabled by an admin; Server 2022 and older have no support. |
| **cPanel / Plesk shared hosting** | No vendor statement. Plesk staff: "not natively supported"; works if nginx runs against OpenSSL 3.5+ | n/a | The host's OS and OpenSSL version. Ask the host, or move to a CDN in front. |
| **Old TLS** | n/a | n/a | Any server still on TLS 1.2 can never offer PQ key exchange. |

Checker heuristics this supports:

1. **No TLS 1.3** → the blocker is the protocol version itself; upgrade the server or put a CDN in front.
2. **TLS 1.3 but no X25519MLKEM768** → almost always an old OpenSSL (pre-3.5) under nginx/Apache, an old OS release, Windows Server without the setting enabled, or a hand-written curve/group list.
3. **Behind Cloudflare, Netlify, Fastly or CloudFront** → visitors are already protected on the CDN leg; the CDN-to-origin leg depends on the origin.

## Browsers

| Browser | PQ key exchange by default | Released | Source |
|---|---|---|---|
| Chrome | 131+ (X25519MLKEM768). Chrome 124 shipped the pre-standard X25519Kyber768 in 2024. | Nov 2024 *(date approx.)* | [Google Security Blog, 13 Sept 2024](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html): Chrome 131 switches from Kyber (codepoint 0x6399) to ML-KEM (0x11EC) |
| Edge, Brave, Opera | Chromium 131+ | Nov 2024 onward | *(secondary)* [Cloudflare PQC support table](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/) |
| Firefox | 132+ desktop; HTTP/3 from 135/136; Android 145+ | Oct 2024 *(date approx.)* | [Bugzilla 1919097](https://bugzilla.mozilla.org/show_bug.cgi?id=1919097), [Mozilla blog](https://blog.mozilla.org/en/mozilla/post-quantum-transition/), [Firefox Android 145 notes](https://www.firefox.com/firefox/android/145.0/releasenotes/) |
| Safari and all Apple apps using system TLS | iOS 26, iPadOS 26, macOS Tahoe 26, visionOS 26, watchOS 26 | Sept 2025 *(date approx.)* | [Apple: Prepare your network for quantum-secure encryption in TLS](https://support.apple.com/en-gb/122756) |

Apple's page also gives a server check on macOS Tahoe: `nscurl --tls-diagnostics` reports whether the server negotiated X25519MLKEM768.

## TLS libraries

| Library | Status | Version / date | Source |
|---|---|---|---|
| **OpenSSL** | Default. The default group list prefers hybrid PQC; default keyshares offer X25519MLKEM768 and X25519. | 3.5.0, 8 April 2025 (LTS). 3.6 adds SecP256r1MLKEM768. | [OpenSSL 3.5 release notes](https://openssl-library.org/news/openssl-3.5-notes) |
| **BoringSSL** (Chrome, Android, many Google products) | Supported (X25519MLKEM768) | 2024 | [BoringSSL commit](https://boringssl.googlesource.com/boringssl/+/7fb4d3da5082225c7180267e9daad291887ce982) |
| AWS-LC / s2n-tls | Supported, all three hybrids | n/a | *(secondary)* Cloudflare table |
| GnuTLS | Supported with leancrypto or liboqs | 3.8.9+ | *(secondary)* Cloudflare table |
| rustls | Default | 0.23.27+ | *(secondary)* Cloudflare table |
| Botan | Default | 3.7.0+ | *(secondary)* Cloudflare table |
| Windows Schannel | Supported, **off by default** | Windows 11 24H2/25H2 (KB5089573, May 2026); Windows Server 2025 (KB5099536, 14 July 2026) | [Microsoft: Windows TLS 1.3 and post-quantum crypto FAQ](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389): "No not by default; you must enable it." Enable with `Enable-TlsEccCurve -Name "X25519_MLKEM768" -Position 0`. |

## Web servers

| Server | Status | Source |
|---|---|---|
| **nginx** | On by default when linked against OpenSSL 3.5+: with no `ssl_ecdh_curve`, nginx uses OpenSSL's defaults, which start with X25519MLKEM768. Run `nginx -V` to see the linked OpenSSL. An explicit list such as `X25519:prime256v1:secp384r1` silently drops PQ. RHEL 9 needs `update-crypto-policies --set DEFAULT:PQ`. | [NGINX blog: PQC support in NGINX](https://blog.nginx.org/blog/pqc-nginx) |
| **Apache httpd** | Uses whatever OpenSSL it links against, so OpenSSL 3.5+ gives PQ by default unless the config sets a group/curve list that leaves it out. No Apache-project statement found. | Inference from [OpenSSL 3.5 notes](https://openssl-library.org/news/openssl-3.5-notes); [mod_ssl `SSLOpenSSLConfCmd`](https://httpd.apache.org/docs/trunk/mod/mod_ssl.html) |
| **Caddy** | Default from 2.10.0 (built on Go 1.24+). PQ signatures blocked on Go's ML-DSA. | [Caddy v2.10.0 release](https://github.com/caddyserver/caddy/releases/tag/v2.10.0); *(secondary)* Cloudflare table |
| **IIS** | Inherits Windows Schannel: Windows Server 2025 with KB5099536, after an admin enables the group. Microsoft's FAQ does not discuss IIS by name. | [Microsoft FAQ](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389) |
| Traefik | Default 3.4.2+ and 2.11.26+ | *(secondary)* Cloudflare table |

## Language runtimes

Most business websites terminate TLS in the web server or CDN, so the runtime matters mainly for **outbound** calls (payment gateways, APIs) and for apps that serve TLS themselves (Node, Go, Java services).

| Runtime | Status | Version / date | Source |
|---|---|---|---|
| **Go** | Default in `crypto/tls` (X25519MLKEM768; opt out with `GODEBUG=tlsmlkem=0`). Go 1.26 adds SecP256r1MLKEM768 and SecP384r1MLKEM1024 to defaults. | 1.24, Feb 2025 *(date approx.)* | [Go 1.24 release notes](https://go.dev/doc/go1.24), [crypto/tls defaults.go](https://go.googlesource.com/go/+/HEAD/src/crypto/tls/defaults.go) |
| **Java (OpenJDK)** | Default: X25519MLKEM768 first in the default named groups (JEP 527). JDK 25 LTS and earlier: no PQ in TLS. | JDK 27, 15 Sept 2026 | [JEP 527](https://openjdk.org/jeps/527), [Oracle Java 27 release](https://www.oracle.com/news/announcement/oracle-releases-java-27-and-strengthens-post-quantum-cryptography-support-2026-09-15/) |
| **Node.js** | Default (bundled OpenSSL 3.5) | 24.5.0+ (OpenSSL 3.5.1, mid-2025) and 22.20.0+ (backport). Node 20 bundles OpenSSL 3.0: no PQ. | *(secondary)* Cloudflare table; Node release notes quoted via third parties |
| **Python** | Uses the OpenSSL it is built against: PQ when that is 3.5+ (e.g. Debian 13 / Ubuntu 26.04 system Python, `python:3.14` Docker image on trixie). Python 3.15 adds `ssl` group-selection methods. | Depends on build | *(secondary)* [AWS: post-quantum TLS in Python](https://aws.amazon.com/blogs/security/post-quantum-tls-in-python); official-installer OpenSSL version not confirmed |
| **PHP** | PHP does not terminate TLS for websites (the web server does). Outbound calls via curl/openssl streams use the system OpenSSL, so PQ follows the OS. No PHP-level PQ API confirmed for 8.5. | Depends on OS | No PHP-project statement found |
| **.NET** | .NET 10 (Nov 2025) adds ML-KEM/ML-DSA APIs. For TLS, `SslStream` uses the OS stack: OpenSSL 3.5+ on Linux, Schannel on Windows (off by default), not supported on macOS in .NET 10. | .NET 10, 18 Nov 2025 | [.NET blog: PQC in .NET](https://devblogs.microsoft.com/dotnet/post-quantum-cryptography-in-dotnet/) (does not state TLS key-exchange defaults; the OS-stack point is inference) |

## CDNs and hosts

| Provider | Visitor-to-edge | Edge-to-origin | Source |
|---|---|---|---|
| **Cloudflare** | Default since 2022, free on all plans. About 73% of human connections to Cloudflare were PQ-encrypted by December 2026. | Automatic: prefers PQ when the origin supports it. | [Project Quantum Leap, 3 Dec 2026](https://blog.cloudflare.com/project-quantum-leap/), [PQC to origin docs](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/) |
| **Netlify** | Default for every site on Standard and High-Performance Edge (also api.netlify.com). | Customer's responsibility (own origins, Functions' outbound calls). | [Netlify's post-quantum posture](https://www.netlify.com/blog/netlify-post-quantum-posture/) |
| **Fastly** | Rollout across the fleet from April 2025; TLS 1.3 clients negotiate it automatically. | Opt-in for delivery backends (`ssl_enable_pq_kex`), from January 2026; default in Compute. | [Fastly: PQ key exchange to origins](https://www.fastly.com/blog/post-quantum-key-exchange-origins/) |
| **AWS CloudFront** | Viewer connections prefer hybrid PQ, no customer action; TLS 1.3-only policy available. | n/a | [AWS What's New, Sept 2025](https://aws.amazon.com/about-aws/whats-new/2025/09/amazon-cloudfront-TLS-policy-post-quantum-support), [AWS PQ readiness](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/) |
| **cPanel** | No public cPanel/EasyApache statement found. Depends on the server's OpenSSL. | | n/a |
| **Plesk** | Plesk staff: "PQC is not natively supported by Plesk"; an internal case is open with no timeline. Users report X25519MLKEM768 working on Plesk 18.0.82 when nginx runs against OpenSSL 3.5.x. | | [Plesk forum thread](https://talk.plesk.com/threads/support-post-quantum-pqc.394223/) (vendor staff, forum) |
| **UK shared hosts** (20i, Krystal, IONOS, Fasthosts, 123-reg etc.) | No public statements found. Support follows each host's OS and OpenSSL version, so test the site directly. | | n/a |

Adoption context: F5 Labs found 8.6% of the top million sites supported hybrid PQ key exchange and said the UK leads on adoption *(secondary)* ([F5 Labs: State of PQC on the web](https://www.f5.com/labs/articles/the-state-of-pqc-on-the-web)).

## Operating system LTS releases

The OS release decides which OpenSSL the stock nginx, Apache, PHP and Python packages use. This is the most common hidden blocker on self-managed servers and shared hosting.

| OS | OpenSSL | PQ by default? | Released | Source |
|---|---|---|---|---|
| **Ubuntu 26.04 LTS** | 3.5 | Yes: TLS negotiates X25519MLKEM768 by default (also 25.10). OpenSSH 10.2 with mlkem768x25519 too. | Apr 2026 | [Ubuntu: From LTS to LTS](https://discourse.ubuntu.com/t/from-lts-to-lts-two-years-of-foundations-work-on-ubuntu/81259), [Canonical: security in 26.04](https://canonical.com/blog/2026/04/10/ubuntu-26-04-lts-security-updates/) |
| Ubuntu 24.04 / 22.04 LTS | 3.0 | No (only via add-ons such as oqsprovider) | 2024 / 2022 | [NGINX blog](https://blog.nginx.org/blog/pqc-nginx), [Ubuntu how-to](https://discourse.ubuntu.com/t/how-to-22-04-and-24-04-users-get-full-post-quantum-cryptography-support-in-openssl-via-oqsprovider/82362) |
| **Debian 13 "trixie"** | 3.5 | Yes, via OpenSSL 3.5 defaults (stock nginx on Debian 13 is PQ-capable) | Aug 2025 *(date approx.)* | [Debian 13 release notes: what's new](https://www.debian.org/releases/trixie/release-notes/whats-new.html), [NGINX blog](https://blog.nginx.org/blog/pqc-nginx) |
| Debian 12 "bookworm" | 3.0 | No | 2023 | same |
| **RHEL 10.1+** (and Alma/Rocky 10.1+) | 3.5 | Yes: DEFAULT crypto policy prefers hybrid ML-KEM for TLS and SSH in OpenSSL, GnuTLS, NSS and Go. Opt out with `DEFAULT:NO-PQ`. RHEL 10.0 shipped OpenSSL 3.2: no. | Nov 2025 *(date approx.)* | [Red Hat PQC in RHEL](https://access.redhat.com/security/pqc/rhel), [RHEL 10 crypto policies](https://docs.redhat.com/en/documentation/Red_Hat_Enterprise_Linux/10/html/security_hardening/using-system-wide-cryptographic-policies) |
| RHEL 9.7+ (Alma/Rocky 9) | 3.5 | Opt-in: `update-crypto-policies --set DEFAULT:PQ` | 2025 | [Red Hat PQC in RHEL](https://access.redhat.com/security/pqc/rhel) |
| **Windows Server 2025** | Schannel | Available from KB5099536 (14 July 2026), off by default | Jul 2026 | [Microsoft FAQ](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/windows-tls-1-3-and-post-quantum-crypto-faq/4556389) |
| Windows Server 2022 and older | Schannel | No | | same (not listed) |

## Key exchange versus certificates

Two separate jobs are being upgraded on different timetables:

- **Key exchange (confidentiality).** Protects what is sent. This is the part exposed to "harvest now, decrypt later", and it is the part that is **deployed today**: hybrid X25519MLKEM768 in browsers, CDNs and current server software.
- **Signatures and certificates (authentication).** Prove the site is who it says it is. A quantum computer could forge these only once it exists, so there is no retrospective risk to past traffic. **Not deployed on the public web yet.** No browser trusts post-quantum certificates in its root store today ([Cloudflare PQC support table](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/); [Netlify](https://www.netlify.com/blog/netlify-post-quantum-posture/): "browsers don't yet accept post-quantum certificates on the public web").
  - Chrome is pursuing **Merkle Tree Certificates** (IETF PLANTS working group) rather than adding ML-DSA X.509 certificates to its root store.
  - **Let's Encrypt** plans an MTC staging environment for late 2026 and production readiness in 2027 ([Let's Encrypt, 3 June 2026](https://letsencrypt.org/2026/06/03/pq-certs.html)). On 3 December 2026 it said it would accelerate this work ([Let's Encrypt, 3 Dec 2026](https://letsencrypt.org/2026/12/03/crypto-algorithms)). Meanwhile it asks server operators to support X25519MLKEM768.
  - **Cloudflare** plans first MTC issuance in early 2027, free ([Project Quantum Leap](https://blog.cloudflare.com/project-quantum-leap/)).
  - The NCSC's October 2026 TLS update covers key establishment only; post-quantum authentication recommendations are to follow "in the coming months".

For the business buyer: the action available now is key exchange, which comes from upgrading. Post-quantum certificates will arrive through the normal automatic certificate renewal (Let's Encrypt, CDN-managed certificates) once browsers accept them, so a site on current software and auto-renewing certificates is in the right place for that too.

## The UK official picture (NCSC)

| Item | Date | What it says | Link |
|---|---|---|---|
| **Migration timelines** | 20 March 2025 | **By 2028:** define migration goals, full discovery, initial plan. **By 2031:** carry out early, highest-priority migration activities. **By 2035:** complete migration of all systems, services and products. For organisations mainly on commodity IT (standard browsers, operating systems), migration "should happen seamlessly" as vendors update; those with bespoke software need "PQC-compatible updates or replacements". | [Timelines for migration to PQC](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines), [news: roadmap unveiled](https://www.ncsc.gov.uk/news/pqc-migration-roadmap-unveiled) |
| **Post-quantum updates to the TLS guidance** | 15 October 2026 | Recommends both hybrid PQ/traditional (per RFC 10024, "the most widely deployed in commonly-used libraries") and pure PQ choices. "TLS 1.3 is the only version that supports PQC; earlier versions will not be upgraded." Protecting data in transit is likely high priority for many organisations, so "you should be aiming to make this move now". Authentication recommendations to follow. | [Blog: Post-quantum updates to our TLS guidance](https://www.ncsc.gov.uk/blogs/post-quantum-updates-to-our-tls-guidance), [Using TLS to protect data](https://www.ncsc.gov.uk/guidance/using-tls-to-protect-data) |
| **Statement on recent PQC research** | 1 December 2026 | CTO Ollie Whitehouse, responding to four papers published by Anthropic on AI-assisted cryptanalysis: the research "does not represent a threat to the standardised and deployed lattice-based post-quantum cryptography algorithms" (ML-KEM, ML-DSA); a practical attack would need "enormous" resources. "Our advice to organisations remains unchanged." Keep to the timelines, fund the transition, build in crypto-agility. | [NCSC statement on recent PQC research](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) |
| **NCSC advises urgent action on migration** | 2 December 2026 | CEO Richard Horne, responding to a US NSA advisory: follow the timelines, "with a particular focus on completing the highest priority actions by 1st January 2031"; adopt the NCSC's PQC TLS profiles; understand your cloud provider's PQC plans. For most users and systems, the priority remains overall cyber resilience and "a measured approach". | [NCSC advises urgent action](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography) |
| **"Harvest now, decrypt later"** | 14 Aug 2024 (v2.0) | The NCSC does not use the slogan. Its wording: "For key establishment and encryption, there is a risk from an attacker collecting and storing data today and decrypting it at some point in the future." It adds that this is "only likely to be worthwhile for very high-value information". For signatures, the threat is future forgery, not retrospective. | [Next steps in preparing for PQC](https://www.ncsc.gov.uk/paper/next-steps-in-preparing-for-post-quantum-cryptography) |

Tone note for the copy: the NCSC's own framing is measured. Most organisations get there by keeping commodity software updated, and harvesting is worthwhile only for very high-value data. Use that framing and avoid fear.

## How to test a site (for the checker and the guide)

- `openssl s_client -connect example.co.uk:443 -groups X25519MLKEM768 -tls1_3` (needs a client on OpenSSL 3.5+): success means the server supports it.
- On macOS Tahoe 26: `nscurl --tls-diagnostics https://example.co.uk` reports the negotiated group ([Apple](https://support.apple.com/en-gb/122756)).
- In Chrome DevTools, Security tab: the connection's key exchange shows X25519MLKEM768.

## Gaps and open questions

- No public statements from cPanel or the main UK shared hosts (20i, Krystal, IONOS, Fasthosts, 123-reg). The checker should test, not assume.
- Exact release dates marked *(date approx.)* were not fetched from vendor pages in this pass.
- Node.js and Traefik version thresholds come from Cloudflare's table, not the projects' own notes.
- PHP 8.5's OpenSSL extension: no confirmed PQ API; irrelevant to inbound site TLS but relevant to outbound calls.
- Python's official Windows/macOS installers: which OpenSSL they bundle in 3.14 is not confirmed.
