
# SNMP — Simple Network Management Protocol

## 1. Introduction

**SNMP** is an application-layer protocol used to monitor and manage network devices such as routers, switches, firewalls, servers, and printers.

It lets a central management system:
- **Monitor** device information (interface status, traffic counters, CPU, memory, etc.).
- **Receive notifications** when important events occur.
- **Change selected settings** when write access is permitted.

SNMP commonly uses **UDP**:

| UDP port | Purpose |
|---|---|
| **161** | Queries sent to the SNMP agent on a managed device |
| **162** | Notifications (traps/informs) sent to the NMS |

**Mental model:** the NMS asks a device for information; the SNMP agent answers. The device can also send an alert to the NMS without being asked.

## 2. Managed devices (SNMP agents)

A **managed device** is a network device that is monitored or managed through SNMP.

- The device runs an **SNMP agent**.
- The agent collects device information and makes it available to the NMS.
- The agent receives SNMP requests, checks access permissions, and sends responses.
- It can send notifications when configured events occur.

Examples: Cisco routers and switches, firewalls, wireless controllers, printers, and servers.

> The SNMP agent is the software/process on the managed device; SNMP is the protocol it uses to communicate.

## 3. NMS (Network Management System)

An **NMS** is the central application or platform used by network administrators to monitor and manage devices.

It can:
- Poll devices regularly for information.
- Display interface status, bandwidth usage, errors, CPU, and memory.
- Receive and display traps/informs.
- Generate alerts, graphs, and reports.
- Send configuration changes when the SNMP access level permits it.

Examples include PRTG, SolarWinds, and Zabbix.

**Roles:**
- **NMS / SNMP manager:** initiates requests and receives responses/notifications.
- **SNMP agent:** runs on the managed device and provides the information.

## 4. Variables, OIDs, and MIBs

SNMP exposes device information as **managed objects (variables)**.

