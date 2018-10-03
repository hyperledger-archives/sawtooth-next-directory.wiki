# Agenda

## Maintainers

Darian and Boyd will be active.
Add a individual in place of Zac.

New team member coming Monday.

## System Administrators

Configure system settings.
* Connectors
* Sawtooth Nodes
* Configuration

Create User rights:
* Self-Signup
* Enrolled by Manager
* System Administrator creation
* System Administrator bootstrap (first users)
* Connection (System Role) created (e.g. Active Directory sync) (T-Mobile)

Role Creation
* Roles are containers to hold Users
* Roles don't contain permissions, they contain tasks
* Tasks contain permissions
* Admins add and remove tasks to Roles

Role Membership
* Config Options
  * Hard AD Sync
  * Soft AD Sync

T-Mobile
* Mirror AD environment for dev/testing
* Azure AD
* LDAP AD
* Work Day
* Field Glass
* (Wants to have single object for an individual forever)
* (Master identity)
* Presently duplication can happen, wish to avoid


Active Directory
* Users get created when they show up in AD
* Roles (AD Groups) when they show up in AD
* Role Membership ->
  * NEXT adds users to role -> AD
  * NEXT removes users from roles -> AD
  * AD add -> NEXT will remove -> NEXT will notify user and group owners
  * Role Owners (managed_by property of a R_ group in AD)
* Tasks
  * T_ (Task) (T-Mobile convention) (never any user membership)(has Roles as members)
  * R_ (Role) (T-Mobile convention) (member of T_, has users)

Hard Active Directory sync (T-Mobile)
* No Task creation and deletion, happens via AD only
* No Role->Task assignment, happens via AD only

## AD Sync
* Population
* Management

## Service Accounts
* Permission options
  * Create / Delete Users
  * Create / Delete / Memberships (Users) of Roles
  * Create / Delete / Memberships (Roles) of Tasks

## Role Administrators

## Active Directory

* Flag source of data (sync)

## Role membership Expiration
* renewed not more than X days/months before (3 months before)
* harassment schedule (1st notification 45 days prior to expiration)
* 6 months (removed from role)
* Expiration defaults to ??? months after importation date
* (AD can't provide user added to role date for importation)

## Hierarchical Approval
* Approve (approved on behalf of)
* User-based escalation
* Schedule-based escalation
* Manager downward browse visibility

## Delegation
* Does delegation allow delegate's hierarchy to approve? MAYBE
* Temporary
* Permanent
* Temporary + Hierarchical
* Permanent + Hierarchical
* Delegator's hierarchy can still approve
* No approvals on delegations
* Notify delegate of delegation
* Require Opt-In by delegate
* No Re-delegation

## User Types
* Internal (FTE's) (T-Mobile employee identifier)
* ? (Temps / Contractors)
* External (vendors)
* No current rules @ T-Mobile with regards to Role membership and delegation
* Investigate configuration options
* special case: Service Accounts (see Service Accounts)

## Service Accounts
* SVC_ naming convention
* No Email
* Cannot be delegated to
* Request on behalf of

## Request on Behalf Of
* Anyone can request access on behalf of another user

## User Vacations
* No Info in AD
  * Vacation Days
  * Extended Vacations
  * Sabbaticals
* NEXT and setup vacation (delegation)
* Boss can't delegate on behalf of direct report? (partial delegation may handle this)

## Partial Delegation
* Delegate individual role approvals
* Delegate a descendant's roles or *

## User Deletion
* Disabled Organization Unit (OU) (Active Directory)
* -> Disable in NEXT
* User is disabled, manager receives notifications
* Remove users from roles? (or filter disabled users)
* Restore previously disabled user?
* Option to Restore Clean?

## User Merge
* No - Backlog - Future TBD
* Automatic merge on email
* T-Mobile should never re-use emails


