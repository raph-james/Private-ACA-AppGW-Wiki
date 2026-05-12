# Create and configure the private DNS zone (Azure Portal)

## Goal

Create a **Private DNS zone** named after the **ACAE default domain**, add required **A records** pointing to the environment **static IP**, and link the zone to the **VNet**.

## Step 1 — Collect required values

From the **Container Apps Environment (ACAE)**, collect:

- **Default domain** (this becomes your Private DNS zone name)
- **Static IP** (this becomes the target of your A records)

## Step 2 — Create the Private DNS zone

1. In the Azure Portal, search for **Private DNS zone**.
2. Select **Create**.
3. Provide:
   - Subscription / Resource group
   - **Name**: set to the **ACAE default domain**
4. Create the zone.
![Basisc tab screenshot](/Workflow/Images/DNS%20Z-Bascis.png)

## Step 3 — Add DNS records

In the Private DNS zone, add A records that map to the **ACAE static IP**.

1. In the zone, select **Record sets** > **+ Add**.
2. Add an A record for wildcard resolution:
   - **Name**: `*`
   - **Type**: A
   - **IP address**: ACAE **static IP**
3. Add an A record for the zone apex:
   - **Name**: `@`
   - **Type**: A
   - **IP address**: ACAE **static IP**

## Step 4 — Link the Private DNS zone to the VNet

1. In the Private DNS zone, select **Virtual network links**.
2. Select **+ Add**.
3. Provide:
   - Link name (for example `link-<vnet-name>`)
   - Subscription
   - **Virtual network**: select the VNet where **Application Gateway** resides (and where the ACAE is integrated)
   - Disable auto-registration
4. Create the link.

## Step 5 — Validate DNS resolution

From a client inside the VNet:

1. >Run *`nslookup <container-app-fqdn>`*.
2. Confirm it resolves to the environment static IP.

If it does not resolve:

- Confirm the Private DNS zone name exactly matches the ACAE default domain.
- Confirm the wildcard (`*`) and apex (`@`) A records exist.
- Confirm the VNet link points to the correct VNet.
