# Basic Router Configuration

## Essential Commands Cheat Sheet

```cisco
! Enter privileged mode
Router>enable
Router#configure terminal

! Set hostname
Router(config)#hostname R1

! Set encrypted enable password
R1(config)#enable secret class

! Configure console access
R1(config)#line console 0
R1(config-line)#password class
R1(config-line)#login
R1(config-line)#exit

! Configure remote access (Telnet)
R1(config)#line vty 0 4
R1(config-line)#password class
R1(config-line)#login
R1(config-line)#exit

! Encrypt all plaintext passwords
R1(config)#service password-encryption

! Configure interfaces
R1(config)#interface GigabitEthernet 0/1
R1(config-if)#ip address 192.168.1.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit

R1(config)#interface serial 0/0/0
R1(config-if)#ip address 10.1.1.1 255.255.255.252
R1(config-if)#clock rate 64000    ! Only on DCE side
R1(config-if)#no shutdown
R1(config-if)#exit

! Save configuration
R1#copy running-config startup-config
```

## Quick Tips

| Command | Purpose |
|---------|---------|
| `enable secret` | Encrypted privileged mode password |
| `service password-encryption` | Weakly encrypts console/VTY passwords |
| `clock rate` | Required on DCE serial interface only |
| `no shutdown` | Always needed to bring interface up |