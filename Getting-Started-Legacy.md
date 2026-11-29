# Legacy Getting Started

<!-- quip -->
> 💬 **sam_is_the_noc:** The way we used to do it. Slower, more manual.
<!-- /quip -->

> Archived bash stack. New installs: [Getting Started](Getting-Started) (uvpn).

## Mac LAN client

```bash
cd legacy/Public/mac
sudo bash install.sh
sudo nano /opt/tunnel-monitor/config.env
tunnel-check --test-email
```

## UniFi gateway

```bash
cd legacy/adapters/unifi-gateway
# deploy to gateway, then:
bash install.sh
```

See [Mac LAN Client](Mac-LAN-Client), [UniFi Gateway](UniFi-Gateway), [Configuration](Configuration).
