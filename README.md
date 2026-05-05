# Active Directory Integration With Okta

## Overview

This lab documents a hands-on identity and access management project where I integrated an on-premises Active Directory environment with Okta using the Okta AD Agent. The goal was to enable centralized identity management, user synchronization, and delegated authentication so users could sign in to Okta with their Active Directory credentials.

The project combined IAM configuration with troubleshooting. Beyond installing the agent, I had to resolve service-account issues, UPN formatting problems, import failures, and time synchronization drift that affected authentication stability.

## Objective

- integrate on-prem Active Directory with Okta
- synchronize directory users into Okta
- configure delegated authentication
- validate end-to-end identity flow
- document configuration issues and how they were resolved

## Environment

- Windows VM acting as the domain controller environment
- Active Directory domain: `marvel.local`
- Okta Developer account
- Okta AD Agent `v3.22.0`
- Active Directory Users and Computers
- Okta Admin Console
- Windows Services and Local Security Policy

## Skills Demonstrated

- Identity and Access Management
- Active Directory Administration
- Okta Configuration and Integration
- Delegated Authentication
- Directory Synchronization
- Troubleshooting and Root Cause Analysis
- User Lifecycle Foundations

## Architecture

- on-prem Windows / Active Directory environment
- Okta cloud tenant
- Okta AD Agent installed on the Windows VM
- AD service account used for directory access
- user import and profile mapping from AD into Okta

## Implementation Summary

1. Installed the Okta AD Agent on the Windows VM from the Okta Admin Console.
2. Authenticated the agent with Okta admin credentials and registered the `marvel.local` domain.
3. Configured the AD service account as `OktaService@marvel.local`.
4. Scoped synchronization to selected organizational units for users and groups.
5. Configured profile mapping and used User Principal Name as the Okta username format.
6. Ran an incremental import to bring Active Directory users into Okta.
7. Validated delegated authentication so users could authenticate with AD-backed credentials.

## Organizational Units In Scope

- Users
- Groups
- Domain Controllers

## Imported Users

- Barry Allen
- Clark Kent
- Diana Prince
- Bruce Wayne

## Delegated Authentication Flow

1. A user attempts to sign in to Okta.
2. Okta sends the authentication request to the Okta AD Agent.
3. The AD Agent communicates with Active Directory.
4. Active Directory validates the credentials.
5. Okta grants access if authentication succeeds.

## Troubleshooting Highlights

### 1. AD Agent Installation Failure

Issue:
`Failed to configure Update Client`

Resolution:
Removed leftover Okta AD Agent files from `Program Files (x86)\Okta\` and completed a clean reinstall.

### 2. Existing Agent Configuration Conflict

Issue:
An existing configuration could not be migrated cleanly.

Resolution:
Proceeded with a fresh installation and re-registered the agent with Okta.

### 3. Service Account Configuration Problem

Issue:
The agent required valid AD service account credentials with appropriate directory access.

Resolution:
Configured `OktaService@marvel.local` with the correct password and permissions.

### 4. Time Synchronization Drift

Issue:
Time mismatch between the VM and the domain environment caused authentication instability.

Why it mattered:
Kerberos is time-sensitive, so clock drift can break authentication and agent communication.

Resolution:
Synced system time with the domain controller and verified consistent time across the environment.

### 5. UPN And Username Formatting Errors

Issue:
Okta rejected usernames that were not in valid email-style format.

Example of incorrect format:
`bwayne@robertnoord500@gmail.onmicrosoft.com`

Resolution:
Updated AD logon names to valid UPNs such as `bwayne@marvel.local`.

### 6. Import Assignment Errors

Issue:
Some users failed to confirm during import.

Resolution:
Corrected the email and UPN format issues, then re-ran the import successfully.

## Key Configuration Decisions

### Active Directory As Profile Source

Set Active Directory as the primary profile source so AD remained the source of truth for user attributes.

### Delegated Authentication

Enabled delegated authentication in Okta so users authenticate with Active Directory credentials instead of Okta-managed passwords.

## Final Outcome

- successfully integrated Active Directory with Okta
- installed and registered the Okta AD Agent
- synchronized AD users into Okta
- enabled delegated authentication
- validated the identity flow end-to-end

## Screenshot Walkthrough

Add sanitized screenshots to `evidence/` using clear `okta-*` filenames before publishing. The strongest evidence set for this lab would be:

### 1. AD Agent Registration

Recommended file:
`okta-ad-agent-registration.png`

What it should show:
The Okta AD Agent installed and registered to the `marvel.local` domain.

### 2. OU Import Scope

Recommended file:
`okta-ou-selection.png`

What it should show:
The organizational units selected for synchronization, including the scoped import boundary.

### 3. Delegated Authentication Settings

Recommended file:
`okta-delegated-authentication.png`

What it should show:
The Okta configuration view where delegated authentication is enabled for the Active Directory integration.

### 4. Imported Users In Okta

Recommended file:
`okta-imported-users.png`

What it should show:
The imported Okta users that originated from Active Directory, such as Barry Allen, Clark Kent, Diana Prince, and Bruce Wayne.

### 5. Audit Or Directory Validation View

Recommended file:
`okta-directory-validation.png`

What it should show:
A directory, system-log, or validation view that helps prove the integration is functioning as expected.

### 6. Active Directory Source Objects

Recommended file:
`okta-ad-source-users.png`

What it should show:
The source users in Active Directory Users and Computers before or during sync.

## Why This Lab Matters

- demonstrates practical IAM integration work across cloud and on-prem identity systems
- shows that authentication problems often come from small configuration errors
- highlights the importance of service accounts, UPN hygiene, and time synchronization
- shows that identity engineering involves troubleshooting as much as setup

## Resume Bullet

Configured and deployed Okta Active Directory integration using the Okta AD Agent, enabling user synchronization and delegated authentication; troubleshot installation failures, time synchronization issues, and UPN formatting errors to successfully import and manage directory users.

## Next Improvements

- add screenshots for the AD Agent registration and health status
- add Active Directory Users and Computers screenshots showing the source accounts
- add one delegated-auth validation test case with a successful sign-in path
- extend the lab with app assignments and SSO testing
- add group-based access control and lifecycle management scenarios

## Notes

- this lab uses a test environment and non-production identities
- publish only sanitized screenshots and documentation
- add both Okta-side and AD-side screenshots before publishing if you want the portfolio story to show the full integration path
