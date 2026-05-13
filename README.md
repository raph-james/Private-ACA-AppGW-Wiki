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

- [Requirements](/Guide&Docs/Requirements.md)
- [Create the Container Apps Environment + Container App](/Guide&Docs/ACA&ACAE.md)
- [Create and configure the private DNS zone](/Guide&Docs/DNSZone.md)
- [Create and configure Application Gateway](/Guide&Docs/AppGateway.md)
- [Test and troubleshoot](Testing.md)
- [Architecture diagram and notes](/Workflow/Architecture.md)
- [Screenshots index](/Workflow/Images/)

## Quick start (high level)

1. Complete prerequisites in **[Requirement.md](/Guide&Docs/Requirements.md)**.
2. Deploy internal **ACAE + Container App** in **[ACA&ACAE.md](/Guide&Docs/ACA&ACAE.md)**.
3. Configure **Private DNS** so the Application Gateway VNet can resolve the app FQDN in **[DNSZone.md](/Guide&Docs/DNSZone.md)**.
4. Deploy **Application Gateway** and set backend to the app FQDN in **[AppGateway.md](/Guide&Docs/AppGateway.md)**.
5. Validate end-to-end access and handle common pitfalls in **[Testing.md](Testing.md)**.

---

## Support scope

This guide focuses on a **reference implementation**. Adapt it to your organization’s network controls (NSGs, UDRs, firewalls, certificate management) and security requirements.
