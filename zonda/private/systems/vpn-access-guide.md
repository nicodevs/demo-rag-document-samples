---
title: "VPN Access Guide"
category: "systems"
tags: ["system", "software"]
date: "2025-01-10"
author: "IT Department"
department: "IT"
version: "1.0"
access_level: "private"
---

# VPN Access Guide

## Overview

Zonda uses **Cisco AnyConnect VPN** to provide secure remote access to internal company resources. The Virtual Private Network (VPN) creates an encrypted connection between your device and the company network, allowing you to access systems and files as if you were in the office. This guide covers setup, usage, and troubleshooting.

## VPN Purpose and Requirements

### When VPN is Required

**Mandatory VPN Use For:**

- Accessing internal file servers and databases
- Connecting to internal applications and tools
- Remote Desktop/VDI connections
- Accessing on-premise systems
- Retrieving files from internal shared drives
- Using internal development and testing environments
- Accessing administrative systems and portals

### When VPN is Not Required

**Cloud Services Accessible Without VPN:**

- Gmail and Google Workspace
- Salesforce CRM
- Asana project management
- Slack communications
- Zoom video conferencing
- Most SaaS applications
- Company intranet portal

**Note:** While VPN is not required for cloud services, it provides additional security and is recommended when using public Wi-Fi.

## Installation and Setup

### System Requirements

**Supported Operating Systems:**

- Windows 10 and 11
- macOS 11 (Big Sur) and later
- iOS 14 and later
- Android 10 and later
- Linux (Ubuntu, Fedora, RHEL)

**Hardware Requirements:**

- Minimum 4GB RAM
- 500MB free disk space
- Active internet connection
- Administrative rights for installation (desktop only)

### Desktop Installation

**Windows Installation:**

1. Open IT Service Portal at helpdesk.zonda.com
2. Navigate to "Software Downloads"
3. Download "Cisco AnyConnect VPN Client for Windows"
4. Run installer (right-click, "Run as administrator")
5. Follow installation wizard
6. Restart computer when prompted

**macOS Installation:**

1. Download VPN client from IT Service Portal
2. Open downloaded .dmg file
3. Double-click installer package
4. Follow installation prompts
5. Enter Mac password when requested
6. Allow system extension in Security & Privacy settings
7. Restart if prompted

**Linux Installation:**

1. Download appropriate package (.deb or .rpm)
2. Open terminal
3. Install package using package manager
4. Follow command-line prompts
5. Configure network settings as instructed

### Mobile Installation

**iOS Setup:**

1. Open App Store
2. Search for "Cisco AnyConnect"
3. Install app
4. Open app and add new connection
5. Enter VPN server: vpn.zonda.com
6. Save connection profile

**Android Setup:**

1. Open Google Play Store
2. Search for "Cisco AnyConnect"
3. Install app
4. Open app and configure connection
5. Server address: vpn.zonda.com
6. Save connection

## Initial Configuration

### First-Time Setup

**Desktop Configuration:**

1. Launch Cisco AnyConnect application
2. VPN server should auto-populate: vpn.zonda.com
3. If not, manually enter: vpn.zonda.com
4. Click "Connect"
5. Enter your credentials when prompted

**Login Credentials:**

- **Username:** Your Zonda email address (firstname.lastname@zonda.com)
- **Password:** Your network password
- **Second Password/Token:** Multi-factor authentication code

### Multi-Factor Authentication

**MFA Requirements:**

VPN access requires two-factor authentication:

1. Enter username and password
2. Approve push notification on mobile device, OR
3. Enter 6-digit code from authenticator app

**Supported MFA Methods:**

- **Duo Mobile Push:** Preferred method (approve notification on phone)
- **Duo Mobile App Code:** 6-digit code from Duo app
- **Phone Call:** Automated call to registered number
- **SMS Code:** Text message with one-time code (backup only)

**Setting Up MFA:**

1. Enroll in Duo during first VPN connection
2. Download Duo Mobile app
3. Scan QR code to link device
4. Test authentication method
5. Configure backup authentication method

