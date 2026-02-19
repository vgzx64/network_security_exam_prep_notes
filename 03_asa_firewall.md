# Cisco ASA Firewall Configuration

## ASA Security Levels

| Level | Interface | Trust |
|-------|-----------|-------|
| 100 | inside | Most trusted |
| 0 | outside | Least trusted |
| 50-99 | DMZ | Partially trusted |

**Traffic flows**: High → Low (allowed by default), Low → High (denied by default)

---

## Interface Configuration

```cisco
! Configure outside interface
ASA(config)#interface vlan 2
ASA(config-if)#nameif outside
ASA(config-if)#ip address 209.165.200.226 255.255.255.248
ASA(config-if)#security-level 0
ASA(config-if)#no shutdown

! Configure DMZ interface
ASA(config)#interface vlan 3
ASA(config-if)#no forward interface vlan 1
ASA(config-if)#nameif DMA
ASA(config-if)#ip address 192.168.2.1 255.255.255.0
ASA(config-if)#security-level 70
ASA(config-if)#no shutdown

! Assign physical port to VLAN
ASA(config)#interface ethernet 0/2
ASA(config-if)#switchport access vlan 3
```

## Default Route

```cisco
ASA(config)#route outside 0.0.0.0 0.0.0.0 209.165.200.225
ASA(config)#show route
```

---

## NAT Configuration

### Dynamic PAT (Inside to Outside)

```cisco
ASA(config)#object network inside-net
ASA(config-network-object)#subnet 192.168.1.0 255.255.255.0
ASA(config-network-object)#nat (inside,outside) dynamic interface
```
*All inside hosts share the ASA's outside IP*

### Static NAT (DMZ Server)

```cisco
ASA(config)#object network DMZ-server
ASA(config-network-object)#host 192.168.2.10
ASA(config-network-object)#nat (DMA,outside) static 209.165.200.227
```
*Maps public IP 209.165.200.227 to private DMZ server 192.168.2.10*

---

## DHCP Server

```cisco
ASA(config)#dhcpd address 192.168.1.10-192.168.1.40 inside
ASA(config)#dhcpd dns 209.165.201.2
ASA(config)#dhcpd enable inside
```

---

## Remote Access (SSH & Telnet)

```cisco
! Create local user
ASA(config)#username bilal password cisco2026

! Enable AAA authentication
ASA(config)#aaa authentication ssh console LOCAL
ASA(config)#aaa authentication telnet console LOCAL

! Generate RSA keys
ASA(config)#crypto key generate rsa modulus 1024

! Set login password (for telnet)
ASA(config)#passwd cisco

! Allow connections
ASA(config)#telnet 192.168.1.0 255.255.255.0 inside
ASA(config)#telnet timeout 10

ASA(config)#ssh 192.168.1.0 255.255.255.0 inside
ASA(config)#ssh 172.16.3.40 255.255.255.255 outside
ASA(config)#ssh timeout 10
```

---

## Access Control Lists

```cisco
! Allow outside access to DMZ web server
ASA(config)#access-list OUT-DMZ permit icmp any host 192.168.2.10
ASA(config)#access-list OUT-DMZ permit tcp any host 192.168.2.10 eq 80

! Apply ACL to interface
ASA(config)#access-group OUT-DMZ in interface outside
```

**Important**: ACLs use real (pre-NAT) IP addresses!

---

## Service Policy (Global Inspection)

```cisco
ASA(config)#class-map insp-traffic
ASA(config-cmap)#match default-inspection-traffic
ASA(config-cmap)#exit

ASA(config)#policy-map global-policy
ASA(config-pmap)#class insp-traffic
ASA(config-pmap-c)#inspect icmp
ASA(config-pmap-c)#exit

ASA(config)#service-policy global-policy global
```
*Enables ICMP inspection so inside hosts can ping outside*

---

## Verification Commands

```cisco
ASA#show interface ip brief
ASA#show nat
ASA#show xlate              ! Active translations
ASA#show access-list
ASA#show running-config dhcpd
ASA#show switch vlan
```

## Quick Reference

| Task | Command Pattern |
|------|-----------------|
| Create network object | `object network NAME` |
| Dynamic NAT | `nat (src,dst) dynamic interface` |
| Static NAT | `nat (src,dst) static PUBLIC_IP` |
| Apply ACL | `access-group NAME in interface IF` |
| Allow SSH | `ssh NETWORK MASK interface` |