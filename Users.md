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

### Email - required

Until the app has other methods of notifications (e.g. SMS or Push notifications to a mobile app),
email will need to be a required data field.

* Secondary Email (allow external addresses?)


## Username - required

Allow configuration of username === email

(or disable username and use email as username)

### Name - required

We want to be able to search by name

Change to first name and last name fields? (Probably, so we can show Last, First format where desired without guessing about spaces.


### Password

Add complexity requirements.

Expiration policy?

Required if local auth is configured. Not required if an Authentication provider is configured (e.g. OAUTH providers).

### Manager

Should be required, except for the CEO?

Can be delegated or re-assigned (e.g. manager in directory does not reflect reality).

Circular reference check (don't allow circular reference)

Multiple Managers?


### User Type

Should there be different user types?

Internal / External

Determine by email domain?

e.g. Inside organization (employees) and outside organization (contractors & vendors)
Outside org cannot have direct reports, own or admin objects, or approve proposals

Individual Contributor (no direct reports)

IC + Asset Owner (approvals)

Manager (has direct reports)

Manager + Asset Owner

Identify Peers?

Identity Teams?

Identify Groups?

User Status:

Enrolled / Pending Enrollment

Deleted

Active / Inactive

On Vacation? (temporary Inactive) - return date


--------
### Other fields options:

Title

Department / Team

Telephone

Mobile


------
## Actions

### Create User

1. Users come from an Identity Provider

2. Users are created (invited) by their Manager

3. Users sign up and select their Manager

-----
1. Identity Provider

Do users have all required data?

Do users always have a manager?

Should users receive a welcome email? (email templates!)

2. Invitations

Should invitations be approved?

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

Login via Username or Email?
Allow both?
Config username == email

3. Two-Factor Authentication Options?

----
Remember me? (auth expiration?)

Logout

Forgot Password (if has password)

Forgot Username (if has username)

IP address restrictions? 

(outside scope, do at network/systems level?)

New device confirmation? (Email or 2FA)

Email notifications of logins? failures? new devices?




## Account Management

Change Password (if has password)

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
* On-Chain or Off-chain logging? (configurable?)

