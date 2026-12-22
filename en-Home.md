# Remnawave Subscription Gateway

The gateway sits between Nginx and the Remnawave subscription page. It forwards subscription requests unchanged, except for devices you have blocked by exact `(shortId, HWID)`: those get a valid placeholder subscription (HTTP 200) with your message instead of the real nodes.

```text
Before:  client -> Nginx -> subscription page -> Remnawave
After:   client -> Nginx -> gateway -> subscription page -> Remnawave
                              |
                              +-- blocked device: local placeholder, upstream not called
```

## What it is not

- Not device-level VPN revocation. A block takes effect when the client next refreshes its subscription. Exported credentials keep working and open tunnels are not terminated.
- HWID is reported by the client. It is a practical identifier, not cryptographic device authentication.
- Requests without an HWID pass through, unless the subscription is locked by an [access policy](en-api#access-policies).
- No billing, multi-panel routing, automatic abuse detection, UI or user sync.

## Where to go

| I want to | Page |
|---|---|
| Install it | [Quickstart](en-quickstart) |
| Wire it into Remnawave and Nginx | [Remnawave](en-integrate-remnawave), [TLS](en-integrate-tls) |
| Tune behavior | [Environment](en-configure-environment), [Outage policy](en-configure-outage-policy) |
| Block devices from my backend | [API](en-api), [Authentication](en-api-authentication) |
| Check tested versions | [Compatibility](en-compatibility) |
| Run and troubleshoot | [Health](en-operate-health), [Troubleshooting](en-operate-troubleshooting), [Upgrades](en-operate-upgrades) |
| Contribute | [Architecture](en-contribute-architecture), [Testing](en-contribute-testing) |
