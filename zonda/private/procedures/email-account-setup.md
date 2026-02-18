---
title: "Email Account Setup Procedure"
category: "procedures"
tags: ["procedure", "internal"]
date: "2025-01-10"
author: "IT Department"
department: "IT"
version: "1.0"
access_level: "private"
---

# Email Account Setup Procedure

## Purpose
This procedure provides IT staff with standardized steps for creating, configuring, and provisioning email accounts for new Zonda employees, ensuring consistent setup and appropriate access to company communication systems.

## Prerequisites
Before beginning email account setup, verify the following:
- Employee record created in HR information system
- Employee ID number assigned
- Department, job title, and manager information confirmed
- Start date verified and within five business days
- IT ticket created from HR onboarding workflow

## Naming Conventions

### Standard Format
Email addresses follow this format: firstname.lastname@zonda.com

**Examples:**
- John Smith: john.smith@zonda.com
- Sarah Johnson: sarah.johnson@zonda.com

### Duplicate Names
When duplicate names exist:
- First occurrence keeps standard format
- Subsequent occurrences add middle initial: firstname.middleinitial.lastname@zonda.com
- If still duplicate, add sequential number: firstname.lastname2@zonda.com

### Special Cases
- Hyphenated last names: Use full hyphenated name (mary.smith-jones@zonda.com)
- Preferred names: Use legal first name in email; display name can show preference
- Executives: May request shorter format (firstinitiallastname@zonda.com) with approval
- Contractors: Add contract identifier: firstname.lastname.ctr@zonda.com

## Account Creation Process

### Step 1: Access Microsoft 365 Admin Center
- Log in to admin.microsoft.com with administrative credentials
- Navigate to Users > Active Users section
- Click "Add a user" to begin account creation wizard

### Step 2: Basic Information
Enter required user information:
- First name (as it appears in HR system)
- Last name (as it appears in HR system)
- Display name (format: "Firstname Lastname")
- Username (email address following naming convention)
- Verify email address not already in use

### Step 3: Assign Product Licenses
Select appropriate license bundle based on role:

**Standard Employee Package:**
- Microsoft 365 E3 license (includes Exchange, Teams, Office apps)
- Enable Exchange Online mailbox (50 GB storage)
- Enable Microsoft Teams
- Enable OneDrive for Business (1 TB storage)
- Enable Office Online and desktop applications

**Manager/Leadership Package:**
- Microsoft 365 E5 license (includes advanced features)
- Enable Power BI Pro for reporting and analytics
- Enable Advanced Threat Protection
- Enable Audio Conferencing for Teams meetings

**Contractor Package:**
- Exchange Online Plan 1 (email only, 50 GB storage)
- Microsoft Teams (meetings and chat only, no Office apps)
- No OneDrive or advanced features

### Step 4: Configure Optional Settings
- Set password requirement: "Create password" or "Auto-generate password"
- Require password change at first sign-in: Enabled
- Add to mail-enabled security groups based on department
- Set usage location (United States for all Zonda employees)
- Enable multi-factor authentication requirement

### Step 5: Assign to Groups
Add user to appropriate distribution lists and security groups:

**All Employees:**
- all-employees@zonda.com (company-wide announcements)
- Department-specific list (engineering@zonda.com, sales@zonda.com, etc.)
- Office location list (chicago-office@zonda.com, austin-office@zonda.com, etc.)

**Role-Based Groups:**
- Managers: managers@zonda.com
- IT staff: it-team@zonda.com
- Finance: finance-team@zonda.com

**System Access Groups:**
- VPN Users (for remote access capability)
- Shared Mailbox Access (if required for role)
- Calendar Delegates (for executive assistants)

### Step 6: Mailbox Configuration
After account creation (allow 10-15 minutes for provisioning):

**Exchange Online Settings:**
- Set mailbox quota: 50 GB with 45 GB warning threshold
- Enable archive mailbox for compliance (50 GB additional storage)
- Configure retention policy: 7-year retention for all emails
- Set deleted items retention: 30 days
- Enable litigation hold for leadership roles
- Configure automatic reply settings (disabled by default)

**Outlook Configuration:**
- Set default time zone based on employee location
- Configure focused inbox (enabled by default)
- Set up email signature template in user's profile
- Enable conversation view for threaded messages
- Configure calendar sharing permissions (free/busy by default)

### Step 7: Mobile Device Setup
Configure mobile access policies:
- Enable ActiveSync for mobile devices
- Require device encryption
- Enforce PIN/passcode (minimum 6 characters)
- Allow remote wipe capability for security
- Set device inactivity timeout: 15 minutes

### Step 8: Additional Email Aliases
Create email aliases if required for role:
- Generic role-based aliases (sales@zonda.com forwarding to sales team)
- Department inquiry aliases (hr@zonda.com, support@zonda.com)
- Project-specific aliases for temporary initiatives

## Shared Mailbox Setup
For team mailboxes that multiple users need to access:

**Creation Steps:**
- Create shared mailbox in Exchange admin center
- Do not assign license (shared mailboxes under 50 GB require no license)
- Grant "Full Access" and "Send As" permissions to team members
- Configure automatic replies for acknowledgment of receipt
- Set up mailbox rules for automatic sorting or forwarding

**Common Shared Mailboxes:**
- info@zonda.com (general inquiries)
- support@zonda.com (customer support queue)
- orders@zonda.com (order processing)
- invoices@zonda.com (billing department)

## Email Signature Template
Configure automatic signature in Outlook:

```
[Full Name]
[Job Title]
Zonda | [Department Name]
Phone: [Direct Line] | Mobile: [Cell Number]
Email: [email address]
zonda.com

[Zonda Logo]

Confidentiality Notice: This email and any attachments are confidential and intended solely for the addressee. If you received this email in error, please notify the sender immediately and delete it.
```

## Testing and Verification

### Internal Testing
- Send test email from admin account to new user mailbox
- Verify email delivery within 5 minutes
- Test reply and forward functionality
- Confirm signature appears correctly in sent messages
- Verify distribution list memberships by sending test broadcast

### User Acceptance
- Provide login credentials to employee via secure method
- Walk through initial login and password change process
- Verify Outlook desktop client configuration
- Test mobile device setup on employee's phone
- Confirm access to shared mailboxes if applicable
- Review email best practices and company policies

## Delegation Setup
For executives requiring assistant access:

**Permissions to Grant:**
- Full mailbox access for reading all messages
- Send-as permission for sending emails on behalf of executive
- Send-on-behalf permission (shows "sent by assistant on behalf of executive")
- Calendar editing with full details visibility
- Delegate receives meeting requests and responses

## Documentation
Update IT asset management system with:
- Email address assigned to employee
- License type and cost allocation
- Group memberships and access levels
- Date of account creation and provisioning completion
- Initial password (securely stored, encrypted)
- Mobile devices registered to account

## Account Deactivation
Upon employee termination (separate procedure), email accounts converted to shared mailboxes for 90-day retention, then permanently deleted following data retention policy.
