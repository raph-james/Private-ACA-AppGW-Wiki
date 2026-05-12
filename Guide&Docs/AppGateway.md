# Create and configure Application Gateway (Portal-first)

## Goal

Deploy **Azure Application Gateway** (Standard v2 or WAF v2) with a **public frontend** that routes to a **private Container App** using the app’s **FQDN**.

1. In the Azure Portal, search for **Application Gateways**.
2. Select **Create**.

## Step 1 — Basics

1. Subscription / Resource group
2. Name
3. Region
4. **Tier**: choose **Standard v2** or **WAF v2**
5. Configure the virtual network:
   - Select the VNet
   - Select the **dedicated Application Gateway subnet**
6. Click **Next: FrontEnds >**
![Basisc tab screenshot](/Workflow/Images/GW-Basic.png)

## Step 2 — Frontend

1. Create or select a **Public IP address**
2. Review + Create.
3. Click **Next: Backends >**

> [!IMPORTANT]
> For internet-facing scenarios, **WAF v2** is recommended to provide additional protections.

## Step 3 — Backends

1. Click **Add a backend pool**
2. Name the backend pool (for example `bp-aca`).
3. Add backend targets:
   - Target type: **FQDN**
   - FQDN: your **Container App FQDN**
4. **Add**.
5. Click **Next: Configuration >**

> [!NOTE]
> The Application Gateway must resolve this FQDN privately via the **Private DNS zone** configured in **DNSZone.md**.

## Step 4 — Configuration

1. Click **+ Add a routing ruleAdd**.
   - Rule name
   - Enter priority eg "1"
2. Configure Listener:
   - Name
   - Choose frontend IP: **Public**
   - Protocol:**HTTP** (lab) or **HTTPS** (recommended)
     - If HTTPS:
       - Upload/select certificate
       - Protocol: HTTP or HTTPS (match the Container App ingress)
       - Port: 80 or 443
   - Select **Backend targets:**
  ![Basisc tab screenshot](/Workflow/Images/Listner.png)

3. Configure Backend targets:
   - Target type: *Backend pool*
   - Select **Backend target**
   - Backend settings: **Add new**
     - Backend settings name
     - Backend protocol: *HTTPS*
     - Backend port: *443*
     - Backend server certificate issuer: *Public*
     - Override hostname: *Yes*
     - Override with new host name: *Pick host name from backend target*

### Using custom domain

1. Create a public DNS record for your custom domain pointing to the **Application Gateway public IP**.
2. In Application Gateway, add an **HTTPS listener** for the custom domain:
   - Bind the custom-domain certificate.
3. Create a rule mapping listener to backend pool and backend settings.

> [!IMPORTANT]
> **Hostname/redirect mismatch (HTTP 403)** may occur if the Container App redirects using its default domain while the user accessed via custom domain.
> Mitigations:
> 1) Bind the same custom domain on the Container App, and/or
> 2) In backend settings, enable **Override host name** and set it to the custom domain.

## Step 6 — Validate backend health

1. In Application Gateway, open **Backend health**.
2. Confirm the backend is **Healthy**.
3. If unhealthy:
   - Confirm Private DNS resolution from the VNet.
   - Confirm health probe host header and path.
   - Confirm NSGs/UDRs allow traffic.