# ADR 0043: Local control of the robot vacuum through a proxy on k3s

- Status: Proposed
- Date: 2026-12-31
- Deployment status: not deployed; the TLS test ran on 2026-12-31
  ([`k3s-apps#348`](https://github.com/KandlerLi/k3s-apps/pull/348), reverted in
  [`k3s-apps#349`](https://github.com/KandlerLi/k3s-apps/pull/349))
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
