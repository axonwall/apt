# apt.axonwall.com — Official Axonwall APT Repository

Signed Debian 13 (Trixie) & Ubuntu 24.04 APT repository for [`axonwall/axonwall`](https://github.com/axonwall/axonwall) packages (`axonwall`, `axonwall-minimal`, `axonwall-vault`, `axonwall-k3s-storage`).

## Architecture (Option A)

- **Metadata & Keys (GitHub Pages)**: This repository's workflow builds and signs `dists/trixie`, `dists/stable`, and `dists/rolling` indexes plus `axonwall-archive-keyring.gpg` into `_site/` (< 200 KiB total), deploying to GitHub Pages (`apt.axonwall.com`).
  - `trixie` & `stable`: Index the latest **5** stable `v*` GitHub Releases from `axonwall/axonwall`.
  - `rolling`: Indexes the single highest semver version in the `rolling-latest` release.
  - Every ingested `.deb` has its `.deb.sha256` and `.deb.sha256.sig` verified against [`keys/release-signing/release-signing.pub`](./keys/release-signing/release-signing.pub) before indexing.
- **Package Pool (GitHub Releases + Cloudflare Redirect)**: Package entries point to `pool/<tag>/<file>.deb`. Cloudflare serves `/dists/*` and keyrings from GitHub Pages while issuing a `302` redirect on `https://apt.axonwall.com/pool/*/*` to `https://github.com/axonwall/axonwall/releases/download/${1}/${2}`. `apt` natively follows HTTPS redirects and verifies the SHA-256 and GPG `InRelease` signature before invoking `dpkg`.

## Client Usage

```bash
sudo install -m 0755 -d /usr/share/keyrings
curl -fsSL https://apt.axonwall.com/axonwall-archive-keyring.gpg | sudo tee /usr/share/keyrings/axonwall-archive-keyring.gpg >/dev/null
curl -fsSL https://apt.axonwall.com/axonwall.sources | sudo tee /etc/apt/sources.list.d/axonwall.sources >/dev/null
sudo apt update && sudo apt install axonwall
```

Available edition packages (mutually exclusive via `Conflicts:`): `axonwall`, `axonwall-minimal`, `axonwall-vault`, `axonwall-k3s-storage`.
For the rolling channel, replace `axonwall.sources` with `https://apt.axonwall.com/axonwall-rolling.sources`.

> **Dual-Root ZFS A/B Appliance Note**: ISO appliances installed in Dual-Root ZFSBootMenu mode should continue upgrading via `axonwall-update` rather than enabling `axonwall.sources`.

## Cloudflare Configuration (`axonwall.com` zone)

1. **DNS**: Add `CNAME` record `apt` -> `axonwall.github.io`, **Proxied (orange cloud)**.
2. **SSL/TLS**: Ensure mode is **Full** (or **Full (strict)** once GitHub Pages provisions the certificate).
3. **Redirect Rule** (`Rules -> Redirect Rules -> Create rule`):
   - **When incoming requests match**: Wildcard pattern `https://apt.axonwall.com/pool/*/*`
   - **Target URL (Dynamic)**: `https://github.com/axonwall/axonwall/releases/download/${1}/${2}` with Status Code **302**.

## Local Testing

```bash
./scripts/test-apt-repo.sh
```
