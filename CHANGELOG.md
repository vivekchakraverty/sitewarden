# Changelog

## 0.4.0 (2026-12-05)

### Added
- Backup & restore page: save your setup to a `.swsettings` file and load it into a newer version, a fresh install or another computer. The file holds sites and their verification, Cloudflare and deep-scanner settings and the Cloudflare change log, plus optionally the scan history and all API keys and tokens. Keys are encrypted in the file with a passphrase (scrypt + AES-256-GCM), since the OS key store only works on the original Windows account. Loading merges sites by host name, never duplicates history, and refuses files from a newer format with a clear message.

### Fixed
- Oracle agent (0.5.0): Nuclei templates are actually downloaded. `nuclei -ut -duc` silently skipped the download, so every VM scan failed with "no templates provided for scan". The agent now checks that templates exist, retries every run until they do, and only then marks the daily update done.
- A VM scan where Nuclei or ZAP failed shows **scan incomplete** instead of **no high issues**, and the scan history says the result is incomplete.
- When the VM keeps polling with a token the Worker rejects, the Oracle page says **token rejected** with the fix (rotate the token and run `set-token` on the VM) instead of just **offline**.
- The VM heartbeat reports how many Nuclei templates are installed, and the Oracle page warns when there are none.
- cloud-init adds 4 GB of swap on small VMs (under ~3 GB of memory, such as E2.1.Micro), where ZAP otherwise stalls and SSH drops.

## 0.3.0 (2026-12-02)

### Added
- Verifying a domain for the first time redeploys the Cloudflare agent automatically and queues an Oracle VM scan of every covered site, not just the new one.
- "Scan all sites now" on the Oracle agent page.
- Cloudflare agent option to cover every domain in the account: each active zone is added as a site (verified by being active in the account), monitored, and scanned by the VM. New zones are picked up on each redeploy.
- Optional guard-script injection through Worker routes (`site/*`, `www.site/*`, fail open), so sites don't need a manual `<script>` tag. Routes are removed when the option is turned off or the agent is removed.
- Domains that are active zones in the connected Cloudflare account can be verified without a TXT record or meta tag.

### Changed
- "Scan now" on the VM redeploys the agent first if the domain isn't covered yet, instead of asking you to.
- The API token needs Zone > Workers Routes > Edit for guard injection.

## 0.2.0 (2026-11-26)

### Added
- macOS (`.dmg` for Apple Silicon and Intel) and Linux (`.AppImage`, `.deb`) packages, built by CI on each OS.
- CI runs typecheck and tests on Windows, macOS and Linux, and packages all three. Tagged releases publish every installer with a `.sha256`.
- On macOS, uses the Java bundled with `ZAP.app` before downloading one.

### Fixed
- Nuclei and the private Java runtime are marked executable after extraction on macOS and Linux.
- On Linux without a keyring, keys are no longer stored with Electron's weak "basic_text" fallback; the app explains how to enable GNOME Keyring or KWallet instead.
- The keys file is written owner-only (0600).
- Only one copy of the app runs at a time.

## 0.1.0 (2026-11-26)

First public release.

### Scanning
- Domain ownership verification (DNS TXT or meta tag), re-checked every 30 days.
- Quick scan: HTTPS and certificates, security headers, cookie flags, outdated JS libraries, mixed content, Subresource Integrity, exposed sensitive files, SPF/DMARC/CAA.
- Malware and blacklist checks with your own keys: Google Safe Browsing, VirusTotal, URLhaus.
- Scores and grades, a fix library with platform-specific steps, HTML report export.
- Deep scans on this computer: Nuclei (non-intrusive templates) and OWASP ZAP baseline (spider + passive), with progress and cancel.
- First-launch setup downloads Nuclei, its templates and (when ZAP needs it) a private Java 21, all checksum-verified; templates refresh weekly.

### Cloudflare
- Connect your own Cloudflare account with a scoped API token.
- Revertable zone hardening: Always HTTPS, TLS 1.2+, HTTPS rewrites, Bot Fight Mode, security headers, CSP report-only, login rate limit, HSTS, SSL Full (strict).
- Monitoring agent Worker + D1 deployed into your account: uptime, new third-party script detection, Safe Browsing/URLhaus, CSP reports, Slack/Discord alerts.
- Optional `guard.js` browser script, with a live CSP compatibility check and a one-click Cloudflare fix.

### Oracle scan agent
- cloud-init for an Oracle Cloud Always Free VM (or any Linux + Docker) that runs scheduled Nuclei + ZAP scans and reports through your Worker. Outbound-only, with a separate limited token.

### Known limitations
- The Windows installer isn't code-signed; no macOS or Linux packages (added in 0.2.0).
- Cloudflare and Oracle features are tested against mocked APIs but not yet against live accounts.
