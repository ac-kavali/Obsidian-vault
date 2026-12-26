# Syslog

## 1. Introduction to Syslog

### What is Syslog?

**Syslog** is a standard protocol and logging mechanism used to generate, store, and transmit messages about events occurring on network devices.

It helps network administrators monitor devices, troubleshoot problems, and detect unusual activity.

Examples of events:

- Interface going up or down.
- Failed login attempts.
- Routing protocol changes.
- Configuration changes.
- Hardware failures.
- System errors.

### How does Syslog work?

A network device generates a Syslog message whenever an event occurs.

The message can be:

- Displayed on the console.
    
- Stored locally in the device's logging buffer.
    
- Displayed on a connected terminal session.
    
- Sent to a remote Syslog server.
    

A **Syslog server** centrally collects messages from multiple network devices.

### Important terms

|Term|Meaning|
|---|---|
|Syslog client|Device generating and sending Syslog messages|
|Syslog server|Device or application receiving and storing messages|
|Syslog message|Information describing an event|
|Severity|Indicates the importance of a message|
|Facility|Identifies the source or category of a message|

### Syslog transport

- UDP port **514**: Commonly used for Syslog.
    
- TCP port 514: Can also be used.
    
- Syslog over TLS commonly uses TCP port **6514**.
    

For CCNA, remember UDP 514.

---

## 2. Syslog Message Format

A Cisco Syslog message can contain six main components.

### Mnemonic

**Some Tired Foxes Stole My Dinner**

|Mnemonic|Component|Description|
|---|---|---|
|Some|Sequence number|Identifies the order of messages|
|Tired|Timestamp|Indicates when the event occurred|
|Foxes|Facility|Identifies the source or subsystem|
|Stole|Severity|Indicates the importance of the event|
|My|Mnemonic|Short identifier describing the event|
|Dinner|Description|Provides details about the event|

### Example

```
%LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to down
```

Breaking it down:

| Component   | Value                                               |
| ----------- | --------------------------------------------------- |
| Facility    | LINK                                                |
| Severity    | 3                                                   |
| Mnemonic    | UPDOWN                                              |
| Description | Interface GigabitEthernet0/0, changed state to down |

Notice that this example does not contain a sequence number or timestamp.

These fields are optional depending on the device configuration.

### General Cisco Syslog structure

```
[Sequence number] [Timestamp] %FACILITY-SEVERITY-MNEMONIC: Description
```

**Important:**
- `%` marks the beginning of the standard Cisco message identifier.
- The severity is represented by a number from 0 to 7.
- The mnemonic identifies the specific event.
- The description provides additional information.

---

## 3. Syslog Severity Levels

Syslog defines eight severity levels, from 0 to 7.

**Lower number = Higher severity.**

### Mnemonic

**Every Awesome Cisco Engineer Will Need Icecream Daily**

|Mnemonic|Level|Severity|Meaning|
|---|---|---|---|
|Every|0|Emergencies|System is unusable|
|Awesome|1|Alerts|Immediate action required|
|Cisco|2|Critical|Critical conditions|
|Engineer|3|Errors|Error conditions|
|Will|4|Warnings|Warning conditions|
|Need|5|Notifications|Normal but significant conditions|
|Icecream|6|Informational|Informational messages|
|Daily|7|Debugging|Debugging messages|

### Understanding severity filtering

When configuring a logging destination, you can specify a severity threshold.

The device sends or displays messages at that severity level **and all more severe levels**.

For example:

```
R1(config)# logging console warnings
```

This allows messages with severity:

- 0 – Emergencies
- 1 – Alerts
- 2 – Critical
- 3 – Errors
- 4 – Warnings

It does NOT display levels 5, 6, or 7.

### Important examples

|Configured level|Messages displayed|
|---|---|
|0|Only 0|
|3|0, 1, 2, 3|
|4|0, 1, 2, 3, 4|
|6|0, 1, 2, 3, 4, 5, 6|
|7|All messages|

**Exam tip:** A lower severity number means a more serious event, not a less serious one.

---

## 4. Logging Locations and Destinations

Cisco devices can send Syslog messages to different destinations.

### 4.1 Console

Messages are displayed directly on the device's console connection.

Useful when:

- Configuring a device through a console cable.
- Troubleshooting during initial setup.
- Monitoring events locally.

Configuration:

```
R1(config)# logging console warnings
```

Disable console logging:

```
R1(config)# no logging console
```

### 4.2 Logging Buffer

Messages are stored in the device's RAM.

Useful when:

- You want to inspect previous events.
    
