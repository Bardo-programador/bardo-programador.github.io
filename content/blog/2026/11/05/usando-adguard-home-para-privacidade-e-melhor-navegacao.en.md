---
title: "Using AdGuard Home for Privacy and Better Browsing"
date: 2026-11-05T16:20:18-03:00
slug: "using-adguard-home-for-privacy-and-better-browsing"
description: "An AdGuard Home tutorial for privacy with DoH and ad blocking"
tags:
  - tech
  - privacy
  - tutorial
authors:
  - name: "Bardo Programador"
    link: "https://github.com/Bardo-programador"
---
In today's post, I will show a very useful privacy feature for everyday use (for those who care about it, of course). I'll be using AdGuard Home as an ad blocker, content filter, and DoH server to make private queries directly on your computer.


# Free Up Port 53 (DNS) on the System

By default, many Linux distributions have `systemd-resolved` listening on port 53, causing an error when trying to run AdGuard Home. To solve this:

1. Edit the `/etc/systemd/resolved.conf` file:
```bash
sudo nano /etc/systemd/resolved.conf
```

2. Add or uncomment the following lines inside the `[Resolve]` section:
```ini
[Resolve]
  DNS=127.0.0.1
  DNSStubListener=no
```

3. Update the symbolic link for `/etc/resolv.conf` and restart the service:
```bash
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

# Installing AdGuard Home

Install the AdGuard Home service using Docker with Docker Compose. Save the file locally:

```yml
services:
  adguardhome:
    image: adguard/adguardhome:latest
    container_name: adguardhome
    restart: unless-stopped
    # Host mode for direct access to host network, better DNS performance and DHCP support
    network_mode: host
    volumes:
      - ~/docker-compose/adguard/work:/opt/adguardhome/work
      - ~/docker-compose/adguard/conf:/opt/adguardhome/conf
      - ~/docker-compose/adguard/certs:/opt/adguardhome/certs:ro
      - ~/docker-compose/adguard/certs/rootCA.pem:/etc/ssl/certs/mkcert-rootCA.pem:ro
    environment:
      - TZ=America/Sao_Paulo
    cap_add:
      - NET_ADMIN
      - NET_BIND_SERVICE
      - NET_RAW

    # NOTE: In "network_mode: host", the "ports" directive is not used,
    # as the container binds directly to the host machine's ports:
    # - 53/tcp and 53/udp   : Standard DNS
    # - 80/tcp              : Web Dashboard / HTTP
    # - 443/tcp and 443/udp : DoH (DNS-over-HTTPS) / HTTPS
    # - 853/tcp and 853/udp : DoT (DNS-over-TLS) / DoQ (DNS-over-QUIC)
    # - 3000/tcp            : Initial setup wizard
```

And run it with:
```bash
docker compose up -d
```

1. Open your browser at: `http://localhost:3000` (or `http://127.0.0.1:3000`).
2. Follow the setup wizard:
   - **Web Interface**: Select all interfaces (`0.0.0.0`) and port `80`.
   - **DNS Server**: Select all interfaces (`0.0.0.0`) and port `53`.
   - **Credentials**: Set the administrator username and password.
3. Once completed, the dashboard will be accessible at `http://localhost` (ou `http://127.0.0.1`).

# Certificate Configuration
Since this setup is for a single device, I preferred using `mkcert` instead of `Let's Encrypt`:

```bash
mkcert -install

mkdir -p ~/docker-compose/adguard/certs 
cd ~/docker-compose/adguard/certs 
mkcert -cert-file adguard.crt -key-file adguard.key adguard.home localhost 127.0.0.1

cat adguard.crt "$(mkcert -CAROOT)/rootCA.pem" > fullchain.crt
```

If you don't want to install mkcert locally, you can use a container:

```bash
mkdir -p ~/docker-compose/adguard/certs 
cd ~/docker-compose/adguard/certs 
docker run --rm \
  -v "$(pwd)/certs:/certs" \
  -e CAROOT=/certs \
  alpine:latest sh -c "
    apk add --no-cache curl && \
    curl -sL https://github.com/FiloSottile/mkcert/releases/download/v1.4.4/mkcert-v1.4.4-linux-amd64 -o /usr/local/bin/mkcert && \
    chmod +x /usr/local/bin/mkcert && \
    mkcert -install && \
    mkcert -cert-file /certs/adguard.crt -key-file /certs/adguard.key adguard.home localhost 127.0.0.1 ::1 && \
    cat /certs/adguard.crt /certs/rootCA.pem > /certs/fullchain.crt
  "
```