Examples:
- Interface operational status
- Interface inbound/outbound byte counters
- System name and uptime
- CPU or memory values (if supported by the device's MIB)

### OID — Object Identifier

Each managed object has a unique hierarchical identifier called an **OID**.

Example:
- `sysName.0` identifies the device's system name.
- Its numeric OID is commonly written as `1.3.6.1.2.1.1.5.0`.

The `.0` is an instance identifier for a scalar object.

### MIB — Management Information Base

A **MIB** is a structured definition/catalogue of managed objects, including their names, OIDs, data types, and meaning.

Think of it this way:
- **MIB:** the dictionary/schema describing available objects.
- **OID:** the unique identifier of one object/instance.
- **Variable value:** the actual value returned by the device.

A MIB does not normally contain the live values; the agent provides those values when queried.

### Variable binding (varbind)

A **variable binding** is an OID paired with its current value (or an exception/status).

Example:

```text
OID:   1.3.6.1.2.1.1.5.0
Value: "R1"
```

This says that the device's system name is `R1`.

## 5. SNMP messages / operations

SNMP messages carry requests, responses, or notifications between the manager and agent.

| Operation | Direction | Purpose |
|---|---|---|
| **Get** | NMS → agent | Retrieve the value of a specific OID |
| **GetNext** | NMS → agent | Retrieve the next OID in the MIB tree; useful for walking tables |
| **GetBulk** | NMS → agent | Retrieve multiple values efficiently; introduced in SNMPv2 |
| **Set** | NMS → agent | Change the value of an object, if write access is allowed |
| **Response** | Agent → NMS | Return requested values or an error/status |
| **Trap** | Agent → NMS | Send an unsolicited notification; no acknowledgement is expected |
| **Inform** | Agent → NMS | Send a notification that expects an acknowledgement/response |
| **Report** | Agent ↔ manager | Used mainly by SNMPv3 to report processing/security errors |

### Trap vs Inform

| Trap | Inform |
|---|---|
| No acknowledgement | Receiver acknowledges with a response |
| Lower overhead | More reliable delivery |
| If lost, sender may not know | Sender can detect lack of acknowledgement and retry |

**Important:** polling usually uses Get/GetNext/GetBulk; event notifications use Trap or Inform.

## 6. SNMP versions and security

| Version | Security |
|---|---|
| **SNMPv1** | Community string; limited functionality |
| **SNMPv2c** | Community string; adds operations such as GetBulk; no encryption |
| **SNMPv3** | User-based security; supports authentication and encryption |

### SNMPv2c

SNMPv2c uses a **community string**, which acts like a shared password.

- `RO` — read-only access.
- `RW` — read-write access.
- Community strings are sent **in clear text**; they are not encrypted.
- Restrict access to trusted NMS addresses using an ACL.
- Avoid default/easily guessed strings such as `public` and `private`.

### SNMPv3 security levels

| Level | Authentication | Encryption / privacy |
|---|---|---|
| `noAuthNoPriv` | No | No |
| `authNoPriv` | Yes | No |
| `authPriv` (often shown as `priv`) | Yes | Yes |

- **Authentication:** verifies the sender/user and message integrity.
- **Privacy:** encrypts the SNMP message contents.
- SNMPv3 uses a **username**, authentication protocol/password, and optionally a privacy protocol/password.
- Prefer **authPriv**.

Common algorithms depend on IOS/IOS XE platform and release. SHA and AES are preferable where supported; older options such as MD5 and DES are legacy choices.

## 7. Configure SNMPv2c on Cisco IOS

### Example topology

- Managed router: `R1`
- NMS address: `192.168.1.100`
- Community: `C1scoReadOnly`

### Step 1 — (Recommended) permit only the NMS

```cisco
R1(config)# access-list 10 permit host 192.168.1.100
```

### Step 2 — configure a read-only community

```cisco
R1(config)# snmp-server community C1scoReadOnly ro 10
```

This creates an SNMPv2c community with **read-only** access, restricted to addresses permitted by ACL 10.

For read-write access (avoid unless required):

```cisco
R1(config)# snmp-server community C1scoReadWrite rw 10
```

### Step 3 — configure the NMS as a notification receiver (optional)

```cisco
R1(config)# snmp-server host 192.168.1.100 version 2c C1scoReadOnly
R1(config)# snmp-server enable traps
```

The `snmp-server host` command specifies where notifications are sent. `snmp-server enable traps` enables trap generation globally; individual trap categories may also need to be enabled depending on the platform and event.

### Step 4 — verify

```cisco
R1# show snmp
R1# show snmp community
R1# show snmp host
R1# show running-config | include snmp
```

### Remove the community

```cisco
R1(config)# no snmp-server community C1scoReadOnly
```

## 8. Configure SNMPv3 on Cisco IOS

### Example values

- NMS address: `192.168.1.100`
- Group: `NMS-GROUP`
- Username: `NMS-USER`
- Security: `authPriv`
- Authentication: SHA
- Privacy: AES (128-bit, where supported)

### Step 1 — (Recommended) restrict the NMS address

```cisco
R1(config)# access-list 10 permit host 192.168.1.100
```

### Step 2 — create an SNMPv3 group

```cisco
R1(config)# snmp-server group NMS-GROUP v3 priv access 10
```

- `v3` selects SNMPv3.
- `priv` requires authentication and encryption.
- `access 10` restricts access to addresses permitted by ACL 10.

### Step 3 — create the user

```cisco
R1(config)# snmp-server user NMS-USER NMS-GROUP v3 auth sha AUTH-PASSWORD priv aes 128 PRIV-PASSWORD
```

Replace the example passwords with strong, unique secrets. Some IOS/IOS XE versions and devices support different authentication/privacy algorithms or syntax; check the command reference for the exact platform.

### Step 4 — configure the notification receiver (optional)

```cisco
R1(config)# snmp-server host 192.168.1.100 version 3 priv NMS-USER
R1(config)# snmp-server enable traps
```

### Step 5 — verify

```cisco
R1# show snmp
R1# show snmp group
R1# show snmp user
R1# show snmp engineID
R1# show snmp host
```

**Note:** SNMPv3 user information may not appear fully in `show running-config`; use `show snmp user` and `show snmp group` to verify it.

## 9. CCNA exam points to remember

- SNMP is an **application-layer** management protocol.
- SNMP uses **UDP 161** for requests to agents and **UDP 162** for notifications received by the NMS.
- The **agent** runs on the managed device; the **NMS/manager** monitors it.
- A **MIB** describes managed objects; an **OID** identifies an object; a variable binding pairs an OID with a value.
- **Get** reads; **Set** changes; **GetNext/GetBulk** retrieve successive/multiple objects.
- **Trap** is unacknowledged; **Inform** is acknowledged.
- **SNMPv2c** uses community strings and does not encrypt them.
- **SNMPv3 authPriv** provides authentication and encryption.
- `RO` means read-only; `RW` means read-write.
- Configuring `snmp-server host` sets a notification destination; it does not mean the NMS is polling the device.
- On Cisco IOS, SNMP is configured with global `snmp-server ...` commands.

## 10. Quick review

| Question | Answer |
|---|---|
| Port for SNMP queries? | UDP 161 |
| Port for traps/informs? | UDP 162 |
| What runs on a managed router? | SNMP agent |
| What centrally monitors devices? | NMS / SNMP manager |
| What describes managed objects? | MIB |
| What uniquely identifies an object? | OID |
| Which operation changes a value? | Set |
| Which notification expects acknowledgement? | Inform |
| Which version supports encryption? | SNMPv3 |
| Strongest common SNMPv3 level? | `authPriv` |

## References

- [Cisco — Management Configuration Guide: SNMP (IOS XE 17)](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/mgmt/management-configuration-guide/snmp-configuration.html)
- [Cisco — SNMPv2c configuration](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-3e/snmp-xe-3e-book/nm-snmp-snmpv2c.html)
- [Cisco — SNMP configuration guide, IOS XE 16.6](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-16-6/snmp-xe-16-6-book.pdf)