- You don't have a Syslog server.
    
- You need to troubleshoot after an event has occurred.
    

Configuration:

```
R1(config)# logging buffered 16384
```

Set the severity threshold:

```
R1(config)# logging buffered 16384 warnings
```

Display stored messages:

```
R1# show logging
```

**Important:**

- The buffer uses RAM.
    
- Messages can disappear after a device reload.
    
- The buffer has a limited capacity.
    
- Older messages may be overwritten when the buffer becomes full.
    

### 4.3 Terminal Monitor

Displays logging messages on a remote terminal session, such as an SSH or Telnet connection.

Useful when:

- You connect remotely to a router.
    
- You want to see events without using a physical console connection.
    

Configuration:

```
R1# terminal monitor
```

Disable it:

```
R1# terminal no monitor
```

**Important:** Terminal monitoring is configured from privileged EXEC mode and applies to the current terminal session.

### 4.4 Remote Syslog Server

Messages are transmitted to an external Syslog server.

Useful when:

- Monitoring multiple network devices.
    
- Centralizing logs.
    
- Keeping logs outside the network device.
    
- Performing security monitoring and incident investigation.
    

Example configuration:

```
R1(config)# logging host 192.168.1.100
R1(config)# logging trap warnings
```

Here:

- `logging host` specifies the remote Syslog server.
    
- `logging trap` specifies the maximum severity level sent to the remote server.
    

---

## 5. Terminal Monitor

### What is Terminal Monitor?

By default, messages are not automatically displayed on remote SSH or Telnet terminal sessions.

The command `terminal monitor` enables the display of logging messages on the current remote terminal session.

Example:

```
R1# ssh -l admin 192.168.1.1
R1# terminal monitor
```

Now, Syslog messages can appear in the SSH terminal.

To disable:

```
R1# terminal no monitor
```

### Important distinction

| Command               | Purpose                                                      |
| --------------------- | ------------------------------------------------------------ |
| `logging console`     | Controls messages sent to the console                        |
| `logging buffered`    | Controls messages stored in RAM                              |
| `logging monitor`     | Configures the severity threshold for terminal monitoring    |
| `terminal monitor`    | Enables monitoring on the current terminal session           |
| `terminal no monitor` | Disables monitoring on the current terminal session          |
| `logging host`        | Specifies a remote Syslog server                             |
| `logging trap`        | Configures the severity threshold for remote Syslog messages |

**Remember:** `logging monitor` and `terminal monitor` are different commands.

---

## 6. Why Might Syslog Messages Differ Between Devices?

Two Cisco devices might not display exactly the same logging messages, even when they experience similar events.

Possible reasons:

### 6.1 Different logging configurations

Devices may have different severity thresholds.

For example:

- R1 displays levels 0–7.
    
- R2 displays levels 0–4.
    

Therefore, R2 will not display informational or debugging messages.

### 6.2 Different logging destinations

A message might be:

- Displayed on the console of R1.
    
- Stored in the buffer of R2.
    
- Sent to a remote server by R3.
    
- Not displayed on an SSH session because terminal monitoring is disabled.
    

### 6.3 Different timestamps and sequence numbers

Devices may have different:

- Clock settings.
    
- Time zones.
    
- NTP synchronization.
    
- Sequence number configurations.
    

Consequently, their timestamps and sequence numbers may differ.

### 6.4 Different hardware and IOS versions

Different Cisco devices or IOS versions may generate different messages or mnemonics for similar events.

### 6.5 Debugging configuration

Debugging messages (severity 7) are only generated when the relevant debugging functions are enabled.

For example:

```
R1# debug ip ospf events
```

Disable debugging:

```
R1# undebug all
```

**Important:** Debugging can generate a large amount of output and consume device resources.

---

## 7. Useful Cisco Commands

| Command                           | Purpose                                             |
| --------------------------------- | --------------------------------------------------- |
| `show logging`                    | Display logging configuration and buffered messages |
| `logging console`                 | Configure console logging                           |
| `logging buffered`                | Configure buffer logging                            |
| `logging monitor`                 | Configure terminal monitor severity                 |
| `terminal monitor`                | Enable logging on the current remote terminal       |
| `terminal no monitor`             | Disable logging on the current remote terminal      |
| `logging host IP`                 | Configure a remote Syslog server                    |
| `logging trap`                    | Configure remote Syslog severity threshold          |
| `service timestamps log datetime` | Add date and time to logging messages               |
| `debug ...`                       | Enable debugging for a specific feature             |
| `undebug all`                     | Disable all active debugging                        |

---

# 8. CCNA Preparation Questions

