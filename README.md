# Private Azure Container Apps behind Application Gateway

> [!IMPORTANT]
> This wiki describes a **Aure Portal** reference implementation to deploy a **private/internal** Azure Container App and publish it securely through **Azure Application Gateway (Standard v2 or WAF v2)**.

## What you will build

You will create:

1. **Azure Container Apps Environment (ACAE)** integrated with a **custom virtual network** and configured as **internal**.
2. A **private/internal Azure Container App** (ingress reachable only inside the VNet).
3. A **Private DNS zone** named after the **ACAE default domain** and linked to your VNet, with **A records** pointing to the environment **static IP**.
4. An **Azure Application Gateway** (Standard v2 or WAF v2) with a **public frontend**, routing to the private Container App using its **FQDN**.

## Repository / wiki structure

- [Requirements](Requirement.md)
- [Create the Container Apps Environment + Container App](ACA&ACAE.md)
- [Create and configure the private DNS zone](DNSZone.md)
- [Create and configure Application Gateway](AppGateway.md)
- [Test and troubleshoot](Testing.md)
- [Architecture diagram and notes](Subfolder3/Architecture.md)
- [Screenshots index](Subfolder3/Screenshots.md)

## Quick start (high level)

1. Complete prerequisites in **[Requirement.md](Requirement.md)**.
2. Deploy internal **ACAE + Container App** in **[ACA&ACAE.md](ACA&ACAE.md)**.
3. Configure **Private DNS** so the Application Gateway VNet can resolve the app FQDN in **[DNSZone.md](DNSZone.md)**.
4. Deploy **Application Gateway** and set backend to the app FQDN in **[AppGateway.md](AppGateway.md)**.
5. Validate end-to-end access and handle common pitfalls in **[Testing.md](Testing.md)**.

---

## Support scope

This guide focuses on a **reference implementation**. Adapt it to your organization’s network controls (NSGs, UDRs, firewalls, certificate management) and security requirements.
