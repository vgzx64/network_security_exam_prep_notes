# Site-to-Site IPsec VPN Configuration

## What You're Building

A secure tunnel between two routers (R1 and R3) that encrypts traffic between their LANs using IPsec.

## Configuration Flow

```
1. ISAKMP Policy (Phase 1) → Agree on how to protect key exchange
2. Transform Set (Phase 2) → Define encryption for actual data
3. Crypto Map → Tie everything together
4. Apply to Interface → Activate the VPN
```

---

## Step 1: ISAKMP Policy (Phase 1 - Key Exchange Protection)

**Both routers must have matching policies!**

```cisco
R1(config)#crypto isakmp enable
R1(config)#crypto isakmp policy 10
R1(config-isakmp)#authentication pre-share
R1(config-isakmp)#encryption aes 256
R1(config-isakmp)#hash sha
R1(config-isakmp)#group 5
R1(config-isakmp)#lifetime 3600
R1(config-isakmp)#exit
```

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `authentication pre-share` | Pre-shared key | Simplest auth method |
| `encryption aes 256` | AES-256 | Strong encryption |
| `hash sha` | SHA-1 | Integrity check |
| `group 5` | DH-1536 bit | Key exchange algorithm |
| `lifetime 3600` | 1 hour | Rekey interval |

## Step 2: Pre-Shared Key

```cisco
R1(config)#crypto isakmp key cisco2026 address 10.2.2.1
```
*Key must match on both routers; address is the peer's IP*

## Step 3: Transform Set (Phase 2 - Data Protection)

```cisco
R1(config)#crypto ipsec transform-set VPN-SET esp-aes 256 esp-sha-hmac
```

| Component | Purpose |
|-----------|---------|
| `esp-aes 256` | Encrypts data with AES-256 |
| `esp-sha-hmac` | Ensures data integrity |

## Step 4: Define Interesting Traffic (ACL)

```cisco
R1(config)#access-list 101 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
```
*Traffic from local LAN to remote LAN should be encrypted*

## Step 5: Crypto Map Configuration

```cisco
R1(config)#crypto map CMAP 10 ipsec-isakmp
R1(config-crypto-map)#description connection to R3
R1(config-crypto-map)#set peer 10.2.2.1
R1(config-crypto-map)#match address 101
R1(config-crypto-map)#set transform-set VPN-SET
R1(config-crypto-map)#exit
```

| Command | What It Does |
|---------|--------------|
| `set peer` | VPN partner's public IP |
| `match address` | Which traffic to encrypt (ACL) |
| `set transform-set` | How to encrypt the traffic |

## Step 6: Apply to Interface

```cisco
R1(config)#interface serial 0/0/0
R1(config-if)#crypto map CMAP
```

## Verification Commands

```cisco
! Check ISAKMP SA (Phase 1)
R1#show crypto isakmp sa

! Check IPsec SA (Phase 2)
R1#show crypto ipsec sa

! View crypto map
R1#show crypto map
```

## State Meaning (show crypto isakmp sa)

| State | Meaning |
|-------|---------|
| MM_NO_STATE | ISAKMP not started |
| MM_SA_SETUP | SA negotiated |
| MM_KEY_EXCH | Keys being exchanged |
| QM_IDLE | ✅ Tunnel is UP! |

## Quick Troubleshooting

- **Tunnel won't come up?** Check that ISAKMP policies match exactly on both ends
- **No traffic flows?** Verify ACLs are mirror images (source/dest reversed on other router)
- **Key issues?** Pre-shared keys must be identical