Try answering these questions without looking at the documentation.

## Section A – Fundamentals

**Q1.** What is the primary purpose of Syslog?

**Q2.** What is the default UDP port commonly associated with Syslog?

**Q3.** What is the difference between a Syslog client and a Syslog server?

**Q4.** Which Syslog component identifies the source or subsystem responsible for generating a message?

**Q5.** What does the mnemonic in a Syslog message represent?

## Section B – Message Format

**Q6.** Using the mnemonic "Some Tired Foxes Stole My Dinner", identify the six components of a Syslog message.

**Q7.** In the following message, identify the facility, severity, mnemonic, and description:

```
%LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down
```

**Q8.** Are sequence numbers and timestamps always present in Syslog messages?

## Section C – Severity Levels

**Q9.** Which severity level represents the most critical condition?

**Q10.** Which severity level represents debugging messages?

**Q11.** What is the severity level of a warning?

**Q12.** A device is configured with:

```
R1(config)# logging console 4
```

Which severity levels will be displayed?

**Q13.** A device is configured with severity level 3. Will it display informational messages?

**Q14.** Which is more severe: level 2 or level 5?

## Section D – Logging Destinations

**Q15.** Which logging destination stores messages in RAM?

**Q16.** Which command displays previously stored buffered logging messages?

**Q17.** Which command enables Syslog messages to appear in an SSH terminal session?

**Q18.** What is the difference between `logging monitor` and `terminal monitor`?

**Q19.** Which command specifies the IP address of a remote Syslog server?

**Q20.** What happens to buffered messages after a device reload?

## Section E – Exam Scenarios

**Q21.** An administrator connects to a router using SSH but cannot see Syslog messages appearing in the terminal. Which command should the administrator enter?

**Q22.** An administrator wants to store Syslog messages locally in RAM and inspect them later. Which logging destination should be configured?

**Q23.** R1 displays severity levels 0–7, while R2 displays only levels 0–4. Will both devices display informational messages? Explain.

**Q24.** An administrator wants to send only warnings and more severe messages to a remote Syslog server. Which command should be used?

**Q25.** Why might two Cisco devices generate different Syslog messages for similar events?

---

# 9. Answer Key

<details> <summary>Section A – Fundamentals</summary>

1. Monitoring events and recording system messages.
    
2. UDP 514.
    
3. The client generates/sends messages; the server receives and stores them.
    
4. Facility.
    
5. A short identifier describing the event.
    

</details>

<details> <summary>Section B – Message Format</summary>

6. Sequence number, Timestamp, Facility, Severity, Mnemonic, Description.
    
7. Facility: LINK; Severity: 3; Mnemonic: UPDOWN; Description: Interface GigabitEthernet0/1, changed state to down.
    
8. No. They depend on the device configuration.
    

</details>

<details> <summary>Section C – Severity Levels</summary>

9. Level 0 – Emergencies.
    
10. Level 7 – Debugging.
    
11. Level 4 – Warnings.
    
12. Levels 0, 1, 2, 3, and 4.
    
13. No. Informational is level 6.
    
14. Level 2.
    

</details>

<details> <summary>Section D – Logging Destinations</summary>

15. Logging buffer.
    
16. `show logging`.
    
17. `terminal monitor`.
    
18. `logging monitor` configures the severity threshold; `terminal monitor` enables logging on the current remote terminal session.
    
19. `logging host IP-address`.
    
20. They are normally lost because RAM is volatile.
    

</details>

<details> <summary>Section E – Exam Scenarios</summary>

21. `terminal monitor`.
    
22. Logging buffer (`logging buffered`).
    
23. No. R1 displays informational messages (level 6), but R2 does not.
    
24. `logging trap warnings`.
    
25. Different IOS versions, hardware, configurations, logging thresholds, and enabled debugging features.
    

</details>

---

## Quick Revision – Memorize These

|Topic|What to remember|
|---|---|
|Syslog UDP port|514|
|Syslog message format|Sequence, Timestamp, Facility, Severity, Mnemonic, Description|
|Severity range|0–7|
|Most severe|0 – Emergencies|
|Least severe|7 – Debugging|
|Console|Local console output|
|Buffer|Stores messages in RAM|
|Monitor|Remote terminal output|
|Syslog server|Remote centralized logging|
|`terminal monitor`|Enables remote terminal logging|
|`show logging`|Displays logging information|

**CCNA priority:** Understand Syslog architecture, message format, severity levels, and logging destinations. Recognize the basic configuration commands, but don't waste time memorizing advanced Syslog configuration.