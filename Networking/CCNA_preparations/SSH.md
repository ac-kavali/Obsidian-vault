# Telnet and SSH (CCNA 200-301)

> [!abstract] What this note covers How to remotely manage Cisco routers and switches with **Telnet** and **SSH**: how they work, every command needed to configure them, how to verify and secure them, and eight realistic lab scenarios you can rebuild in Packet Tracer or GNS3.

> [!info] Source note These notes are written in my own words and follow the CCNA topic flow (concept → config → verify → secure → scenarios). Use them alongside Jeremy's IT Lab video and the free flashcards. Always rebuild the labs yourself; typing the commands is what makes them stick.

## Table of Contents

- [[#1. Why remote access?]]
- [[#2. Telnet vs SSH at a glance]]
- [[#3. Lines on a Cisco device: console, VTY, AUX]]
- [[#4. Prerequisite: IP reachability]]
- [[#5. Telnet configuration]]
- [[#6. Using Telnet as a client (sessions)]]
- [[#7. SSH configuration]]
- [[#8. Verifying SSH]]
- [[#9. Using SSH as a client]]
- [[#10. Hardening the VTY lines]]
- [[#11. Real scenarios]]
- [[#12. Troubleshooting]]
- [[#13. Packet capture: what the attacker sees]]
- [[#14. Command cheat sheet]]
- [[#15. Exam tips]]
- [[#16. Practice questions]]
- [[#17. Lab checklist]]

---

## 1. Why remote access?

You can't walk to every device with a console cable. Remote CLI access lets you manage devices across the building, campus, or WAN.

|Management type|Examples|Notes|
|---|---|---|
|**Out-of-band**|Console port, AUX port|Doesn't depend on the network. Works even if the network is down or the device has no IP.|
|**In-band**|**Telnet**, **SSH**, HTTP/HTTPS (GUI), SNMP|Travels over the production network. Needs working IP connectivity.|

Telnet and SSH both give you the **same CLI** you get on the console. The difference is _how the data is carried_.

---

## 2. Telnet vs SSH at a glance

|Feature|**Telnet**|**SSH**|
|---|---|---|
|Transport protocol|TCP|TCP|
|Well-known port|**23**|**22**|
|Encryption|❌ None (plaintext)|✅ Encrypted|
|Passwords visible on the wire|**Yes**|No|
|Authentication|Line password or local/AAA|Usernames required (local or AAA)|
|Versions|n/a|SSHv1 (insecure, deprecated), **SSHv2** (use this)|
|Extra requirements|None|K9 (crypto) IOS image, hostname, domain name, RSA keys|
|Use today|Labs, legacy gear, port testing|**Everything** in production|

> [!warning] Exam rule of thumb If a question says _secure_, _encrypted_, or _recommended_ → **SSH**. If it says _cleartext_ or _insecure_ → **Telnet**.

### How SSH protects you (high level)

1. Client connects to TCP/22.
2. Both sides agree on a version and algorithms.
3. Server proves its identity with its **RSA host key**.
4. A shared **session key** is negotiated (Diffie-Hellman style) and everything after is encrypted.
5. The user then authenticates (username + password, or public key).

You don't need to memorize the cryptography for CCNA, just know **RSA keys must exist on the device** before SSH will run.

---

## 3. Lines on a Cisco device: console, VTY, AUX

```mermaid
graph LR
    A[Admin] -->|Console cable<br/>out-of-band| C[line con 0]
    A -->|Telnet / SSH<br/>in-band| V[line vty 0 15]
    A -->|Modem<br/>rare| X[line aux 0]
    C --> D[(Router / Switch CLI)]
    V --> D
    X --> D
```

- **Console** (`line console 0`): physical, one line.
- **VTY** (`line vty 0 4` or `0 15`): _virtual teletype_ lines. **Each Telnet/SSH session uses one VTY line.** If all lines are busy, new connections get refused.
- **AUX** (`line aux 0`): legacy modem line on routers.

> [!note] How many VTY lines? Many switches and newer routers have **0–15** (16 sessions). Older routers have **0–4** (5 sessions). Check with `show line`.

```
so basically a line means how admin can access and configure the device and there three console a wired connection using console port that give you a cli to configure the device aux is a auxiliar way where you connect a external management device no need to a traditionnal ip connection and vty that is a remote access usig one of the telnet or ssh to manage device remotely with a connection based on ip address and username
```

---
## 4. Console port security

**Console port security** protects direct, local command-line access to a network device (such as a router or switch) through its physical console port.<span style="color:rgb(0, 176, 240)"><br>Basic CLI Configuration (Cisco IOS)</span>:
 >Use juste password: 
```sh
line console 0
password <strongpass>
login
```
 > Using username and password 
 ```sh
 # Step 1: Create user accounts in the global config
 username admin1 secret SuperSecurePass1
 # Step 2: Tell the console line to use that database
 line console 0
 (config-line) login local
 ```

--- 


## 4. Prerequisite: IP reachability

Telnet and SSH are layer-7 protocols over TCP, so the device needs an IP address and a path back to the admin PC.

### Router

Any up/up interface with an IP:

```cisco
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
```

### Layer 2 switch

A switch has no routed ports, so you give it an IP on an **SVI** (a VLAN interface) and tell it where its default gateway is:

```cisco
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.11 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
```

> [!tip] Why `ip default-gateway`? An L2 switch isn't routing, so it has no routing table. Without a default gateway it can only talk to hosts in its **own subnet**. If the admin PC is in another subnet, replies never get back. (A Layer 3 switch with `ip routing` uses `ip route 0.0.0.0 0.0.0.0 <next-hop>` instead.)

Test first: `ping` from the admin PC to the device **before** blaming Telnet/SSH.

---

## 5. Telnet configuration

### 5.1 Minimum configuration (line password)

```cisco
R1(config)# hostname R1
R1(config)# line vty 0 15
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# transport input telnet
R1(config-line)# exit
R1(config)# enable secret ciscoenable
```

|Command|What it does|
|---|---|
|`line vty 0 15`|Enters config for VTY lines 0 to 15 (all at once)|
|`password cisco`|Sets the password required at the Telnet login prompt|
|`login`|**Turns on** password checking using the line password|
|`transport input telnet`|Allows only Telnet on these lines (`ssh`, `all`, `none` are the other options)|
|`enable secret ...`|Password to enter privileged EXEC (`enable`) mode|

> [!danger] Two classic gotchas
> 
> 1. **`login` with no `password`** → `Password required, but none set` and the connection is dropped.
> 2. **No `enable secret`/`enable password`** → remote users get to `Router>` but `enable` returns `% No password set`. (From the _console_ you'd get in without one, but not over VTY.)

### 5.2 What the user sees

```text
C:\> telnet 192.168.1.1
Trying 192.168.1.1 ... Open

User Access Verification

Password: ******
R1> enable
Password: ************
R1#
```

### 5.3 Console line (good practice alongside VTY)

```cisco
R1(config)# line console 0
R1(config-line)# password conpass
R1(config-line)# login
R1(config-line)# logging synchronous
R1(config-line)# exec-timeout 10 0
```

- `logging synchronous` stops syslog messages from interrupting what you're typing.
- `exec-timeout 10 0` logs the session out after 10 min 0 sec idle.

### 5.4 Encrypt the passwords in the config

```cisco
R1(config)# service password-encryption
```

> [!warning] `service password-encryption` only applies weak **type 7** obfuscation to line passwords (easily reversed). `enable secret` uses a hash and is far stronger. This is for stopping shoulder-surfers, not attackers.

---

## 6. Using Telnet as a client (sessions)

You can Telnet **from** a router/switch to another device. This is how you "hop" between devices.

```cisco
R1# telnet 10.0.0.2
```

On Cisco IOS you can even type just the IP address:

```cisco
R1# 10.0.0.2
```

### Suspend, resume, disconnect

|Action|Keys / Command|
|---|---|
|Suspend the session and return to your local device|**Ctrl + Shift + 6**, release, then press **x**|
|List your outgoing sessions|`show sessions`|
|Resume session number 1|`resume 1` (or just press **Enter** on the last one)|
|Close an outgoing session|`disconnect 1`|
|Log out of the remote device (ends the session)|`exit`|
|See who is connected **to you**|`show users`|

```cisco
R1# show sessions
Conn Host                Address             Byte  Idle Conn Name
   1 10.0.0.2            10.0.0.2               0     0 10.0.0.2
*  2 10.0.0.3            10.0.0.3               0     0 10.0.0.3

R1# show users
    Line       User       Host(s)              Idle       Location
*  0 con 0                idle                 00:00:00
  98 vty 0                idle                 00:03:12 192.168.1.100
```

- `*` in `show users` = **your** line.
- `*` in `show sessions` = the **last/default** session that Enter resumes.

> [!tip] Typo trap If you mistype a command on a router, IOS thinks it's a hostname and tries DNS/Telnet, and you wait ~60 s. Fix with `no ip domain-lookup`, or press **Ctrl + Shift + 6** to abort.

### Telnet as a port tester

Telnet is still handy to check if a TCP port is open:

```cisco
R1# telnet 10.0.0.2 22
Trying 10.0.0.2, 22 ... Open
SSH-2.0-Cisco-1.25
```

If you see the `SSH-2.0-...` banner, SSH is listening. If you get `Connection refused`, it isn't.

---

## 7. SSH configuration

### 7.1 Requirements checklist

> [!check] Before SSH will work you need ALL of these
> 
> - [ ] An IOS image with crypto features (**K9** image, `universalk9`)
> - [ ] A **hostname** other than the default (`Router` / `Switch`)
> - [ ] A **domain name**
> - [ ] **RSA key pair** generated
> - [ ] **Local usernames** (or AAA) since SSH needs a username
> - [ ] VTY lines set to `login local` and `transport input ssh`
> - [ ] IP connectivity

### 7.2 Step by step

```cisco
! 1. Hostname and domain name (needed to name the key)
Router(config)# hostname R1
R1(config)# ip domain-name example.com

! 2. Generate the RSA key pair
R1(config)# crypto key generate rsa modulus 2048
The name for the keys will be: R1.example.com
% The key modulus size is 2048 bits
% Generating 2048 bit RSA keys, keys will be non-exportable...
[OK] (elapsed time was 3 seconds)
*Mar 1 00:05:12.123: %SSH-5-ENABLED: SSH 1.99 has been enabled

! 3. Force SSH version 2
R1(config)# ip ssh version 2

! 4. Create a local user
R1(config)# username admin secret Str0ngP@ss

! 5. Configure the VTY lines
R1(config)# line vty 0 15
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exit

! 6. Enable password for privileged mode
R1(config)# enable secret Str0ngEn@ble
```

|Step|Why|
|---|---|
|`hostname` + `ip domain-name`|The RSA key name is `<hostname>.<domain>` (the device's FQDN).|
|`crypto key generate rsa modulus 2048`|Creates the host keys. **SSHv2 needs at least 768 bits**; 2048 is the modern recommendation.|
|`ip ssh version 2`|Without it, the device reports **1.99** (accepts v1 _and_ v2). Locks it to v2 only.|
|`username admin secret ...`|SSH requires a **username**. A line password alone isn't enough. `secret` stores a hash (use it over `password`).|
|`login local`|VTY authenticates against the **local username database**.|
|`transport input ssh`|Only SSH is allowed; **Telnet is blocked**.|

> [!bug] Common errors while configuring
> 
> - `Please define a hostname other than Router.` → set `hostname` first.
> - `Please define a domain-name first.` → run `ip domain-name`.
> - After `ip ssh version 2` you see `Please create RSA keys (of at least 768 bits size) to enable SSH v2.` → generate keys with ≥768-bit modulus.

### 7.3 Skip the enable password: land in privileged mode directly

```cisco
R1(config)# username admin privilege 15 secret Str0ngP@ss
```

Privilege level 15 = full access, so `admin` logs in straight to `R1#` (no `enable` needed).

### 7.4 Optional SSH tuning

```cisco
R1(config)# ip ssh time-out 60                  ! seconds to complete login negotiation (default 120)
R1(config)# ip ssh authentication-retries 2     ! failed attempts per connection (default 3)
R1(config)# ip ssh source-interface loopback 0  ! source IP for SSH sessions that THIS device starts
```

### 7.5 Remove or regenerate keys

```cisco
R1(config)# crypto key zeroize rsa
```

This deletes the RSA keys and **disables SSH**. Regenerate the keys if the hostname/domain changes or you want a larger key.

---

## 8. Verifying SSH

```cisco
R1# show ip ssh
SSH Enabled - version 2.0
Authentication methods:publickey,keyboard-interactive,password
Authentication timeout: 120 secs; Authentication retries: 3
Minimum expected Diffie Hellman key size : 1024 bits
```

```cisco
R1# show ssh
Connection Version Mode Encryption  Hmac        State            Username
0          2.0     IN   aes128-cbc  hmac-sha1   Session started  admin
0          2.0     OUT  aes128-cbc  hmac-sha1   Session started  admin
```

```cisco
R1# show crypto key mypubkey rsa
% Key pair was generated at: 00:05:12 UTC Mar 1 1993
Key name: R1.example.com
Key type: RSA KEYS
 Storage Device: not specified
 Usage: General Purpose Key
 Key is not exportable.
 Key Data:
  30820122 300D0609 ... (public key)
```

```cisco
R1# show running-config | section line vty
line vty 0 4
 login local
 transport input ssh
line vty 5 15
 login local
 transport input ssh
```

|Command|Use|
|---|---|
|`show ip ssh`|SSH enabled? Which version? Timeouts/retries|
|`show ssh`|**Active** SSH sessions|
|`show users`|Everyone logged in (console, Telnet **and** SSH)|
|`show line`|VTY line states and usage|
|`show crypto key mypubkey rsa`|Do the keys exist?|
|`show running-config|section line`|

---

## 9. Using SSH as a client

### From a Cisco device

```cisco
R1# ssh -l admin 10.0.0.2
Password:
R2#
```

```cisco
R1# ssh -v 2 -l admin 10.0.0.2      ! force version 2
R1# ssh -l admin -p 2222 10.0.0.2   ! non-standard port
```

### From a PC / Linux / macOS / Windows terminal

```bash
ssh admin@192.168.1.1
```

> [!note] Packet Tracer PC On the PC's **Command Prompt** use `ssh -l admin 192.168.1.1` (note the `-l`).

### First connection: host key prompt

The first time a real SSH client connects it asks you to trust the device's **host key fingerprint**. Say `yes` and it's stored in `known_hosts`. If you later regenerate keys on the device you'll get a **host key changed** warning. That's SSH protecting you from man-in-the-middle attacks, so only clear it if _you_ changed the keys.

### Modern client, old router?

Newer OpenSSH versions disable legacy algorithms that old IOS images still use, giving errors like `no matching key exchange method found`. Temporary workaround in your lab:

```bash
ssh -o KexAlgorithms=+diffie-hellman-group14-sha1 \
    -o HostKeyAlgorithms=+ssh-rsa \
    admin@192.168.1.1
```

(Better fix in the real world: upgrade IOS.)

---

## 10. Hardening the VTY lines

```cisco
! Only SSH
R1(config-line)# transport input ssh

! Auto-logout after 5 minutes idle
R1(config-line)# exec-timeout 5 0

! Keep syslog from interrupting your typing
R1(config-line)# logging synchronous

! Restrict WHO can connect (ACL applied with access-class)
R1(config)# ip access-list standard VTY-ACCESS
R1(config-std-nacl)# permit 192.168.10.0 0.0.0.255
R1(config-std-nacl)# deny any log
R1(config-std-nacl)# exit
R1(config)# line vty 0 15
R1(config-line)# access-class VTY-ACCESS in
```

> [!important] `access-class`, not `ip access-group` To filter **who can reach the VTY lines**, apply the ACL **to the line** with `access-class <acl> in`. An interface ACL (`ip access-group`) would filter all traffic through that interface, not just management. For `access-class` the destination is always the device itself, so a standard ACL (source only) is usually enough.

### Slow down brute-force attacks

```cisco
R1(config)# login block-for 120 attempts 3 within 60
R1(config)# login on-failure log
R1(config)# login on-success log
```

Meaning: if **3** failed logins occur within **60 s**, block all login attempts for **120 s**.

> [!warning] Quiet mode can lock _you_ out During the block window even the legitimate admin can't log in remotely. Pair it with `login quiet-mode access-class <ACL>` to exempt your admin hosts.

### Other good practices

```cisco
R1(config)# service password-encryption
R1(config)# security passwords min-length 10
R1(config)# banner motd # Authorized access only. Activity is logged. #
R1(config)# no ip http server        ! disable unused services
```

Use a **loopback** as the management IP on routers: it never goes down while the device is alive, so the address is always reachable if any path exists.

---

## 11. Real scenarios

### Scenario 1: Basic Telnet to a router (lab)

**Goal:** Let PC1 Telnet into R1 and reach privileged mode.

```mermaid
graph LR
    PC1["PC1<br/>192.168.1.100/24"] --- R1["R1<br/>G0/0 192.168.1.1/24"]
```

```cisco
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# enable secret cisco123
R1(config)# line vty 0 15
R1(config-line)# password telnetpw
R1(config-line)# login
R1(config-line)# transport input telnet
```

**Test (from PC1):** `telnet 192.168.1.1` → enter `telnetpw` → `enable` → `cisco123`.

**Verify on R1:**

```cisco
R1# show users
R1# show running-config | section line vty
```

> [!question] Reflect What happens if you delete `enable secret`? _(Users reach `R1>` but can't enter privileged mode over Telnet.)_

---

### Scenario 2: Telnet to a switch in a different subnet

**Goal:** Admin PC in `192.168.10.0/24` manages SW1 in `192.168.99.0/24` through R1.

```mermaid
graph LR
    PC["Admin PC<br/>192.168.10.100/24<br/>GW 192.168.10.1"] --- R1["R1<br/>G0/0 192.168.10.1/24<br/>G0/1 192.168.99.1/24"]
    R1 --- SW1["SW1<br/>VLAN 99 SVI<br/>192.168.99.11/24<br/>GW 192.168.99.1"]
```

```cisco
SW1(config)# vlan 99
SW1(config-vlan)# name MGMT
SW1(config-vlan)# exit
SW1(config)# interface g0/1              ! uplink to R1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 99
SW1(config-if)# exit
SW1(config)# interface vlan 99
SW1(config-if)# ip address 192.168.99.11 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.99.1

SW1(config)# enable secret cisco123
SW1(config)# line vty 0 15
SW1(config-line)# password telnetpw
SW1(config-line)# login
SW1(config-line)# transport input telnet
```

**Why it works:** PC → R1 (routes) → SW1. SW1 answers via its **default gateway** back to R1.

> [!bug] What breaks it?
> 
> - No `ip default-gateway` → ping works only from VLAN 99 hosts.
> - SVI left `shutdown`, or **no active port in VLAN 99** (SVI stays down/down).
> - Wrong VLAN on the uplink.

---

### Scenario 3: Full SSH setup on a router

**Goal:** Replace Telnet with secure access on R1, and connect from PC1.

```cisco
Router(config)# hostname R1
R1(config)# ip domain-name lab.local
R1(config)# crypto key generate rsa modulus 2048
R1(config)# ip ssh version 2
R1(config)# username admin privilege 15 secret Adm!n2026
R1(config)# line vty 0 15
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exec-timeout 5 0
R1(config-line)# logging synchronous
R1(config-line)# end
R1# write memory
```

**Test from PC1:** `ssh -l admin 192.168.1.1`

**Verify:**

```cisco
R1# show ip ssh
R1# show ssh
R1# show users
```

**Prove Telnet is dead:** from PC1 run `telnet 192.168.1.1`. You should get `Connection refused by remote host` because the VTY lines only accept SSH.

---

### Scenario 4: SSH on a Layer 2 switch

Identical to the router procedure; only the IP setup differs (SVI + default gateway).

```cisco
Switch(config)# hostname SW1
SW1(config)# ip domain-name lab.local
SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2
SW1(config)# username admin privilege 15 secret Adm!n2026
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.11 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# transport input ssh
```

> [!tip] Some switches ship with a mix of VTY line ranges (`0 4` and `5 15`). Configure **both** ranges or use `line vty 0 15`, otherwise one range keeps the default behavior and people can slip in through it.

---

### Scenario 5: Migrating from Telnet to SSH on a live network

**Situation:** Audit says "Telnet must be disabled." You have 20 devices.

> [!example] Safe migration plan
> 
> 1. **Keep a console or second session open.** A typo on `line vty` can lock you out.
> 2. Add SSH prerequisites (hostname, domain, keys, user). **This doesn't break Telnet.**
> 3. Allow **both** temporarily:
>     
>     ```cisco
>     R1(config-line)# transport input ssh telnet
>     ```
>     
> 4. From a **new** window, test: `ssh -l admin <ip>` and confirm `show ssh`.
> 5. Switch to SSH only:
>     
>     ```cisco
>     R1(config-line)# transport input ssh
>     ```
>     
> 6. Test Telnet fails, SSH works. Then `write memory`.

---

### Scenario 6: Only the admin subnet may log in

**Goal:** Allow SSH only from `192.168.10.0/24` (admins). Block the user LAN `192.168.20.0/24`.

```mermaid
graph LR
    ADM["Admin PC<br/>192.168.10.100"] --- SW[Switch] --- R1["R1<br/>10.1.1.1 (Lo0)"]
    USR["User PC<br/>192.168.20.50"] --- SW
```

```cisco
R1(config)# ip access-list standard VTY-ACCESS
R1(config-std-nacl)# remark Only admin subnet may manage this device
R1(config-std-nacl)# permit 192.168.10.0 0.0.0.255
R1(config-std-nacl)# deny any log
R1(config-std-nacl)# exit
R1(config)# line vty 0 15
R1(config-line)# access-class VTY-ACCESS in
R1(config-line)# transport input ssh
R1(config-line)# login local
```

**Test:**

- Admin PC: `ssh -l admin 10.1.1.1` ✅ works.
- User PC: `ssh -l admin 10.1.1.1` ❌ `Connection refused by remote host` (the router sees the connection and rejects it at the line).

**Verify hits:**

```cisco
R1# show access-lists VTY-ACCESS
Standard IP access list VTY-ACCESS
    10 permit 192.168.10.0, wildcard bits 0.0.0.255 (24 matches)
    20 deny   any log (3 matches)
```

> [!important] Difference to remember
> 
> - **`access-class` deny** → TCP connection is reset: `Connection refused`.
> - **Interface ACL deny** → packets silently dropped (or ICMP unreachable): usually `Timed out`.

---

### Scenario 7: Hop from router to router to switch (sessions)

**Goal:** From the admin PC, SSH to R1, then jump to R2 and SW2 without disconnecting.

```mermaid
graph LR
    PC["Admin PC<br/>192.168.1.100"] --- R1["R1<br/>192.168.1.1 / 10.0.0.1"]
    R1 --- R2["R2<br/>10.0.0.2 / 172.16.0.1"]
    R2 --- SW2["SW2<br/>172.16.0.2"]
```

R2 needs a route back to the admin subnet:

```cisco
R2(config)# ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

SW2 needs `ip default-gateway 172.16.0.1`. All devices have SSH configured as in Scenario 3.

**Session workflow:**

```cisco
C:\> ssh -l admin 192.168.1.1
R1# ssh -l admin 10.0.0.2        ! R1 → R2
R2# ssh -l admin 172.16.0.2      ! R2 → SW2
SW2# 
  (Ctrl+Shift+6, x)              ! suspend, back to R2
R2#
  (Ctrl+Shift+6, x)              ! suspend, back to R1
R1# show sessions                ! shows outgoing sessions from R1
R1# resume 1                     ! return to R2
R2# exit                         ! log out of R2, back to R1
R1# exit                         ! disconnect from the PC session
```

> [!tip] Each device in the chain consumes **one VTY line**. Nested sessions are great for labs but, in production, prefer connecting **directly** to each device from a jump host.

---

### Scenario 8: "I can't SSH in!" (troubleshooting walkthrough)

**Symptom:** PC1 `ssh -l admin 192.168.1.1` → `Connection refused`.

Work **bottom-up**:

|#|Check|Command|Fix if bad|
|---|---|---|---|
|1|Layer 1/2: interface up?|`show ip interface brief`|`no shutdown`, fix cabling/VLAN|
|2|IP config & mask correct on both ends?|`show ip interface brief`, `ipconfig`|Re-address|
|3|Ping works?|`ping 192.168.1.1`|Fix routing/default gateway/ACL on path|
|4|SSH enabled & keys exist?|`show ip ssh`, `show crypto key mypubkey rsa`|Domain name + `crypto key generate rsa`|
|5|VTY allows SSH?|`show run|section line vty`|
|6|Local user exists & `login local`?|`show run|include username`|
|7|ACL on VTY blocking you?|`show run|include access-class`|
|8|All VTY lines busy?|`show users` / `show line`|`clear line vty X`|
|9|Interface ACL/firewall blocking TCP/22?|`show access-lists`|Permit `tcp any any eq 22`|

---

## 12. Troubleshooting

|Message / Symptom|Likely cause|Fix|
|---|---|---|
|`% Connection refused by remote host`|`transport input` doesn't allow that protocol; VTY ACL denied you; or all lines busy|Check `transport input`, `access-class`, `show users`|
|`% Connection timed out; remote host not responding`|No route, wrong IP, interface ACL dropping, device down|Ping, check routing & ACLs|
|`Password required, but none set`|`login` configured with no `password` on VTY|Add `password` or use `login local`|
|`% No password set` (after `enable`)|No `enable secret`|Configure `enable secret`|
|`% Authentication failed` / login loop with SSH|Username missing/typo or `login local` missing|Create user; set `login local`|
|`Please define a domain-name first.`|No `ip domain-name`|Add it, then generate keys|
|`Please define a hostname other than Router.`|Default hostname|Set `hostname`|
|SSH shows version **1.99**|No `ip ssh version 2`|Add it (needs ≥768-bit keys)|
|Switch reachable only from its own subnet|No `ip default-gateway`|Add it|
|SVI is down/down|No active port in that VLAN, or VLAN missing|Put an access/trunk port in the VLAN|
|Client: `no matching key exchange method`|Modern client vs old IOS|Upgrade IOS or use `-o KexAlgorithms=+...` temporarily|
|Locked out after `login block-for`|Quiet mode active|Wait it out, use the console|

---

## 13. Packet capture: what the attacker sees

Run Wireshark between the PC and the router while connecting:

- **Telnet (TCP 23):** _Follow TCP Stream_ shows **every keystroke in plain text**, including the line password and the `enable` password.
- **SSH (TCP 22):** After the key exchange you only see `Encrypted packet`. Username, password and commands are unreadable.

> [!success] Lab idea Do Scenario 1, capture the Telnet login, and read your password in Wireshark. You'll never want to use Telnet again.

---

## 14. Command cheat sheet

### Telnet (legacy)

```cisco
line vty 0 15
 password <pw>
 login
 transport input telnet
enable secret <pw>
```

### SSH (recommended)

```cisco
hostname <name>
ip domain-name <domain>
crypto key generate rsa modulus 2048
ip ssh version 2
username <user> privilege 15 secret <pw>
line vty 0 15
 login local
 transport input ssh
```

### Switch management IP

```cisco
interface vlan <id>
 ip address <ip> <mask>
 no shutdown
ip default-gateway <gw>
```

### Hardening

```cisco
line vty 0 15
 exec-timeout 5 0
 logging synchronous
 access-class <ACL> in
login block-for 120 attempts 3 within 60
service password-encryption
```

### Verification

```cisco
show ip ssh
show ssh
show users
show sessions
show line
show crypto key mypubkey rsa
show running-config | section line vty
```

### Client / session control

```cisco
telnet <ip> [port]
ssh -l <user> [-v 2] <ip>
Ctrl+Shift+6, x      ! suspend
resume <n>
disconnect <n>
exit
```

---

## 15. Exam tips

> [!tip] What the CCNA loves to ask
> 
> - **Ports:** Telnet = **TCP 23**, SSH = **TCP 22**.
> - **Which is secure?** SSH. Telnet sends everything in clear text.
> - **SSH prerequisites:** hostname, domain name, RSA keys, local user, `login local`, `transport input ssh`.
> - **Why `ip domain-name`?** The RSA key name is derived from hostname + domain.
> - **SSHv2** needs RSA modulus **≥ 768 bits** (1024+ commonly recommended, 2048 modern).
> - **`login` vs `login local`:** `login` = line password; `login local` = local username + password.
> - **`transport input ssh`:** the way to _disable Telnet_.
> - **`access-class`** on the VTY lines restricts management access; **`access-group`** is for interfaces.
> - **L2 switch management:** SVI IP + **`ip default-gateway`**.
> - **Out-of-band vs in-band:** console/AUX vs Telnet/SSH.
> - **Verifying:** `show ip ssh` (version), `show ssh` (sessions), `show users`.
> - **`show ip ssh` says 1.99?** Both v1 and v2 are accepted; configure `ip ssh version 2`.
> - **Telnet/SSH are Application layer (Layer 7)** protocols over **TCP**.
> - The VTY lines apply to **every** remote session; each session uses one line.

---

## 16. Practice questions

> [!question]- Q1. Which command allows only SSH connections on the VTY lines? `transport input ssh`

> [!question]- Q2. You enter `crypto key generate rsa` and get "Please define a domain-name first." What's missing? `ip domain-name <domain>` (and a non-default hostname).

> [!question]- Q3. A user can Telnet to a switch from the same subnet but not from another subnet. What is likely missing? `ip default-gateway <router-ip>` on the switch.

> [!question]- Q4. Which transport protocol and port does SSH use? TCP port 22.

> [!question]- Q5. How do you restrict VTY access to host 192.168.10.100 only? Standard ACL with `permit host 192.168.10.100`, then `line vty 0 15` → `access-class <ACL> in`.

> [!question]- Q6. What does `login local` do? Makes the line authenticate users against the local username database instead of a line password.

> [!question]- Q7. Which key combination suspends a Telnet/SSH session without ending it? Ctrl + Shift + 6, release, then x.

> [!question]- Q8. Telnet to a router works, but `enable` says "% No password set." Why? No `enable secret` / `enable password` is configured (VTY users can't enter privileged mode without one).

> [!question]- Q9. Which command shows SSH version and timeout settings? `show ip ssh`

> [!question]- Q10. What command removes RSA keys (and therefore disables SSH)? `crypto key zeroize rsa`

---

## 17. Lab checklist

- [ ] **Lab 1:** Telnet to a router with a line password (Scenario 1)
- [ ] **Lab 2:** Capture Telnet in Wireshark and read the password
- [ ] **Lab 3:** Telnet to a switch across subnets (Scenario 2)
- [ ] **Lab 4:** Configure SSHv2 on a router (Scenario 3)
- [ ] **Lab 5:** Configure SSHv2 on a switch (Scenario 4)
- [ ] **Lab 6:** Migrate Telnet → SSH and prove Telnet is refused (Scenario 5)
- [ ] **Lab 7:** Restrict SSH with `access-class` (Scenario 6)
- [ ] **Lab 8:** Hop R1 → R2 → SW2 with suspend/resume (Scenario 7)
- [ ] **Lab 9:** Break SSH 5 different ways and fix each (Scenario 8 table)
- [ ] **Lab 10:** Add `login block-for` and trigger it with wrong passwords
- [ ] **Flashcards:** Ports, prerequisites, `login` vs `login local`, `access-class`

---

## Related notes

- [[CCNA - Basic Device Configuration]]
- [[CCNA - Standard and Extended ACLs]]
- [[CCNA - VLANs and SVIs]]
- [[CCNA - Device Security (passwords, banners)]]
- [[CCNA - AAA, RADIUS and TACACS+]]
- [[CCNA - Syslog, NTP, SNMP]]