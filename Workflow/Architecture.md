# Architecture

## Diagram (Mermaid)

```mermaid
flowchart LR
    U[User/Clients] -->|HTTPS| AGW

    subgraph VNET[Customer Virtual Network]
        subgraph AGW_SUBNET[Application Gateway Subnet]
            AGW["Application Gateway<br/>Public Frontend"]
        end

        DNS["Private DNS Zone<br/>Linked to VNet"]

        subgraph ACAE_SUBNET[Container Apps Subnet]
            subgraph ACAE[Container Apps Environment]
                direction TB
                INGRESS["Environment ingress / routing"]
                APP["Backend App<br/>Internal ingress"]
            end
        end
    end

    DNS -. resolves backend FQDN for .-> AGW
    AGW -->|Forwards request privately| INGRESS
    INGRESS -->|Routes to hosted app| APP
```

## Design notes

- Application Gateway backend targets the **Container App FQDN** and relies on **Private DNS** to resolve it to the environment **static IP**.
- The Container App is **internal-only** (no public ingress).
- With a custom domain, configure **host header** behavior to avoid redirect/hostname mismatches.

## Security notes

- Prefer **WAF v2** for internet-facing deployments.
- Use TLS termination on the gateway; consider end-to-end TLS if required.
- Apply NSGs/UDRs carefully; validate connectivity and health probes.
