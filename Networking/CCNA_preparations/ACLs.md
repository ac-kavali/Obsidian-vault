# ACLs — Standard vs Extended (Cisco IOS)

An **ACL** is an ordered list of rules (**ACEs**) that permits or denies packets on an interface.

- **First match wins**: the router checks ACEs top to bottom and stops at the first match.
- **Implicit deny** at the end: no match means the packet is dropped.
- Creating an ACL does nothing until you **apply** it with `ip access-group`.
- One ACL per interface, per direction (`in` / `out`).

---

## 1. Standard vs Extended

| Feature             | Standard ACL                     | Extended ACL                               |
| ------------------- | -------------------------------- | ------------------------------------------ |
| Matches on          | **Source IP only**               | Source IP, destination IP, protocol, ports |
| Number range        | **1–99** and **1300–1999**       | **100–199** and **2000–2699**              |
| Granularity         | Low (whole source network/host)  | High (specific service to a specific host) |
| Placement           | Close to the **destination**     | Close to the **source**                    |
| Implicit final rule | `deny any`                       | `deny ip any any`                          |
| Example use         | Block a host from reaching a LAN | Block HTTP to one server, allow the rest   |

**Why that placement?** A standard ACL can't tell destinations apart, so near the source it would block that host from everything. An extended ACL is precise, so filtering early saves bandwidth.

> Standard/extended describes **what the ACL matches**. Numbered/named describes **how it is identified**. A named ACL can be either type.

---

## 2. Rule (ACE) components

### Standard ACE

```text
access-list <1-99 | 1300-1999> {permit | deny} <source> [wildcard] [log]
```

|Component|Meaning|Example|
|---|---|---|
|ACL number|Identifies it as standard|`10`|
|Action|`permit` or `deny`|`deny`|
|Source|`host x.x.x.x`, `x.x.x.x wildcard`, or `any`|`192.168.10.0 0.0.0.255`|
|`log` (optional)|Log matches|`log`|

### Extended ACE

```text
access-list <100-199 | 2000-2699> {permit | deny} <protocol> <source> [src-port] <destination> [dst-port] [options]
```

|Component|Meaning|Example|
|---|---|---|
|ACL number|Identifies it as extended|`100`|
|Action|`permit` or `deny`|`deny`|
|Protocol|`ip`, `tcp`, `udp`, `icmp`, ...|`tcp`|
|Source|`host`, `ip wildcard`, or `any`|`192.168.10.0 0.0.0.255`|
|Source port (optional)|Operator + port (`tcp`/`udp` only)|`eq 1024`|
|Destination|`host`, `ip wildcard`, or `any`|`host 192.168.30.10`|
|Destination port (optional)|Operator + port (`tcp`/`udp` only)|`eq 80`|
|Options (optional)|`established`, `log`, ...|`log`|

**Port operators:** `eq` (equal), `neq` (not equal), `gt` (greater than), `lt` (less than), `range` (e.g. `range 20 21`).

**Common ports:** 21 FTP · 22 SSH · 23 Telnet · 53 DNS · 80 HTTP · 443 HTTPS

> `permit ip` / `deny ip` matches **all** protocols, so you cannot add ports to it. Use `tcp` or `udp` for port matching.

### Wildcard masks (used in both types)

- **0 bit = must match**, **1 bit = ignore**
- Wildcard = `255.255.255.255` − subnet mask

|Target|Expression|
|---|---|
|One host|`host 192.168.10.50` (same as `192.168.10.50 0.0.0.0`)|
|`192.168.10.0/24`|`192.168.10.0 0.0.0.255`|
|`192.168.10.64/26`|`192.168.10.64 0.0.0.63`|
|Everything|`any` (same as `0.0.0.0 255.255.255.255`)|

---

## 3. Ways to configure

There are four combinations. Pick **one** per ACL, not several stacked on the same interface and direction.

||Numbered|Named|
|---|---|---|
|**Standard**|3.1|3.2|
|**Extended**|3.3|3.4|

### 3.1 Standard numbered

**Policy:** toward LAN `192.168.30.0/24`, deny host `192.168.10.50`, permit the rest of `192.168.10.0/24`, deny everything else.

```text
R1(config)# access-list 10 remark Filter sources reaching destination LAN
R1(config)# access-list 10 deny host 192.168.10.50
R1(config)# access-list 10 permit 192.168.10.0 0.0.0.255
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip access-group 10 out
```

- The specific host deny goes **before** the broader subnet permit.
- No `permit any`, so other sources are blocked by the implicit deny.
- Applied `out` on the interface facing the destination LAN.

### 3.2 Standard named

Same policy, named `LAN_FILTER`:

```text
R1(config)# ip access-list standard LAN_FILTER
R1(config-std-nacl)# remark Filter sources reaching destination LAN
R1(config-std-nacl)# 10 deny host 192.168.10.50
R1(config-std-nacl)# 20 permit 192.168.10.0 0.0.0.255
R1(config-std-nacl)# exit
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip access-group LAN_FILTER out
```

`10` and `20` are **sequence numbers**. The gaps leave room to insert rules later.

### 3.3 Extended numbered

**Policy:** block HTTP and HTTPS from `192.168.10.0/24` to web server `192.168.30.10`, allow everything else.

```text
R1(config)# access-list 100 remark Block web access to server
R1(config)# access-list 100 deny tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 80
R1(config)# access-list 100 deny tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 443
R1(config)# access-list 100 permit ip any any
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip access-group 100 in
```

- Applied `in` on the interface facing the **source** LAN (extended = near the source).
- `permit ip any any` is required, otherwise the implicit `deny ip any any` blocks all other traffic.

### 3.4 Extended named

Same policy, named `WEB_FILTER`:

```text
R1(config)# ip access-list extended WEB_FILTER
R1(config-ext-nacl)# remark Block web access to server
R1(config-ext-nacl)# 10 deny tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 80
R1(config-ext-nacl)# 20 deny tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 443
R1(config-ext-nacl)# 30 permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip access-group WEB_FILTER in
```

### More extended examples

```text
! Allow ping (echo) from the LAN to anywhere
permit icmp 192.168.10.0 0.0.0.255 any echo

! Block Telnet from any source to any destination
deny tcp any any eq 23

! Allow FTP ports 20-21 to one server
permit tcp any host 192.168.30.10 range 20 21

! Allow DNS queries from the LAN
permit udp 192.168.10.0 0.0.0.255 any eq 53
```

---

## 4. Editing a rule

Works for named ACLs, and for numbered ACLs on supporting IOS versions (`ip access-list standard 10` / `extended 100`).

```text
R1(config)# ip access-list standard LAN_FILTER
R1(config-std-nacl)# 15 deny host 192.168.10.60    ! insert before sequence 20
R1(config-std-nacl)# no 15                         ! remove that rule
```

- `no access-list 10` deletes the **entire** numbered ACL.
- Edits to an applied ACL take effect **immediately**.

---

## 5. Verify and save

|Command|Shows|
|---|---|
|`show ip access-lists`|All ACLs, sequence numbers, match counters|
|`show ip access-lists <name/number>`|One ACL|
|`show ip interface G0/1`|Which ACL is applied, in which direction|
|`copy running-config startup-config`|Saves the configuration|

---

## 6. Memorise

- **First match wins → no match = deny.**
- **Standard:** source only, **1–99 / 1300–1999**, near the **destination**.
- **Extended:** source + destination + protocol/ports, **100–199 / 2000–2699**, near the **source**.
- **Wildcard:** 0 = match, 1 = ignore.
- **Create → apply → verify → save.**