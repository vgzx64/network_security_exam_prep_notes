# EIGRP Dynamic Routing

## What is EIGRP?

Cisco's advanced distance-vector routing protocol. Fast convergence, uses bandwidth and delay as metrics.

---

## Basic Configuration

```cisco
R1(config)#router eigrp 101
R1(config-router)#network 192.168.1.0 0.0.0.255
R1(config-router)#network 10.1.1.0 0.0.0.3
R1(config-router)#no auto-summary
R1(config-router)#exit
```

## Command Breakdown

| Command | Purpose |
|---------|---------|
| `router eigrp 101` | Start EIGRP with AS number 101 |
| `network` | Advertise connected networks |
| `wildcard mask` | 0 = match, 255 = ignore (inverse of subnet mask) |
| `no auto-summary` | Don't summarize at classful boundaries |

## Wildcard Mask Examples

| Network | Subnet Mask | Wildcard |
|---------|-------------|----------|
| /24 | 255.255.255.0 | 0.0.0.255 |
| /30 | 255.255.255.252 | 0.0.0.3 |
| /16 | 255.0.0.0 | 0.255.255.255 |

---

## Key Points for Exam

1. **AS Number must match** on all routers in the EIGRP domain
2. **`no auto-summary`** is essential for classless networks
3. **Wildcards** specify which interfaces participate

---

## Verification Commands

```cisco
R1#show ip eigrp neighbors
R1#show ip eigrp topology
R1#show ip route eigrp
R1#show ip protocols
```

## Quick Check

```
✓ AS number same on all routers?
✓ no auto-summary configured?
✓ Wildcard masks correct?