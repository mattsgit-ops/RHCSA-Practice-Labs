# Lab 01: Network Configuration

## Objective
Configure a persistent static IPv4 network configuration on a Red Hat Enterprise Linux system using the NetworkManager Text User Interface (nmtui).

## Environment
- OS: Red Hat Enterprise Linux
- Virtualization: Oracle VirtualBox
- Hostname: Node1
- Network Management: NetworkManager (nmtui)

## Requirements
- Configure a static IPv4 address with host ID 50.
- Netmask: `255.255.255.0` (/24).
- Default gateway with host ID 1.
- DNS server: `8.8.8.8`.
- DNS search domain: `example.local`.
- Hostname: `rhel-node1.example.com`.
- Configuration must persist across reboots.
- Changes must be active immediately.

## Step 1: Identify the Current Network Configuration

Before making changes, identify the existing network configuration.

Commands used:

```bash
ip addr
ip route
nmcli device status
```

## Step 2: Open NetworkManager TUI

Launch the NetworkManager Text User Interface:

```bash
nmtui
```

Select:

**Edit a connection**

Choose the default network connection associated with the active interface.

## Step 3: Configure IPv4 Settings

Change IPv4 Configuration from Automatic to Manual.

Enter the following settings (using the actual network identified in Step 1):

| Setting | Required value |
|---|---|
| IPv4 Address | Network address with host ID 50 |
| Prefix | 24 |
| Gateway | Network address with host ID 1 |
| DNS Servers | 8.8.8.8 |
| Search Domain | example.local |

Save the configuration.

## Step 4: Activate the Connection

Return to the main nmtui menu.

Select:

**Activate a connection**

Deactivate and reactivate the configured connection if necessary.

## Step 5: Configure the Hostname

Set the system hostname:

```bash
hostnamectl set-hostname rhel-node1.example.com
```

## Step 6: Verify Configuration

Run the following commands:

```bash
ip addr
ip route
nmcli device show
hostnamectl
```

Confirm that the correct IP address, gateway, DNS server, search domain, and hostname are configured.

## Verification Checklist

- [ ] Static IPv4 address configured.
- [ ] Subnet prefix set to /24.
- [ ] Default gateway configured.
- [ ] DNS server configured.
- [ ] DNS search domain configured.
- [ ] Hostname updated.
- [ ] Network configuration active.
- [ ] Configuration persists after reboot.

## Skills Practised
- NetworkManager Text User Interface (nmtui).
- Static IPv4 configuration.
- DNS configuration.
- Default gateway configuration.
- Hostname management.
- Network configuration verification.
