# Zone-Based Policy Firewall (ZPF)

## The Concept

Instead of ACLs on interfaces, ZPF uses **security zones**. Traffic between zones is controlled by policies.

```
┌─────────┐                    ┌─────────┐
│IN-ZONE  │ ─── zone-pair ───► │OUT-ZONE │
│ (inside)│     policy         │(outside)│
└─────────┘                    └─────────┘
```

---

## Step 1: Enable Security License

```cisco
R3(config)#license boot module c2900 technology-package securityk9
```
*Required for ZPF features - may need reboot*

---

## Step 2: Define Interesting Traffic (ACL)

```cisco
R3(config)#access-list 101 permit ip 192.168.3.0 0.0.0.255 any
```
*Traffic from inside network that should be inspected*

---

## Step 3: Create Class Map

```cisco
R3(config)#class-map type inspect match-all IN-NET-CLASS-MAP
R3(config-cmap)#match access-group 101
R3(config-cmap)#exit
```

| Parameter | Meaning |
|-----------|---------|
| `type inspect` | Firewall inspection class |
| `match-all` | ALL conditions must match |
| `match access-group` | Use ACL to define traffic |

---

## Step 4: Create Policy Map

```cisco
R3(config)#policy-map type inspect IN-2-OUT-PMAP
R3(config-pmap)#class type inspect IN-NET-CLASS-MAP
R3(config-pmap-c)#inspect
R3(config-pmap-c)#exit
R3(config-pmap)#exit
```

| Action | Effect |
|--------|--------|
| `inspect` | Allow traffic + stateful inspection (return traffic allowed) |
| `drop` | Block traffic silently |
| `pass` | Allow traffic (no stateful inspection) |

---

## Step 5: Define Security Zones

```cisco
R3(config)#zone security IN-ZONE
R3(config-sec-zone)#exit
R3(config)#zone security OUT-ZONE
R3(config-sec-zone)#exit
```

---

## Step 6: Assign Interfaces to Zones

```cisco
R3(config)#interface GigabitEthernet 0/1
R3(config-if)#zone-member security IN-ZONE
R3(config-if)#exit

R3(config)#interface serial 0/0/1
R3(config-if)#zone-member security OUT-ZONE
R3(config-if)#exit
```

---

## Step 7: Create Zone Pair & Apply Policy

```cisco
R3(config)#zone-pair security IN-2-OUT-ZPAIR source IN-ZONE destination OUT-ZONE
R3(config-sec-zone-pair)#service-policy type inspect IN-2-OUT-PMAP
R3(config-sec-zone-pair)#exit
```

**Zone-pair defines direction**: Source zone → Destination zone

---

## Complete Configuration Script

```cisco
! ACL for interesting traffic
access-list 101 permit ip 192.168.3.0 0.0.0.255 any

! Class map
class-map type inspect match-all IN-NET-CLASS-MAP
 match access-group 101
 exit

! Policy map
policy-map type inspect IN-2-OUT-PMAP
 class type inspect IN-NET-CLASS-MAP
 inspect
 exit
 exit

! Zones
zone security IN-ZONE
zone security OUT-ZONE

! Zone pair with policy
zone-pair security IN-2-OUT-ZPAIR source IN-ZONE destination OUT-ZONE
 service-policy type inspect IN-2-OUT-PMAP
 exit

! Assign interfaces to zones
interface Gi0/1
 zone-member security IN-ZONE
interface Se0/0/1
 zone-member security OUT-ZONE
```

---

## Verification Commands

```cisco
R3#show zone-pair security
R3#show policy-map type inspect zone-pair
R3#show class-map type inspect
```

---

## Key Rules

| Rule | Behavior |
|------|----------|
| Same zone interfaces | Can communicate freely |
| Zone to no-zone | Blocked by default |
| No-zone to zone | Blocked by default |
| Between zones | Need zone-pair policy |

## Quick Checklist

```
✓ License activated?
✓ ACL matches correct traffic?
✓ Zone-pair direction correct (source → dest)?
✓ Interfaces assigned to zones?
✓ Policy applied to zone-pair?