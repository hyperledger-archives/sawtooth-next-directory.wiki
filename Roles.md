# Roles

## Configuration

## Admins (SysAdmin)
* Delete Role
* Add Owners
* Remove Owners
* Not themselves automatically an owner, but can become one
* Not themselves automatically a member, but can add themselves
* Add Tasks
* Remove Tasks

## Owners (Approvers)
* Add Members
* Remove Members
* Add Role to Pack
* Remove Role from Pack
* RoleType=ROLE
* System created or "Admin"

## Members
* Direct
* Via Pack
* Approval Data
* Expiration

## Packs
* Can have Roles
* Cannot have Tasks
* Can have members
* Owner created
* No approval required for membership
* Triggers approvals for memberships of each role contained within
* RoleType=PACK or Object=PACK (new schema object)

## Approvals
* Create Pack (NO approval)
* Delete Pack (NO approval)
* Add Role to Pack (NO approval)
* Remove Role from Pack (NO approval -- does NOT effect permissions of existing members)
* Add Member to Pack - requires approval of all roles within that pack






What is difference between owner and admin?
Allow delegation of approvals?
Allow hierarchical approvals?

## Members

* Direct members

* Membership via pack


## Packs (role of)

## Tasks (tasks assigned to role)


## Status?

* Active
* Inactive (no new members but still functional for access?)
* Deleted

## Enrollment

* Direct Request Allowed
* Direct Assignment Allowed
* Via Pack only (if member of pack)
* Allow hierarchal approval?

## Role Types

* Pack (group of roles)
* Role
* Hidden Role (via pack only)

## Permissions
Hide owners/admins/members?

## Approval

* One
* Multiple
* Notifications
* Thresholds

## Remove Owner

## Remove Admin

## Remove Member

## Request Owner

## Request Admin

## Request Member

## Add to Pack

## Remove from Pack

## Add Task

## Approvals

### Escalation Time
### Allow Upstream Approvals
### Requestor Escalation


## Remove Task