## Connecting to VPN

### Desktop Connection

**Standard Connection:**

1. Open Cisco AnyConnect
2. Verify server address: vpn.zonda.com
3. Click "Connect" button
4. Enter username (email address)
5. Enter password
6. Complete MFA authentication
7. Wait for "Connected" status
8. Green lock icon indicates active connection

**Connection Confirmation:**

- Notification appears when connected
- System tray/menu bar icon turns green
- "Connected to vpn.zonda.com" message displayed
- Statistics show data transferred

### Mobile Connection

**Connecting on Mobile:**

1. Open Cisco AnyConnect app
2. Tap VPN connection toggle
3. Enter credentials if prompted
4. Complete MFA on another device or via code
5. Connection established
6. VPN icon appears in status bar

**Always-On VPN (Optional):**

- Enable in iOS Settings > VPN
- VPN automatically connects when needed
- Recommended for frequent remote workers

## Using the VPN

### Connection Best Practices

**General Guidelines:**

- Connect VPN before accessing internal resources
- Keep VPN connected for entire remote work session
- Disconnect when finished to free resources
- Avoid frequent connect/disconnect cycles
- Report connection issues immediately

### Split Tunneling

**What is Split Tunneling:**

Zonda VPN uses split tunneling, which means:

- Only traffic to internal resources routes through VPN
- Internet browsing goes directly to websites
- Faster performance for general browsing
- Company resources remain secure

**Split Tunnel Behavior:**

- Google searches: Direct internet connection
- Internal file server: Through VPN tunnel
- Salesforce: Direct internet connection
- Internal application server: Through VPN tunnel

### Bandwidth Considerations

**VPN Impact:**

- Minimal impact on cloud service performance
- Internal file transfers may be slower than in-office
- Video calls to internet services unaffected
- Large file downloads from internal servers may take longer

**Optimization Tips:**

- Avoid large file transfers during peak hours (9 AM - 5 PM)
- Use overnight syncs for large datasets
- Compress files before transferring
- Stream video from cloud when possible

## Disconnecting from VPN

### Proper Disconnect Procedure

**Desktop Disconnect:**

1. Open Cisco AnyConnect window
2. Click "Disconnect" button
3. Wait for "Disconnected" confirmation
4. Close AnyConnect window (optional)

**Mobile Disconnect:**

1. Open Cisco AnyConnect app
2. Tap toggle to disconnect
3. Confirm disconnection
4. VPN icon disappears from status bar

**Automatic Disconnect:**

VPN automatically disconnects when:

- Computer goes to sleep (desktop)
- No activity for 12 hours
- Network connection lost and not restored
- User logs out of device

## Connection Profiles

### Standard Profile

**Default Profile (All Users):**

- Server: vpn.zonda.com
- Access to: All standard internal resources
- MFA: Required
- Session timeout: 12 hours

### Specialized Profiles

**IT Administrator Profile:**

- Enhanced access to administrative systems
- Additional security requirements
- Shorter session timeout (4 hours)
- Request access via IT Help Desk

**Developer Profile:**

- Access to development and testing environments
- Extended session duration
- Available to Engineering department
- Request via department manager

## Security Considerations

### VPN Security Policies

**User Responsibilities:**

- Never share VPN credentials
- Lock computer when stepping away
- Use VPN on trusted networks only
- Report lost or stolen devices immediately
- Keep VPN client updated

**Prohibited Activities:**

- Sharing VPN access with family or friends
- Bypassing VPN security controls
- Installing unauthorized VPN clients
- Using VPN for personal activities
- Connecting from prohibited countries

### Device Security Requirements

**Required Security Measures:**

- Endpoint protection (antivirus) installed and updated
- Operating system updates current
- Screen lock enabled (max 5-minute timeout)
- Full disk encryption enabled
- Strong password/PIN configured

**Company Device Compliance:**

- IT-managed devices meet requirements automatically
- Regular compliance scans performed
- Non-compliant devices may be blocked from VPN
- Contact IT to resolve compliance issues

