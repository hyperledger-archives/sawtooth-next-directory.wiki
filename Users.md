# Users

## Signup

### REST API

| Path         | Method  |
| ------------ |:-------:|
| /api/users   | POST    |

### Request Data Fields

| Field         | Type          | Validation  |
| ------------- |:-------------:| -----------:|
| username      | string        |             |
| password      | string        |             |
| name          | string        |             |
| email         | string        |             |
| manager       | string        |             |
| metadata      | string        |             |

### Response Data Fields

| Field         | Type          |
| ------------- |:-------------:|
| authorization | string        |
| user          | object        |

### User Object

| Field         | Type          |
| ------------- |:-------------:|
| id            | hexidecimal (33-byte) |
| username      | string        |
| name          | string        |
| ownerOf       | array         |
| managerOf     | array        |
| memberOf      | array        |
| proposals     | array        |


# Users

## Data Fields

## User Type
* SysAdmin
* Users with approval ability
* Internal Users (by Internal email domain or Identity Provider info or Role?)
* External Users (non-internal email or Identity Provider info or Role?)
(No T-Mobile use case for Internal vs External)
* Service Account (Application)
* Device

## Just In Time Access
## Just Enough Access


### Email

Until the app has other methods of notifications (e.g. SMS or Push notifications to a mobile app),
email will need to be a required data field?
Require Uniqueness

* Secondary Email (allow external addresses?)

## Username - required

Allow configuration of username === email

(or disable username and use email as username)

### Name

We want to be able to search by name

Change to first name and last name fields? (Probably, so we can show Last, First format where desired without guessing about spaces.


### Password

Add complexity requirements (configurable)
Expiration policy (configurable)

Required if local auth is configured. Not required if an Authentication provider is configured (e.g. OAUTH providers) (T-Mobile against Azure AD (Corp) and LDAP (GSM1900) and local))

### Source of Truth
De-duplication and/or merge based on unique data
* Email
* SAM account name
* Define conflict resolution and unique identifiers


### Manager

Should be required, except for the CEO?
(Not Required)
(Orphan Report)

Can be delegated or re-assigned (e.g. manager in directory does not reflect reality).

Circular reference check (don't allow circular reference)

Multiple Managers? (NO)

Multi-Party Approval
* Added to a Role (only based on Role Owners)
* Access Reauthorization (both Role Owners and User Managers) (T-Mobile configuration)
(T-Mobile should require Manager + Top of hierarchy (CEO) designation)
(T-Mobile CEO reauthorized how?)


### User Type

Should there be different user types?

Internal / External (No T-Mobile Use Case)

Determine by email domain?

e.g. Inside organization (employees) and outside organization (contractors & vendors)
Outside org cannot have direct reports, own or admin objects, or approve proposals

Individual Contributor (no direct reports)

IC + Asset Owner (approvals)

Manager (has direct reports)

Manager + Asset Owner

Board Members?

Identify Peers?

Identity Teams?

Identify Groups?

User Status:

Enrolled

Stub (Add stub to Roles prior to existence in Identity Provider)

Pending Enrollment (Verify Email, First Auth)

Deleted
Successor if have direct reports
Successor if sole role owner
Their Manager as default successor


Active / Inactive
On Vacation? (temporary Inactive) - return date

Turn On Delegation
Explicit Delegation
No Implicit Delegation



--------
### Other fields options:

Title

Department

Telephone

Mobile

Mobile Notifications (configurable)

------
## Actions

### Create User

1. Users come from an Identity Provider (T-Mobile)

2. Users will be created by a SysAdmin (T-Mobile)

3. Users are created (invited) by their Manager
Upstream can invite users and assign a descendent as Manager

4. Users sign up and select their Manager (NO)

## Conflict Resolution

SysAdmin screen?


-----
1. Identity Provider

Do users have all required data?

Do users always have a manager?

Should users receive a welcome email? (email templates!)
(Configuration)

2. Invitations

Should invitations be approved?
(Configuration)

Should all users be able to create invitations? (external users should not)

Should a user be able to select a descendent to be a manager?

Should there by a SysAdmin role?

Email confirmed by invitation code

Don't create the user until user accepts invitation? 

Or mark them as pending enrollment so they can be assigned as a manager?

First user (configuration mode / sysadmin)?

3. Self-Create

Allowed? 

First user (configuration mode / sysadmin)?

Select Manager?

Internal only (by email domain)?

## Login

1. Identity Auth (e.g. OAUTH, Active Directory)

2. Password Login

Login via Username or Email? (YES)
Allow both? (YES)
Config username == email (Config)

3. Two-Factor Authentication Options?
(Generic use case plugins - later versions)

----
Remember me? (auth expiration?)
(configuration - time expiration - 30 minutes default)

Logout

Forgot Password (if has password)

Forgot Username (if has username)

IP address restrictions? (NO)

(outside scope, do at network/systems level?)

New device confirmation? (Email or 2FA)

Email notifications of logins? failures? new devices?
(later versions)

Account lock-out
(later versions)

On-chain login history



## Account Management

Change Password (if has local password)
(configurable) (e.g. no service account password changes)

Login History (Date/IP/Device/Location?)

Login Failures

Active Sessions

Deactivate Sessions

Deactivate Devices


Temporary Delegation (Vacation)

Permanent Delegation

Delegate direct reports (manager reassignment?)

### Logout

### View

Roles/Packs (owner of)
Roles/Packs (admin of)
Roles/Packs (member of)

Direct Reports (manager of)
Drill down

## Settings

* Notification Settings


## Approvals

* New User
* Manager Assignment
* Delegations
* Change User Status
* Vacations

## Notifications

* Activity
* Approval Requires
* Direct Reports activity
* Direct Reports approvals required

## Revocations

* Revoke Membership of Direct Reports?

## Access Logging

* Date
* IP
* Device?
* Location?
* Session?
* On-Chain or Off-chain logging? (configurable?) (ON-CHAIN)

