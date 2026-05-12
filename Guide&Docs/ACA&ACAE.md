# Create the Container Apps environment and container app (Azure Portal)

## Goal

Create an **internal** Azure Container Apps Environment (ACAE) integrated to a **user-specified VNet**, then deploy a **private/internal** Container App.

## Step 1 — Create (or select) the virtual network

1. In the Azure Portal, search for **Virtual networks**.
2. Choose one:
   - Select an existing VNet approved for this workload, or
   - Create a new VNet.
3. Ensure the VNet has (or will have) the required subnets:
   - **Application Gateway subnet** (dedicated)
   - **ACAE subnet(s)** as required

> [!TIP]
> Keep subnets dedicated and plan address space so you can grow (scale out) later.

## Step 3 — Create an internal Container Apps environment (ACAE) and Deploy a private/internal (ACA)

1. In the Azure Portal, search for **Azure Container Apps**.
2. Select **Create** > **Container App**.
3. Basics:
   - Subscription / Resource group
   - Container App name
   - Select the **Deployment source**
  
   **Container Apps environment:** Select region & *existing ACAE* or *create a new environment.*
![Basisc tab screenshot](/Workflow/Images/CA-Basics.png)

   **Create an internal Container Apps environment (ACAE)**

   > *Note: creating **ACAE** on Azure portal is as part of creating azure **ACA***

   1. Basics:
      - Environment name
      - Zone redundancy
   2. Networking:
      - Choose **Use your own virtual network**
      - Select the VNet and the environment subnet(s)
      - Choose **Internal** for **Virtual IP** (no public ingress)
   3. Select Create.
![Container App Environment config screenshot](/Workflow/Images/ACAE-CFig.png)

4. Container:
   - Choose an image (Use quickstart image: hello-world or your app image)
5. Ingress:
   - Enable ingress
   - Set ingress to **Limited to VNet**
   - Set target port (for example 80/443 depending on your app)
6. Review + Create.

## Step 4 — Capture outputs you will need later

From the **Container Apps Environment (ACAE)** blade, note:

- **Default domain** (used as the Private DNS zone name)
- **Static IP** (used for Private DNS A records)

From the **Container App** blade, note:

- The app **FQDN** (you will use it as an Application Gateway backend target)

> [!NOTE]
> Private DNS configuration will map the environment default domain to the environment static IP, allowing the app FQDNs under that domain to resolve privately.

## Step 5 — Validate internal access (optional but recommended)

1. From a client inside the VNet (VM, Bastion session, or internal container), attempt:
   - DNS lookup for the app FQDN
   - HTTP(S) request to the app FQDN
2. If DNS resolution fails, proceed to **DNSZone.md** and complete Private DNS setup first.
