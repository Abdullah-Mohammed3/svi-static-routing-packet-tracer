# Inter-VLAN Routing and Static Default Routes

In this Cisco Packet Tracer lab, a PC could reach hosts in two other VLANs but could not reach R1 at `172.16.0.5`. I used the routing tables to identify the missing route, configured a default route on each multilayer switch, and verified the path with ping and traceroute.

## Network design

![Packet Tracer topology with R1 and R2, two multilayer switches, three access switches, eight PCs and one server](images/00-network-topology.png)

Three access switches connect to both multilayer switches. MLS1 and MLS2 share an LACP trunk (Po5). Each has a switched virtual interface (SVI) in all three user VLANs and a routed uplink to its own router.

| VLAN | Subnet | MLS1 SVI | MLS2 SVI |
| --- | --- | --- | --- |
| 10 · IT | 192.168.10.0/26 | 192.168.10.61 | 192.168.10.62 |
| 20 · HR | 192.168.20.0/27 | 192.168.20.29 | 192.168.20.30 |
| 30 · Finance | 192.168.30.0/28 | 192.168.30.13 | 192.168.30.14 |

The table shows the final addressing plan. The first two screenshots were taken before I swapped the VLAN 10 addresses. The test PC uses `192.168.10.61` as its gateway.

| Link | Subnet | Endpoint A | Endpoint B |
| --- | --- | --- | --- |
| MLS1 to R1 | 172.16.0.0/30 | MLS1 · 172.16.0.2 | R1 · 172.16.0.1 |
| R1 to R2 | 172.16.0.4/30 | R1 · 172.16.0.5 | R2 · 172.16.0.6 |
| MLS2 to R2 | 172.16.0.8/30 | MLS2 · 172.16.0.10 | R2 · 172.16.0.9 |

## 1. Verify the SVIs and connected routes

I enabled `ip routing` on both switches. With all three SVIs up, each switch learned the three VLAN subnets as directly connected routes. Traffic between these subnets needs no default route.

<details>
<summary>View initial SVI status and routing tables</summary>

![MLS1 initial SVI status](images/01-mls1-initial-svi.png)
![MLS2 initial SVI status](images/02-mls2-initial-svi.png)
![MLS1 connected VLAN routes](images/03-mls1-connected-routes.png)
![MLS2 connected VLAN routes](images/04-mls2-connected-routes.png)

</details>

## 2. Test inter-VLAN routing

From `192.168.10.1/26`, I pinged two hosts on different subnets. Both hosts replied to three of four requests. The first request timed out in each test. The capture confirms reachability but does not establish the cause of the timeouts.

![PC address and ping results for 192.168.20.2 and 192.168.30.3](images/05-inter-vlan-routing.png)

## 3. Configure return routes

R1 forwards traffic for the three VLANs to MLS1. R2 forwards it to MLS2. Each static route uses the mask of its destination subnet.

**R1**

```text
ip route 192.168.10.0 255.255.255.192 172.16.0.2
ip route 192.168.20.0 255.255.255.224 172.16.0.2
ip route 192.168.30.0 255.255.255.240 172.16.0.2
```

![R1 static routes via MLS1](images/06-r1-static-routes.png)

**R2**

```text
ip route 192.168.10.0 255.255.255.192 172.16.0.10
ip route 192.168.20.0 255.255.255.224 172.16.0.10
ip route 192.168.30.0 255.255.255.240 172.16.0.10
```

![R2 static routes via MLS2](images/07-r2-static-routes.png)

## 4. Troubleshoot the failed ping

The PC reached `192.168.10.62`, but all four requests to `172.16.0.5` failed. Its gateway, `192.168.10.61`, returned destination unreachable messages. The destination belongs to the router-to-router subnet `172.16.0.4/30`, which had no matching route on MLS1.

![Local ping succeeds while the ping to R1 fails](images/08-ping-before-default-route.png)

I configured each switch to forward traffic to its upstream router when no more specific route matches.

| Switch | Command |
| --- | --- |
| MLS1 | `ip route 0.0.0.0 0.0.0.0 172.16.0.1` |
| MLS2 | `ip route 0.0.0.0 0.0.0.0 172.16.0.9` |

<details>
<summary>View both installed default routes (S*)</summary>

![MLS1 default route via R1](images/09-mls1-default-route.png)
![MLS2 default route via R2](images/10-mls2-default-route.png)

</details>

## 5. Verify the result

The same destination, `172.16.0.5`, now replied to **4 of 4 requests**, up from 0 of 4.

![Four successful ping replies from R1](images/11-ping-after-default-route.png)

Traceroute showed two hops to R1 and three to R2. R1 appeared as `172.16.0.5` when it was the destination and as `172.16.0.1` when it forwarded traffic toward R2.

![Traceroutes to R1 and R2 through the VLAN 10 gateway](images/12-traceroute-via-192-168-10-61.png)

The traces verify the path through MLS1. I checked the default route on MLS2, but I did not test forwarding through MLS2 or gateway failover.

## Next Steps

I tested R1 and R2 using their IPs on `172.16.0.4/30`. R1 still has no route to `172.16.0.8/30`, and R2 has no route to `172.16.0.0/30`. To reach all three routed links from both sides, I would add these routes and test again:

| Router | Command |
| --- | --- |
| R1 | `ip route 172.16.0.8 255.255.255.252 172.16.0.6` |
| R2 | `ip route 172.16.0.0 255.255.255.252 172.16.0.5` |

These extra routes are not in the saved lab yet.

## Device Configs

- [MLS1](config/MLS1.txt)
- [MLS2](config/MLS2.txt)
- [R1](config/R1.txt)
- [R2](config/R2.txt)

## Tools

- Cisco Packet Tracer
- [Packet Tracer Lab File](SVI_Route.pkt)
