# Technitium DNS Server

## Setup

1. Set an **admin password** on the **Configuration** tab. The app doesn't start without one.
2. If another DNS server uses port 53 on this device, change both DNS ports under **Network**, for example to 5354. The app doesn't start while its ports are in use.
3. Start the app and open the web console. Log in as `admin`.

## First start

Technitium reads the options and the defaults below only on the first start. Later changes are made in the web console.

| Setting | Default |
|---|---|
| Ad blocking | On, with the AdGuard DNS filter |
| Forwarders | `1.1.1.1` and `1.0.0.1` |
| Logs | Kept for 14 days |
| Statistics | Kept for 90 days |

## Good to know

- Lookups from Home Assistant and its apps show up in the console under a Docker address (`172.30.32.1`). Other devices show up under their own address.
- Home Assistant backups include the settings, zones and Technitium's own apps. The logs and the downloaded block lists aren't included. Technitium downloads the lists again.
- Turn on **Watchdog** to restart the app after a crash.
- DNS-over-TLS, DNS-over-HTTPS, DHCP and clustering need other ports, which this app doesn't open.
