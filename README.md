# How to Create an Incident Ticket in ServiceNow

This guide explains how to create and manage an Incident ticket in
ServiceNow using a Personal Developer Instance (PDI).

------------------------------------------------------------------------

# Prerequisites

-   A ServiceNow Developer Account
-   A Personal Developer Instance (PDI)
-   Access to the Incident application

------------------------------------------------------------------------

# Step 1: Log In

1.  Open your ServiceNow instance.
2.  Sign in with your administrator or assigned user account.

------------------------------------------------------------------------

# Step 2: Open the Incident Module

In the left navigation panel:

**All → Incident → Create New**

Alternatively, type **Incident** into the Application Navigator and
select **Create New**.

------------------------------------------------------------------------

# Step 3: Complete the Incident Form

## Caller

Select the user reporting the issue.

Example:

    Abel Tuter

## Short Description

Enter a brief summary.

Example:

    User cannot log in to Windows.

## Description

Provide detailed information.

Example:

    User receives "Account Locked" after multiple failed login attempts.
    Unable to access corporate resources.

## Category

Choose the appropriate category.

Examples: - Hardware - Software - Network - Email - Access - Database

## Subcategory

Example:

    Password Reset

## Impact

Select the business impact.

-   High
-   Medium
-   Low

## Urgency

Select how quickly it needs attention.

-   High
-   Medium
-   Low

ServiceNow calculates the Priority from Impact and Urgency.

------------------------------------------------------------------------

# Step 4: Assign the Ticket

Choose an Assignment Group.

Examples: - Service Desk - Desktop Support - Network Team - Identity
Management

Optionally assign the incident to a specific technician.

------------------------------------------------------------------------

# Step 5: Save the Ticket

Click **Submit**.

ServiceNow creates an incident number similar to:

    INC0010001

------------------------------------------------------------------------

# Step 6: Work the Incident

Update fields as work progresses.

Typical lifecycle:

1.  New
2.  In Progress
3.  On Hold (if waiting)
4.  Resolved
5.  Closed

Document troubleshooting steps in **Work Notes**.

Examples: - Reset Active Directory password. - Unlocked user account. -
Verified VPN connectivity. - Cleared browser cache. - Restarted print
spooler.

Use **Additional Comments** for customer-facing updates.

------------------------------------------------------------------------

# Example Incident

## Short Description

    User cannot access Outlook.

## Description

    Employee reports Outlook continually prompts for credentials.
    Issue started this morning after password change.

Category:

    Email

Impact:

    Low

Urgency:

    Medium

Assignment Group:

    Service Desk

Resolution:

    Cleared cached credentials and restarted Outlook.
    Verified mailbox connectivity.
    Issue resolved.

------------------------------------------------------------------------

# Best Practices

-   Write clear, concise descriptions.
-   Record all troubleshooting steps.
-   Keep customers informed with updates.
-   Assign tickets to the correct support group.
-   Close tickets only after user confirmation.
-   Attach screenshots or logs when helpful.

------------------------------------------------------------------------

# Common Help Desk Scenarios

-   Password reset
-   Account unlock
-   MFA issues
-   VPN problems
-   Printer offline
-   Blue screen
-   Software installation
-   Outlook issues
-   Teams not launching
-   Wi-Fi connectivity
-   Shared drive access
-   New user onboarding

------------------------------------------------------------------------
