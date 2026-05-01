# Azure Virtual WAN Routing Intent default-route proof

This repo documents a live Azure lab proving that a Site-to-Site VPN branch can learn `0.0.0.0/0` from an Azure Virtual WAN hub with Routing Intent enabled, and that branch Internet traffic can egress through the Azure Firewall public IP in the secured vWAN hub.

## Architecture

```mermaid
flowchart TD
    client["Branch client VM\n10.251.1.4"]
    branchvnet["Simulated branch VNet\n10.251.0.0/16"]
    branchgw["Branch VPN gateway\nBGP ASN 65010"]
    tunnel["S2S IPsec + BGP"]
    vwangw["vWAN VPN gateway\nBGP ASN 65515"]
    hub["Virtual WAN hub\n10.250.0.0/23"]
    ri["Routing Intent\nInternet -> Azure Firewall"]
    fw["Azure Firewall\nPIP 20.91.206.19"]
    internet["Internet"]

    client --> branchvnet --> branchgw --> tunnel --> vwangw --> hub --> ri --> fw --> internet
```

## Result

**Result:** `Propagate default route` / `Enable internet security` on the vWAN S2S VPN connection was sufficient for the branch to learn `0.0.0.0/0` and egress through Azure Firewall.

No Route Maps were configured in this baseline test.

| Evidence point | Observed result |
|---|---|
| Route Maps on hub | `0` |
| vWAN connection setting | `enableInternetSecurity: true` |
| vWAN connection effective route | `0.0.0.0/0 -> Azure Firewall` |
| Branch VPN gateway learned route | `0.0.0.0/0` from `10.250.0.12`, origin `EBgp`, AS path `65515` |
| Branch VM NIC effective route | Active `0.0.0.0/0` from `VirtualNetworkGateway` |
| Azure Firewall public IP | `20.91.206.19` |
| Branch VM observed public IP | `20.91.206.19` |

## Lab configuration

- Virtual WAN hub with Routing Intent enabled for Internet traffic.
- Azure Firewall deployed in the secured virtual hub.
- S2S VPN connection from a simulated Azure branch VNet to the vWAN VPN gateway.
- BGP enabled on both VPN gateways.
- vWAN VPN connection had `Enable internet security` set to `true`.
- No outbound Route Map, inbound Route Map, or custom route-table propagation was configured manually.

The portal setting usually shown as **Propagate default route** maps to the connection/API property commonly surfaced as `enableInternetSecurity`. In this lab, that setting was enabled on the vWAN VPN connection.

## Proof

### 1. No Route Maps

```text
RouteMapCount=0
```

### 2. vWAN connection effective route points default to Azure Firewall

```text
0.0.0.0/0    Azure Firewall    afw-riiot-se-01    defaultRouteTable
```

This shows the vWAN side had a default route whose next hop was the secured hub Azure Firewall.

### 3. Branch VPN gateway learned `0.0.0.0/0` over BGP

```text
0.0.0.0/0       10.250.0.12     EBgp      10.250.0.12     65515
10.250.0.0/23                   Network   10.251.0.30
10.250.0.0/23   10.250.0.12     EBgp      10.250.0.12     65515
10.250.0.12/32                  Network   10.251.0.30
10.251.0.0/16                   Network   10.251.0.30
```

The important line is:

```text
0.0.0.0/0    next hop 10.250.0.12    origin EBgp    AS path 65515
```

That is the branch VPN gateway learning the default route from the vWAN VPN gateway.

### 4. Branch VM effective routes include active `0.0.0.0/0`

```text
Default                 Active   10.251.0.0/16   VnetLocal
VirtualNetworkGateway   Active   0.0.0.0/0       VirtualNetworkGateway   135.116.243.168
VirtualNetworkGateway   Active   10.250.0.0/23   VirtualNetworkGateway   135.116.243.168
VirtualNetworkGateway   Active   10.250.0.12/32  VirtualNetworkGateway   135.116.243.168
```

The important line is:

```text
VirtualNetworkGateway   Active   0.0.0.0/0   VirtualNetworkGateway
```

That proves the branch client subnet received an effective default route via the branch VPN gateway.

### 5. Branch client egressed as the Azure Firewall public IP

From the branch client VM:

```text
URL=https://api.ipify.org
20.91.206.19

URL=https://ifconfig.me
20.91.206.19

URL=http://ifconfig.me/ip
20.91.206.19
```

The Azure Firewall public IP in the same lab was:

```text
20.91.206.19
```

The branch client observed the same public IP, proving Internet egress went through the Azure Firewall in the vWAN secured hub.

## Routing Intent auto-population note

With Routing Intent enabled, Azure owns the connection routing configuration. When an explicit associated/propagated route table was supplied during connection creation, Azure rejected it with:

```text
ConnectionRoutingConfigConflictsWithRoutingIntent
Leave Routing configuration empty to auto-populate.
```

Leaving the routing configuration empty resulted in Azure auto-populating the connection with:

```text
associatedRouteTable: defaultRouteTable
propagatedRouteTables: noneRouteTable
labels: none
```

That auto-population is separate from the **Propagate default route** checkbox. The checkbox controls whether the connection is eligible to learn the default route; the auto-populated route-table settings are Routing Intent's managed connection-routing state.

## Route Maps note

This proof intentionally does not use Route Maps.

Microsoft's Route Maps documentation includes this limitation:

> Route-Maps only supports route summarization. Do not use Route-Maps to create more specific routes.

Reference: [About Route-maps for virtual hubs - Considerations and limitations](https://learn.microsoft.com/azure/virtual-wan/route-maps-about#considerations-and-limitations)

For selective public-prefix breakout, a more supportable pattern is to put the specific public prefix on the branch CPE routing policy toward the IPsec tunnel, rather than trying to manufacture a more-specific public route from vWAN's default route using Route Maps.

## Cost and cleanup

The lab uses billable Azure resources, including Azure Firewall, Virtual WAN routing infrastructure, VPN gateways, public IPs, and a Linux VM. Delete the resource group when finished:

```bash
az group delete --name rg-vwan-route-intent-internet-outbound-test --yes
```

Raw Azure resource IDs and subscription IDs are intentionally omitted from this public write-up.
