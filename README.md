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

## Addendum: observed Route Map lab test for a public `/32`

This addendum records an observed lab result only. It is **not** a recommendation to use Route Maps this way, because the Microsoft documentation quoted above says not to use Route Maps to create more-specific routes.

### Test intent

The follow-up test checked whether an outbound Route Map on the vWAN S2S VPN connection could transform the RI-generated default route advertisement into a narrow public route advertisement for one endpoint.

The test prefix was:

```text
34.160.111.145/32
```

This was the resolved IPv4 address used for a controlled `ifconfig.me` test request.

### Route Map rule used in the lab

The Route Map was attached as the **outbound** Route Map on the vWAN VPN connection to the branch.

Rule logic:

```text
Match:  routePrefix Equals 0.0.0.0/0
Action: Replace routePrefix with 34.160.111.145/32
Next:   Terminate
```

The accepted rule shape was:

```text
name: ReplaceDefaultWithPublic32
matchCriteria:
  - matchCondition: Equals
    routePrefix:
      - 0.0.0.0/0
actions:
  - type: Replace
    parameters:
      - routePrefix:
          - 34.160.111.145/32
nextStepIfMatched: Terminate
```

### Branch BGP result

After the outbound Route Map was attached, the branch VPN gateway learned the narrow public route over BGP:

```text
34.160.111.145/32    10.250.0.12    EBgp    10.250.0.12    65515
```

The original `0.0.0.0/0` was no longer present in the branch learned routes during this Route Map test. That is consistent with the rule replacing the default route advertisement with the `/32`.

### Branch client effective-route result

The branch client NIC effective routes showed the `/32` as an active VPN gateway route:

```text
VirtualNetworkGateway   Active   34.160.111.145/32   VirtualNetworkGateway   135.116.243.168
```

For a clean traffic test, a temporary subnet UDR was added:

```text
0.0.0.0/0 -> None
```

That blackholed generic Internet access while leaving the more-specific `/32` route active. With both routes present, effective routes showed:

```text
User                    Active   0.0.0.0/0           None
VirtualNetworkGateway   Active   34.160.111.145/32   VirtualNetworkGateway   135.116.243.168
```

### Branch client traffic result

The client request was forced to the tested `/32` with `curl --resolve`:

```bash
curl -4 --resolve ifconfig.me:443:34.160.111.145 https://ifconfig.me/ip
```

Result:

```text
20.91.206.19
```

That matched the Azure Firewall public IP, so the specific `/32` traffic did use the vWAN/Azure Firewall path.

The generic Internet test was blocked by the temporary `0.0.0.0/0 -> None` UDR:

```text
generic internet should be blocked by UDR 0/0 None:
```

No public IP was returned for the generic test, confirming the `/32` route was the path being exercised.

### Post-test cleanup

After the observation, the temporary UDR was removed, the outbound Route Map was detached and deleted, and the lab returned to the supported baseline behavior:

```text
outboundRouteMap: null
0.0.0.0/0    10.250.0.12    EBgp    10.250.0.12    65515
```

### Practical recommendation

Even though the lab showed the Route Map technique can work technically, the safer and more supportable design is to use branch/on-premises routing controls:

- Keep RI + `Propagate default route` / `Enable internet security` for full branch forced tunneling.
- For selective public-prefix breakout, configure the specific public prefix on the branch CPE or on-premises routing policy toward the IPsec tunnel.
- Avoid depending on Route Maps to manufacture more-specific public routes from the RI default route, because that conflicts with the documented Route Maps limitation.