## Public Wi-Fi Usage

### Enhanced Security on Public Networks

**When Using Public Wi-Fi:**

Always connect to VPN before:

- Accessing any company resources
- Opening email
- Entering credentials
- Transferring sensitive data

**Additional Precautions:**

- Verify Wi-Fi network name before connecting
- Avoid networks without passwords
- Disable automatic Wi-Fi connection
- Use VPN for all activity, not just company resources
- Enable firewall on your device

### Travel Considerations

**International Travel:**

- VPN access may be restricted in certain countries
- Notify IT before international travel
- Some countries block VPN connections
- Alternative access methods may be available
- Contact IT Security for travel advisories

**Airport and Hotel Wi-Fi:**

- Never trust public networks for sensitive data
- Always use VPN
- Consider mobile hotspot as alternative
- Avoid financial transactions even with VPN
- Report suspicious network behavior

## Troubleshooting

### Common Connection Issues

**Cannot Connect - Invalid Credentials:**

- Verify username is full email address
- Check password (same as email password)
- Ensure caps lock is off
- Reset password if needed via password portal
- Contact IT if password reset doesn't work

**Connection Times Out:**

- Check internet connectivity
- Try different network if available
- Restart VPN client
- Restart computer
- Contact IT Help Desk

**MFA Failures:**

- Ensure time sync is correct on device
- Check for Duo Mobile notifications
- Verify mobile device has connectivity
- Try backup authentication method
- Contact IT to reset MFA enrollment

**Already Connected Error:**

- Disconnect existing connection first
- Restart VPN client
- Reboot computer if issue persists
- Check for multiple VPN clients installed

### Performance Issues

**Slow Connection:**

- Run speed test at speedtest.net
- Disconnect and reconnect VPN
- Try connecting during off-peak hours
- Close unnecessary applications
- Check for bandwidth-heavy activities

**Frequent Disconnects:**

- Check Wi-Fi signal strength
- Try wired Ethernet if available
- Update VPN client to latest version
- Disable power-saving settings for network adapter
- Contact IT if issue persists

**Cannot Access Resources While Connected:**

- Verify VPN status shows "Connected"
- Check that you're accessing internal URLs correctly
- Confirm you have permission to access resource
- Try accessing different internal resource
- Contact resource owner or IT

### Error Messages

**Common Errors and Solutions:**

**"AnyConnect was unable to establish a connection"**
- Cause: Network connectivity issue
- Solution: Check internet connection, restart router

**"Connection attempt failed"**
- Cause: Server unreachable or maintenance
- Solution: Wait 5 minutes and retry, check status page

**"Login failed"**
- Cause: Invalid credentials or MFA failure
- Solution: Verify credentials, check MFA device

**"Not enough resources available"**
- Cause: VPN server capacity reached
- Solution: Wait and retry, contact IT if urgent

**"Unable to contact VPN server"**
- Cause: DNS or network issue
- Solution: Try using IP address instead of hostname, restart network

## Advanced Features

### VPN Client Settings

**Configurable Options:**

- Auto-connect on startup
- Auto-reconnect on network change
- Connection notifications
- Statistics and logging
- Certificate management

**Recommended Settings:**

- Block connections without VPN: Disabled (not required)
- Allow local network access: Enabled
- Auto-update: Enabled
- Start before logon: Disabled (personal devices)

### Logs and Diagnostics

**Generating Diagnostic Logs:**

When contacting IT support:

1. Open AnyConnect
2. Click gear icon (settings)
3. Select "Diagnostics"
4. Click "Generate Log"
5. Save log file
6. Attach to help desk ticket

**Log Location:**

- Windows: C:\ProgramData\Cisco\Cisco AnyConnect\Logs
- macOS: /opt/cisco/anyconnect/logs
- Include logs when reporting issues

## VPN Alternatives

### When VPN is Not Available

**Alternative Access Methods:**

