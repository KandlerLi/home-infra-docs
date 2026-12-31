# ADR 0043: Local control of the robot vacuum through a proxy on k3s

- Status: Accepted (2026-12-31)
- Date: 2026-12-31
- Deployment status: proxy and routes live since 2026-12-31
  ([`k3s-apps#350`](https://github.com/KandlerLi/k3s-apps/pull/350)), but unused:
  the DNS redirect was reverted the same day, see the amendment below
- Touches: public boundary (TCP routes on 443 without forward-auth)

## Context

The robot vacuum (360 S7) opens no port of its own. It takes commands only
from the vendor's cloud, and control is often slow. The goal is to send
commands from the home network, without modifying the robot.

Measured on 2026-12-31:

- The robot calls an HTTPS API (`q.smart.360.cn`) and asks
  `mdm.openapi.360.cn` for a push server. It then holds one connection to
  that server on port 443. That channel is not TLS; its commands are
  encrypted with a key.
- The robot accepts a certificate that is not the vendor's. After a
  restart, four different API calls went through a test proxy without errors.
- The push channel uses the framing that
  [`cavefire/cn360-proxy`](https://github.com/cavefire/cn360-proxy)
  implements for the S9, with the same product ID.

From that project's code, not yet seen on the S7: the key comes with the
robot's registration on the API and changes with every robot restart.

## Options

- **`cn360-proxy` as it is**: expects the robot's traffic redirected by
  iptables. The FRITZ!Box can't route by source device, and the proxy
  leaves its web UI and control port open to the LAN.
- **Root on the robot**: no public method for this model.
- **A small proxy of our own on k3s, reached by DNS**: chosen.

## Decision

```mermaid
flowchart LR
  R[Robot] -->|443| T[Traefik]
  A[Vendor app on the LAN] -->|443| T
  B[Browser] -->|robot.jkandler.de, Authelia| T
  T -->|robot: API and push| P[robot-proxy]
  T -->|app: untouched TLS| P
  T -->|control page| P
  P --> C[Vendor cloud]
```

- **Redirect:** Blocky's `customDNS` maps `q.smart.360.cn` and
  `mdm.openapi.360.cn` to `192.168.178.100`, with a short TTL.
- **Entry:** Traefik's existing port 443, so no new forwarded port. TCP
  routes match on client IP and server name:

  | Client | Traffic | Goes to |
  | --- | --- | --- |
  | Robot's IP | TLS for the two names | proxy, which terminates TLS |
  | Robot's IP | anything on 443 that is not TLS | proxy, push channel |
  | Rest of the LAN | TLS for the two names | proxy, passed on without decrypting |
  | Internet | either | no route |

  The robot's routes were checked locally with the deployed Traefik
  version: both channels reach the backend, other clients don't, and
  normal HTTPS routes are unaffected.
- **Proxy:** the official `mitmproxy` image plus one addon file from a
  ConfigMap, so there is no image to build. The addon keeps the key from
  the registration, answers the push-server lookup with
  `192.168.178.100`, relays the push channel in both directions and adds
  local commands to it.
- **Own code:** the addon is written from the protocol, not copied:
  `cn360-proxy` is GPLv3.
- **Resolver:** the Pod uses public DNS directly. Through Blocky it would
  resolve the vendor's names to itself.
- **Control:** a page on `robot.jkandler.de` (start, stop, return to dock,
  status) behind forward-auth, with its own Authelia group `robot`
  ([ADR 0042](0042-per-app-access-groups-in-authelia.md)). No other control port.
- **Network policy:** ingress only from Traefik; egress only public DNS
  and public port 443.

## Threat review

| Threat | Bound |
| --- | --- |
| The TCP routes skip Authelia | They match only LAN client IPs. `externalTrafficPolicy: Local` keeps the real client IP. |
| A LAN device takes the robot's IP | It reaches the robot's cloud session, not other services. Accepted. |
| Someone else sends commands | Only the page can, behind Authelia; the Pod accepts traffic only from Traefik. |
| The key or the robot's identifiers leak | Never logged, never in Git; the key is replaced at the robot's next restart. |
| The proxy is abused to reach other hosts | Upstreams are fixed to the two names and the push servers the vendor returns. |

## Consequences

- The cloud stays necessary: registration, maps and the vendor app still
  use it. Only the commands become local.
- While the proxy is down, the robot is offline for the app too.
  Rollback is removing the two `customDNS` entries.
- **The FRITZ!Box sometimes answers from its fallback DNS** instead of
  Blocky. If that hits the registration, the proxy has no key and local
  commands fail until the robot registers again. The page shows this
  state. The fallback itself stays on, as decided on 2026-11-29.
- Two manual FRITZ!Box settings: a fixed IP for the robot, and exceptions
  for both names in the DNS rebind protection.
- A vendor firmware update could start checking certificates and end this.

## Rollout

Each step is its own PR, and a failed step ends the project at the cost of
that step only.

1. **Pass through and observe.** Proxy, routes and DNS entries; nothing is
   changed on the way, and the push channel still bypasses the proxy.
   Proves that the registration delivers the key and that the vendor app
   still works on the LAN.
2. **Take over the push channel.** Proves that the robot follows the
   changed push-server answer and still obeys the app, and shows which
   message codes the app uses for start, stop and dock.
3. **Local commands and the page.** Proves that the robot accepts a command
   that did not come from the cloud, and measures how fast it reacts.

Open until step 1: whether the robot registers again without a restart. If
it does not, the key moves from an `emptyDir` to a small volume, so that
replacing the Pod doesn't require restarting the robot.

## Amendment 2026-12-31: a public-looking address for the robot

- Status: Proposed
- Deployment status: not deployed

Step 1 failed in its first form
([`k3s-apps#351`](https://github.com/KandlerLi/k3s-apps/pull/351), reverted in
[`k3s-apps#352`](https://github.com/KandlerLi/k3s-apps/pull/352)). With both names
on `192.168.178.100`, the restarted robot looked up `q.smart.360.cn` every
second for over two minutes and never opened a TCP connection. Once the
lookup returned the vendor's address again, it came online without another
restart. After such a start it did accept a LAN address for later calls. So
at startup it waits for an address that is not private.

- **Address:** Blocky maps both names to `203.0.113.10`, from a block that
  RFC 5737 reserves for documentation. Nobody on the internet owns it.
- **Route:** a static route in the FRITZ!Box sends `203.0.113.0/24` to the
  homeserver, `192.168.178.100`. It is set by hand.
- **Forward:** `home-infra`'s `k3s_ingress_forward` sends TCP 443 for that
  address on to Traefik, like the homeserver's own 443. Everything else to
  it is dropped.
- **Unchanged:** Traefik's routes, the proxy and the client IPs they match.
- **No longer needed:** the exceptions in the DNS rebind protection, since
  the answer is not a private address.

**Exposure:** nothing new is reachable from the internet, where the address
is not routed. LAN clients reach the same Traefik under one more address.

**Not proven:** that the robot accepts a reserved address. If it doesn't,
the remaining way by DNS is an address that really exists on the internet,
which would need a new decision.
