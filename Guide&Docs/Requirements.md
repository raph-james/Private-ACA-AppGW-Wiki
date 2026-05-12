# Requirements

## Permissions

You need sufficient access in the target subscription and resource group to create:

- Virtual network and subnets (or permission to use an existing VNet)
- Azure Container Apps Environment and Container Apps
- Private DNS zone and VNet link
- Application Gateway + Public IP + WAF policy (if using WAF)
- Certificates (App Gateway listener certificate; optional: app certificate for end-to-end TLS)

## Network prerequisites

### Virtual network

You will use either:

- **Existing VNet** provided by the user/team, or
- **New VNet** that you create for this solution.

### Required subnets

Create (or confirm) **dedicated subnets**:

1. **Application Gateway subnet** (must be dedicated to App Gateway)
2. **Container Apps Environment subnet(s)** as required for your environment type

> [!NOTE]
> Restrictive NSGs or UDRs can break provisioning and connectivity. Plan to validate them during testing.

## DNS prerequisites

You will create a **Private DNS zone** with the name equal to the **ACAE default domain** and create **A records** (commonly `*` and `@`) that point to the environment **static IP**. This enables private name resolution for the app FQDN from the VNet.

## Certificates and domains

### Without a custom domain

- You can terminate TLS on Application Gateway using a certificate for the **gateway DNS name** (or use HTTP for lab/testing).

### With a custom domain

- You need ownership of the public DNS zone (for example `contoso.com`).
- Create a DNS record (A/AAAA or CNAME as appropriate) that maps your custom domain to the **Application Gateway public IP**.
- Provide an SSL certificate for the custom domain to bind on the Application Gateway listener.

> [!IMPORTANT]
> If your Container App performs redirects (auth flows, middleware forwarding), you may hit **hostname/redirect mismatch (HTTP 403)** when App Gateway routes using the app’s default domain. Plan to either bind the same custom domain on the Container App or override host header on the App Gateway backend settings.

## Tools

- Azure Portal (primary)
- Azure CLI (optional for validation and automation)
- Access to a test client inside the VNet (VM, Bastion, or another internal workload) for DNS and connectivity validation
