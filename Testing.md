# Testing and troubleshooting

## End-to-end test checklist

### 1) DNS resolution inside the VNet

From a client (**VM** or other resources **terminal**) inside the **VNet**:

1. >*`nslookup <container-app-fqdn>`*
2. Expect: the result maps to the **ACAE static IP**

If it fails:

- Verify Private DNS zone name equals ACAE default domain
- Verify A records `*` and `@` point to ACAE static IP
- Verify the VNet link is created and targets the correct VNet

### 2) Application Gateway backend health

1. In Application Gateway, check **Backend health**.
2. Expect: **Healthy**.

If unhealthy:

- Probe path is incorrect (use `/` or your health endpoint)
- Host header is incorrect (see custom domain note below)
- NSG rules or UDRs block traffic between App Gateway subnet and ACAE

### 3) Public access through Application Gateway

1. Browse to the listener endpoint:
   - Scenario A: *`app-gateway-ip`*
   - Scenario B: *`https://<custom-domain>/`*
2. Expect: application responds.

## Common issues and fixes

### Issue: 502/503 from Application Gateway

**Likely causes**

- Private DNS not resolving backend FQDN
- Health probe fails (path/host/protocol mismatch)
- Backend expects HTTPS but settings use HTTP (or vice versa)

**Fixes**

- Re-check Private DNS configuration and VNet link
- Align probe and backend settings to your app ingress

### Issue: HTTP 403 during auth redirects or middleware forwarding

**Symptoms**

- Base page loads, but login/auth or redirect flows fail with 403

**Cause**

- Application Gateway routes using the Container App default domain, and the app redirects to that default domain, causing hostname mismatch.

**Fix options**

1. Bind the **custom domain on the Container App** as well.
2. In Application Gateway backend settings, **override the host name** to your custom domain.

### Issue: ACAE provisioning failures or internal connectivity issues

**Likely causes**

- Subnet sizing constraints
- NSG or route table restrictions
- Missing DNS records / VNet link

**Fixes**

- Review subnet requirements and ensure dedicated subnets
- Temporarily relax NSG/UDR during provisioning then harden after validation
- Verify Private DNS zone and records

## What to capture for support / escalation

- ACAE: default domain, static IP, networking configuration
- Container App: ingress settings, FQDN, revision status
- Private DNS zone: name, A records, VNet link
- Application Gateway: backend pool, backend settings, probe, backend health status
- Any NSG / route table configuration applied to relevant subnets
