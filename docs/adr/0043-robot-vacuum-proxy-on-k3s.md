# ADR 0043: Local control of the robot vacuum through a proxy on k3s

- Status: Accepted (2026-12-31)
- Date: 2026-12-31
- Deployment status: all three steps live since 2026-12-31
  ([`k3s-apps#350`](https://github.com/KandlerLi/k3s-apps/pull/350),
  [`k3s-apps#355`](https://github.com/KandlerLi/k3s-apps/pull/355),
  [`k3s-apps#357`](https://github.com/KandlerLi/k3s-apps/pull/357),
  [`k3s-apps#358`](https://github.com/KandlerLi/k3s-apps/pull/358); the page:
  [`k3s-apps#362`](https://github.com/KandlerLi/k3s-apps/pull/362),
  [`k3s-apps#364`](https://github.com/KandlerLi/k3s-apps/pull/364), rooms and settings:
  [`k3s-apps#366`](https://github.com/KandlerLi/k3s-apps/pull/366)), with the two
  amendments below.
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
  (Corrected the same day: this does not hold for the first connection after
  a restart, see the certificate amendment.)
- The push channel uses the framing that
  [`cavefire/cn360-proxy`](https://github.com/cavefire/cn360-proxy)
  implements for the S9, with the same product ID.

From that project's code: the key comes with the robot's registration on
the API and changes with every robot restart (both seen on the S7).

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
- Two manual FRITZ!Box settings: a fixed IP for the robot, and the static
  route from the address amendment.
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

Seen after step 1: when the proxy was replaced during a homeserver reboot, the
robot came back by itself but did not register through the new proxy, which so
had no key until the robot was restarted. Since step 2 the key and the push
servers are kept on a small volume, so replacing the Pod doesn't require
restarting the robot.

**Result of step 2:** the robot opens its push channel at the proxy and obeyed
start, stop and dock from the vendor app. The lookup answer lists servers on
port 443 and others; the proxy uses only those on 443. Commands decrypt to JSON
with an `infoType`:

| Meaning | `infoType` | `data` | Sent as |
| --- | --- | --- | --- |
| Clean the whole home | `21005` | `mode: smartClean`, `globalCleanTimes: 1` | JSON as text |
| Pause, continue | `21017` | `cmd: pause` or `cmd: continue` | JSON as text |
| Return to dock | `21012` | `cmd: start` | JSON as text |
| Clean single rooms | `26100` | `cmd: start`, `cleanid` (serial number, dash, time), `mapId: 0`, empty `mapUrl` | object |
| Suction power | `21022` | `cmd: quiet`, `auto`, `strong` or `max` | JSON as text |
| Volume | `21024` | `cmd: setVolume`, `value` 0 to 10 | JSON as text |
| Find the robot | `21020` | `ctrlCode: 3010` | JSON as text |
| State, not a command | `21006` | `mode: sweep`, `pause`, `backcharge`, `charge` or `fullcharge` | JSON as text |
| The app's map polling | `21011` | position and user ID | JSON as text |

(Corrected the same day: the first version read `21006` as start and dock and
`21012` as stop, from the order of the log lines.) All but the last two rows are
proven by our own commands. The `cleanid` of `26100` is the one in the robot's current
map, from its previous cleaning; the robot refuses a new one (code `-3`).
Each command also carries the robot's serial number, a task ID and a user session
ID.

**Result of the command test for step 3:** a single dock command, triggered by a
signal inside the Pod, sent the paused robot to its dock. It acknowledged the
command after 65 ms.

- The robot doesn't check the session: the task ID and the session ID were made up.
- **An acknowledgement doesn't mean the command is carried out.** The robot also
  acknowledged a wrong code, and the right code with `data` as an object instead of
  text, and did nothing.
- The cloud's sequence numbers follow the clock, 2^21 per millisecond (measured in a
  capture). The proxy computes its own the same way, so it needs no command from the
  vendor app first.
- What counts is the robot's reply, which it sends to the cloud's API: no code or `0`
  if it does the command, an error code if it refuses.

**The page (step 3):** `robot-proxy` serves it itself, on a container port that only
Traefik reaches. The addon answers every request there; none is forwarded. A command
needs the browser's `Sec-Fetch-Site: same-origin`, so another website can't make a
signed-in browser send one. The page shows the state the robot reports to the cloud,
and its refusals, because an acknowledgement proves nothing.

**Result of step 3:** start, pause, continue and return to dock work from the page,
without the vendor app. The robot acknowledged within 10 to 40 ms and reported the
new state one to four seconds later. Start cleaned the whole home; single rooms
followed on 2027-01-01.

**Single rooms (2027-01-01):** the command `26100` names no rooms. The robot then asks
the cloud for them (`/clean/record/getAreaSetting`), and for one minute after our own
command the proxy puts the page's rooms into that answer. The robot asked within a
second and started cleaning three seconds later. Cleanings started in the vendor app
keep the cloud's answer. The rooms come from the robot's map report (`20002`), which it
sends after the query that the vendor app makes when it opens. That map is a floor plan,
so the proxy keeps it in memory only and out of the log.

**Walls, and no trail query (2027-01-01):** the same report holds the walls as a grid of
5 cm cells in one LZ4 block (`0` wall, `127` outside), which the page draws since
[`k3s-apps#367`](https://github.com/KandlerLi/k3s-apps/pull/367). That change also asked
the robot for its trail (`21011`) every few seconds. **The robot then dropped off five
times in four minutes** while the page was open, each time registering again with a new
key, as after a restart.
[`k3s-apps#368`](https://github.com/KandlerLi/k3s-apps/pull/368) removed the query, and
the drops stopped. The vendor app sends the same query with its own 32-character user ID;
ours was `"0"`. Whether that is the reason is not known. A new kind of query is therefore
first tried once on its own, never straight in the page's polling.

## Amendment 2026-12-31: a public-looking address for the robot

- Status: Accepted
- Deployment status: live since 2026-12-31
  ([`home-infra#230`](https://github.com/KandlerLi/home-infra/pull/230), DNS in
  [`k3s-apps#355`](https://github.com/KandlerLi/k3s-apps/pull/355))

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

**Proven the same day:** the restarted robot connects to the reserved address.

**Known problem, cause unknown:** from a laptop on the 5 GHz WLAN connections to
`203.0.113.10` hang. The answer to the first packet arrives, but nothing the
laptop sends after it reaches Traefik. The robot is not affected.

**Tried and removed:** requests pass the FRITZ!Box, but the homeserver answers
LAN clients directly. Sending the answers back through the FRITZ!Box too
([`home-infra#232`](https://github.com/KandlerLi/home-infra/pull/232)) did not
help the laptop, and the restarted robot stayed offline. It registered four
seconds after this was switched off. So the answers must keep going directly.

## Amendment 2026-12-31: a publicly trusted certificate for the robot

- Status: Accepted
- Deployment status: live since 2026-12-31
  ([`k3s-apps#355`](https://github.com/KandlerLi/k3s-apps/pull/355))

With the address solved, the restarted robot refused the proxy's own
certificate (`unknown ca`) about once a second and stayed offline. Calls just
before the restart had still been accepted. The earlier test missed this
because the first connection after its restart went straight to the vendor.

- **TLS for the robot ends at Traefik**, not at the proxy. Traefik passes the
  decrypted requests on to the proxy inside the cluster.
- **Certificate:** Traefik's default certificate is now the Let's Encrypt one
  for `jkandler.de`, since none can match the vendor's names. The robot
  trusts it and does not check the name.
- **Unchanged:** the vendor app's TLS is still passed on without decrypting.

**Exposure:** anyone who connects to port 443 with an unknown name or none now
sees the `jkandler.de` certificate instead of a self-signed one. The response
stays 404.

**Result of step 1:** after a restart the robot registered through the proxy,
the key arrived, and every logged call was answered with 200. Start, stop and
return to dock worked from the vendor app on the WLAN. The proxy does not log
the app's traffic, so whether the app itself went through it is not shown.

**New dependency:** if the robot stops trusting Let's Encrypt's chain or
starts checking the name, it stays offline after its next restart until the
DNS entries are removed.