# Configuring the Domain on the Machine

For the machine to resolve the domain and accept the certificate:
1. In the AdGuard Home dashboard, go to **Filters > DNS rewrites**.
2. Click **Add DNS rewrite**:
	- **Domain name**: `adguard.home`
	- **IP address**: `127.0.0.1`

# Enabling DoH

1. Go to **Settings > Encryption settings**.
2. Check **Enable encryption**.
3. **Server name**: `adguard.home`
4. Select **Set path to certificate files**:
	- **Certificate file path**: `/opt/adguardhome/certs/fullchain.crt`
	- **Private key file path**: `/opt/adguardhome/certs/adguard.key`
5. Save settings.

# Making Browsers Trust the Certificate

#### A. Flatpak Browsers (Brave, Chrome, Edge)
Browsers installed via Flatpak run in an isolated sandbox and have their own certificate store:
1. Open `brave://settings/certificates` (or `chrome://settings/certificates`).
2. Go to the **Authorities** tab.
3. Click **Import** and select the file:
   `/home/{your-username}/docker-compose/adguard/certs/rootCA.pem`
4. Check the box: ☑️ **"Trust this certificate for identifying websites"**.
5. Click **OK** and restart the tab.

#### B. Firefox (Native or Flatpak)
1. Open `about:preferences#privacy`.
2. Scroll down to **Certificates** and click **View Certificates...**
3. In the **Authorities** tab, click **Import...** and select `rootCA.pem`.
4. Check the box to trust for websites and confirm.

#### C. Fedora System (Native / CLI)
For terminal tools (`curl`, scripts) to trust the CA:
```bash
sudo cp ~/docker-compose/adguard/certs/rootCA.pem /etc/pki/ca-trust/source/anchors/mkcert-rootCA.pem
sudo update-ca-trust
```

Now you can access **`https://adguard.home`** over a secure connection.

---

# 5. DoH (DNS-over-HTTPS) Configuration

## A. For Internet Queries (Upstream DoH)
AdGuard Home receives queries from your machine and resolves them 100% encrypted over the internet via DoH:

1. Go to: **Settings > DNS settings**.
2. In the **Upstream DNS servers** field, use:
   ```text
   https://cloudflare-dns.com/dns-query
   https://dns.quad9.net/dns-query
   https://dns.adguard-dns.com/dns-query
   ```
   *(Or if you want extra malware and adult content blocking via Cloudflare upstream: `https://family.cloudflare-dns.com/dns-query`)*.
3. Check the **Parallel requests** option.
4. Enable the **Enable DNSSEC** option.
5. Click **Apply** and **Test upstreams**.

### B. Using Local DoH in Applications and Browsers
The secure local endpoint for DoH is:
```text
https://adguard.home/dns-query
```
You can configure it in your browser under **Secure DNS** (*Use secure DNS > Custom*).

---

# DNS Filtering for Problematic Content

### A. For Parental Controls and Safe Browsing
1. Go to **Settings > General settings**.
2. Enable:
   - **Use AdGuard browsing security service (SafeBrowsing)**: Blocks phishing, malware, and suspicious sites.
   - **Use AdGuard parental control**: Blocks adult websites.
   - **Enforce safe search**: Enables SafeSearch on Google, YouTube, Bing, and DuckDuckGo.

### B. Recommended Blocklists
1. Go to **Filters > DNS blocklists**.
2. Click **Add blocklist > Add a custom list**:
   - **Hagezi Multi PRO** (Ads, trackers, and telemetry):
     `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt`
   - **Hagezi Threat Intelligence Feeds** (Malware, phishing, and scams):
     `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/tif.txt`
   - **OISD** (Excellent balance without false positives):
     `https://big.oisd.nl`

   You can also add any default list you find useful.

### C. Blocking Specific Services
1. Go to **Filters > Blocked services**.
2. Block social networks or services you want to restrict with a single click (e.g., TikTok, Discord, Steam, etc.).

---

# How to Point Your Computer to AdGuard Home

To route all DNS traffic from your computer through AdGuard Home:
1. On your machine, open **Settings > Network** (or Wi-Fi).
2. Click the gear icon next to your active connection and go to the **IPv4** tab.
3. Under **DNS**, disable the "Automatic" option and enter:
   ```text
   127.0.0.1
   ```
4. Click **Apply** and reconnect to the network.

# Limitations

This setup is useful for a single machine. However, it is also possible to configure a server to receive requests directly from your router and apply all these settings network-wide. In that case, you could even host other services on the computer using these same configurations and build a private `Home Server`.
