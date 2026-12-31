# Home Infrastructure — Architecture at a Glance

- **C4 type:** Deployment overview: containers placed on their nodes, grouped
  by purpose
- **Scope:** Home Infrastructure software system, production
- **Status:** Current as of 2026-12-08

A single-page overview for readers new to the setup. It omits detail on
purpose; the [C4 views](../README.md) and
[`current-state.md`](../../current-state.md) have it.

```mermaid
flowchart LR
    users["Users and their devices<br/>[Person]<br/>Browsers, phone apps, sync clients, mail clients, game clients"]
    julian["Julian<br/>[Person]<br/>Sole operator; every change is a PR"]

    subgraph edge["Home network edge"]
        fritz["FRITZ!Box<br/>[Deployment Node: router]<br/>NAT, port forwards, WireGuard admin VPN"]
    end

    subgraph homeserver["homeserver<br/>[Deployment Node: Debian 13, i7-2600, 32 GiB]"]
        dnat["DNAT relay<br/>[Infrastructure Node: iptables]<br/>Only way into the cluster network"]
        hostsvc["Host services<br/>[Container: Docker + systemd]<br/>Metrics/log agents, NFS server, restic, ntfy-relay"]
        disks[("black-hdd: live data<br/>red-hdd: backups<br/>[Data store: ext4 on LUKS, over NFS]")]

        subgraph vms["k3s cluster: three libvirt VMs on a private network"]
            subgraph node1["k3s-node-1: control plane and apps"]
                traefik["Traefik<br/>[Container]<br/>TLS, routing, rate limits"]
                authelia["Authelia<br/>[Container]<br/>SSO: forward-auth, OIDC, MFA"]
                apps["Personal apps<br/>[Containers]<br/>Nextcloud + Euro-Office, Paperless,<br/>Vaultwarden, Vikunja, tickbook"]
                mail["Mail<br/>[Containers]<br/>Stalwart, Bulwark webmail"]
                platform["Platform<br/>[Containers]<br/>Argo CD, External Secrets, Blocky DNS,<br/>Prometheus, Loki, Grafana, Alertmanager"]
                claude["Claude Code<br/>[Container]<br/>Remote Control on a vault copy, outbound only"]
            end
            node2["k3s-node-2<br/>[Deployment Node]<br/>Ephemeral GitHub Actions runner Pods"]
            node3["k3s-node-3<br/>[Deployment Node]<br/>Minecraft server"]
        end
    end

    subgraph aws["AWS [External Software System]"]
        r53["Route 53 + DynDNS<br/>Public DNS"]
        sm["Secrets Manager<br/>Every secret"]
        ses["SES<br/>Outbound mail relay"]
        website["S3 + CloudFront<br/>www.jkandler.de"]
        awsops["S3 state, IAM/OIDC,<br/>health check, budget"]
    end

    github["GitHub<br/>[External Software System]<br/>Repositories, Actions, GHCR images"]
    le["Let's Encrypt<br/>[External Software System]<br/>TLS certificates"]

    users -->|"Resolve hostnames"| r53
    users -->|"HTTPS, SMTP/IMAP, Minecraft"| fritz
    julian -->|"Admin access over VPN"| fritz
    julian -->|"Pushes and merges PRs"| github
    fritz -->|"Port forwards"| dnat
    fritz -->|"Reports public IP"| r53
    dnat -->|"80/443"| traefik
    dnat -->|"25/465/993"| mail
    dnat -->|"25565, 19132"| node3
    traefik -->|"Checks login"| authelia
    traefik -->|"Routes"| apps & mail & platform
    apps -->|"NFS volumes, backups"| disks
    hostsvc --- disks
    platform -->|"Scrapes, collects logs"| hostsvc
    platform -->|"Syncs manifests (GitOps)"| github
    platform -->|"Reads secrets"| sm
    mail -->|"Relays outbound mail"| ses
    traefik -->|"ACME DNS-01"| le
    node2 -->|"Picks up CI jobs"| github
    github -->|"OIDC: Terraform plan/apply"| awsops
    users -->|"Static website"| website

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef external fill:#666,color:#fff,stroke:#333
    classDef container fill:#438dd5,color:#fff,stroke:#0b4884
    classDef datastore fill:#2e8b57,color:#fff,stroke:#1d5c3a
    classDef node fill:#f5e6c8,color:#000,stroke:#8a6d3b
    class users,julian person
    class github,le,r53,sm,ses,website,awsops external
    class traefik,authelia,apps,mail,platform,claude,hostsvc container
    class disks datastore
    class fritz,dnat,node2,node3 node
```

## Key ideas

| Idea | How it works | More |
| --- | --- | --- |
| One small server, isolated cluster | All apps run in k3s on three VMs on one Debian host. Nothing on the LAN can reach the VM network; traffic enters only through the host's DNAT relay. | [Deployment](deployment.md), [networking](../../networking.md) |
| One front door, one login | Traefik terminates TLS for every public hostname. Authelia checks the login (MFA) before most apps and is the OIDC provider for the rest. | [`current-state.md`](../../current-state.md#public-hostnames) |
| Everything as code | Ansible configures the host and VMs, Terraform the AWS and GitHub side, Argo CD syncs every app from Git. Nothing is applied by hand in the cluster. | [Automation](component-home-infra.md), [repositories](../../repositories.md) |
| No secrets in Git | Secrets live in AWS Secrets Manager; External Secrets turns them into Kubernetes Secrets. CI reaches AWS through short-lived GitHub OIDC roles. | [Security and secrets](../../security-and-secrets.md), [repo-infra](repo-infra.md) |
| Data on disks, backups on another disk | Live data on `black-hdd`, nightly backups on `red-hdd`, with freshness alerts and a restore check. There is no off-site copy yet. | [Storage](../../storage.md) |
| Data disks encrypted | Both HDDs are encrypted and open at boot only while the Raspberry Pi in the home network answers. A passphrase per disk is the way in without it. | [Encrypted HDDs](../../runbooks/encrypted-hdds.md) |
| Watched from inside and outside | Prometheus, Loki and Alertmanager alert by push notification and mail; an AWS health check alerts when the server is unreachable from the internet. | [Operations](../../operations.md) |

## Legend

- Dark blue: person
- Medium blue: C4 container, or a group of containers
- Green: data store
- Beige: deployment or infrastructure node
- Grey: external software system
- Boxes around nodes: where they run (host, VM, network)
- Arrow label: intent of the directed relationship, or the forwarded ports