- **Cloud Services:** Continue using SaaS applications
- **Remote Desktop Gateway:** Access specific workstations
- **Backup VPN:** Secondary VPN server for emergencies
- **Mobile Hotspot:** Alternative to problematic Wi-Fi

**Emergency Access:**

For critical system access when VPN is down:

1. Contact IT Help Desk immediately
2. Verify your identity
3. IT may provision temporary alternative access
4. Document what resources you need
5. Follow all security protocols

## Mobile-Specific Features

### iOS VPN Features

**iOS-Specific Options:**

- Per-app VPN (connects only when specific apps open)
- On-demand VPN (connects when needed automatically)
- Network extension compatibility
- Integration with iOS settings

**iOS Configuration:**

- Configure in Settings > General > VPN
- Enable "Connect On Demand" for automatic connection
- Add to Control Center for quick access

### Android VPN Features

**Android-Specific Options:**

- Always-on VPN setting
- Block connections without VPN
- App-based routing
- Network monitoring

**Android Configuration:**

- Configure in Settings > Network > VPN
- Enable "Always-on VPN" for persistent connection
- Recommended for company-owned devices

## Compliance and Monitoring

### VPN Usage Monitoring

**What is Monitored:**

- Connection times and duration
- Resources accessed
- Bandwidth usage
- Security compliance
- Failed connection attempts

**Monitoring Purpose:**

- Ensure security compliance
- Troubleshoot connection issues
- Capacity planning
- Detect unauthorized access attempts
- Audit compliance

**Privacy:**

- Specific web browsing not monitored
- Personal data not collected
- Monitoring focused on security and performance
- Data handled per company privacy policy

## Support and Resources

### Getting Help

**IT Help Desk:**

- Email: helpdesk@zonda.com
- Phone: Extension 7100 or direct line on portal
- Hours: Monday-Friday, 7 AM - 7 PM EST
- Emergency: 24/7 on-call support for critical issues

**Self-Service Resources:**

- VPN status page: status.zonda.com
- Knowledge base articles on IT portal
- Video tutorials for setup and troubleshooting
- FAQ section with common issues

**Escalation:**

- Standard issues: Help desk ticket
- Urgent issues: Call help desk directly
- Security concerns: Contact security@zonda.com immediately
- After-hours critical: Use emergency contact number

### Training Resources

**Available Training:**

- New employee VPN orientation
- Remote work security best practices webinar
- Quarterly VPN and security training
- One-on-one sessions available by appointment

**Documentation:**

- Quick start guide (PDF)
- Video walkthroughs for each platform
- Troubleshooting flowcharts
- Mobile setup guides

## Maintenance and Updates

### Scheduled Maintenance

**Maintenance Windows:**

- Monthly: Second Saturday, 2 AM - 6 AM EST
- Emergency maintenance: As needed with notification
- Users disconnected during maintenance
- Notification sent 48 hours in advance

**During Maintenance:**

- VPN access unavailable
- Plan work accordingly
- Cloud services remain accessible
- Emergency access available if critical

### VPN Client Updates

**Update Process:**

- Automatic updates enabled by default
- Notification when update available
- Install updates promptly for security
- Restart may be required
- IT can push critical updates remotely

**Update Requirements:**

- Updates mandatory for security patches
- Users have 7 days to install standard updates
- Critical updates enforced immediately
- Non-compliant clients blocked from connection

## Best Practices Summary

### Daily VPN Usage

**Morning Routine:**

1. Connect to VPN when starting work
2. Verify connection successful
3. Test access to key resources
4. Keep connected throughout workday

**Evening Routine:**

1. Save all work before disconnecting
2. Disconnect from VPN
3. Shut down or sleep computer
4. Report any issues experienced

### Remote Work Tips

- Establish reliable home network
- Use wired connection when possible
- Position near Wi-Fi router if using wireless
- Close VPN-heavy applications when not needed
- Communicate availability to team
- Test VPN connection before important meetings requiring internal resources

For questions or issues with VPN access, contact the IT Help Desk at helpdesk@zonda.com or extension 7100.
