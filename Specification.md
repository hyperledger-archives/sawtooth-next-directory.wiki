# Hyperledger Sawtooth NEXT Directory

# Role​ ​Based​ ​Access Control​ ​Data​ ​and​ ​Transactions Specification

## Introduction
This​ ​document​ ​describes​ ​the​ ​Role​ ​Based​ ​Access​ ​Control​ ​(RBAC)​ ​mapping​ ​onto​ ​the​ ​Sawtooth Ledger.​ ​Including​ ​the​ ​Data​ ​object​ ​definitions,​ ​transactions​ ​that​ ​operate​ ​on​ ​that​ ​data,​ ​and​ ​the rules​ ​governing​ ​the​ ​transactions.

## Core​ ​Concepts
The​ ​RBAC​ ​system​ ​is​ ​made​ ​of​ ​three​ ​core​ ​data​ ​objects,​ ​Users,​ ​Tasks,​ ​and​ ​Roles.

A User​ is ​defined as​ ​an​ ​individual​ ​in​ ​the​ ​system​ ​that​ ​is​ ​granted​ ​permissions​ ​based​ ​on​ ​the​ ​Roles​ ​they​ ​are members​ ​of.​ ​​ ​Users​ ​in​ ​the​ ​system​ ​are​ ​identified​ ​by​ ​their​ ​public​ ​keys,​ ​signing​ ​a​ ​transaction​ ​is​ ​the users​ ​authorization​ ​of​ ​that​ ​transaction​ ​to​ ​be​ ​processed​ ​in​ ​the​ ​system.

Tasks​ ​describe​ ​permissions​ ​in​ ​the​ ​system.​ ​Tasks​ ​maintain​ ​a​ ​list​ ​of​ ​Roles​ ​in​ ​the​ ​system​ ​that​ ​are authorized​ ​to​ ​to​ ​perform​ ​that​ ​task(i.e.​ ​be​ ​granted​ ​that​ ​permission).​ ​This​ ​system​ ​could​ ​be implemented​ ​with​ ​groups​ ​serving​ ​the​ ​role​ ​dual​ ​role​ ​of​ ​defining​ ​permission​ ​grants​ ​and​ ​grouping of​ ​members.​ ​We​ ​found​ ​it​ ​to​ ​be​ ​conceptually​ ​cleaner​ ​to​ ​separate​ ​permission​ ​granting​ ​from​ ​the grouping​ ​of​ ​permissions​ ​to​ ​imparting​ ​permissions.

Roles​ ​are​ ​hierarchical​ ​grouping​ ​of​ ​Users​ ​and​ ​Tasks.​ ​Roles​ ​maintain​ ​a​ ​list​ ​of​ ​Tasks​ ​they​ ​are​ ​a member​ ​of,​ ​this​ ​is​ ​the​ ​set​ ​of​ ​permissions​ ​the​ ​role​ ​imparts​ ​to​ ​its​ ​members.​ ​Roles​ ​also​ ​maintain​ ​a list​ ​of​ ​Users​ ​that​ ​are​ ​members,​ ​these​ ​members​ ​are​ ​granted​ ​permissions​ ​to​ ​perform.​ ​Roles​ ​are able​ ​to​ ​join​ ​other​ ​roles​ ​and​ ​be​ ​members​ ​of​ ​those​ ​roles,​ ​this​ ​imparts​ ​all​ ​of​ ​the​ ​permission​ ​from the​ ​Parent​ ​role​ ​to​ ​the​ ​member​ ​role.

## User​ ​Responsibilities
Roles​ ​and​ ​Tasks​ ​have​ ​two​ ​types​ ​of​ ​manager​ ​object:​ ​Administrators​ ​and​ ​Owners.

Owners​ ​are​ ​responsible​ ​for​ ​approving​ ​the​ ​membership​ ​of​ ​the​ ​Object​ ​they​ ​administer. Administrators​ ​are​ ​responsible​ ​for​ ​approving​ ​Owner​ ​and​ ​Administrator​ ​changes.​ ​In​ ​the​ ​case​ ​of Roles​ ​Administrators​ ​are​ ​responsible​ ​for​ ​proposing​ ​Task​ ​membership​ ​for​ ​the​ ​Role,​ ​which​ ​then must​ ​be​ ​approved​ ​by​ ​a​ ​Task​ ​owner.

The​ ​approval​ ​process​ ​for​ ​any​ ​action​ ​(requiring​ ​approval)​ ​in​ ​this​ ​POC​ ​is​ ​single​ ​approval.
Additionally​ ​Users​ ​Managers​ ​can​ ​approve​ ​requests​ ​on​ ​behalf​ ​of​ ​the​ ​user.​ ​This​ ​approval​ ​right flows​ ​up​ ​the​ ​management​ ​chain,​ ​ie​ ​the​ ​users​ ​managers​ ​manager​ ​can​ ​approve​ ​a​ ​request​ ​for​ ​the user.​ ​​ ​This​ ​is​ ​envisioned​ ​as​ ​a​ ​coverage​ ​and​ ​business​ ​continuity​ ​support.​ ​So​ ​that​ ​users​ ​needing permissions​ ​granted​ ​have​ ​a​ ​clear​ ​path​ ​of​ ​escalation​ ​to​ ​get​ ​the​ ​approval​ ​done​ ​in​ ​the​ ​absence​ ​of the​ ​normal​ ​review​ ​process.

## Object​ ​Metadata
All​ ​of​ ​the​ ​Ledger​ ​objects​ ​will​ ​support​ ​metadata​ ​that​ ​will​ ​be​ ​an​ ​stored​ ​on​ ​the​ ​object.​ ​This metadata​ ​is​ ​for​ ​the​ ​consumption​ ​of​ ​the​ ​client​ ​and​ ​will​ ​not​ ​be​ ​parsed,​ ​indexed,​ ​or​ ​acted​ ​on​ ​by​ ​the Transaction​ ​Family.

TBD​ ​Permissioning​ ​for​ ​updates

## Bootstrapping​ ​and​ ​System​ ​Administrator
The​ ​RBAC​ ​system​ ​will​ ​define​ ​special​ ​Administrator​ ​User,​ ​Roles,​ ​and​ ​Tasks​ ​that​ ​are​ ​set​ ​at Blockchain​ ​Genesis.​ ​These​ ​objects​ ​are​ ​imbued​ ​with​ ​special​ ​privileges​ ​of​ ​administration​ ​over​ ​the System.

The​ ​System​ ​Tasks​ ​are:
* “System​ ​Create​ ​Task”
* “System​ ​Delete​ ​Task”
* ​“System​ ​Create​ ​Role”
* “System​ ​Delete​ ​Role”
* “System​ ​Delete​ ​User”

These​ ​tasks​ ​grant​ ​the​ ​permissions​ ​their​ ​names​ ​imply​ ​to​ ​the​ ​system​ ​and​ ​cannot​ ​be​ ​deleted.

The​ ​System​ ​Roles​ ​are:
* “System​ ​Administrator”
  * Is​ ​a​ ​member​ ​of​ ​all​ ​the​ ​system​ ​Tasks​ ​and​ ​cannot​ ​be​ ​removed​ ​from​ ​them.
  * Cannot​ ​be​ ​deleted. The​ ​System​ ​User​ ​is:
* “System​ ​Administrator”
  * This​ ​user​ ​can​ ​approve​ ​any​ ​request.
  * Cannot​ ​be​ ​deleted
  * Cannot​ ​be​ ​removed​ ​from​ ​the​ ​System​ ​Administrator​ ​role.

# Ledger​ ​Data​ ​Objects
This​ ​section​ ​describes​ ​the​ ​basic​ ​objects​ ​that​ ​will​ ​be​ ​stored​ ​on​ ​the​ ​Sawtooth​ ​Ledger,

## User
Describes​ ​a​ ​user​ ​of​ ​the​ ​system. 

### Identifier

Users​ ​will​ ​be​ ​identified​ ​in​ ​the​ ​Ledger​ ​by​ ​their​ ​public​ ​key. 

### Data​ ​Fields
* Name​ ​(String)
* AdminstratorOf​ ​(List​ ​of​ ​Roles​ ​and​ ​Tasks)
* OwnerOf​ ​(List​ ​of​ ​Roles​ ​and​ ​Tasks)
* Roles​ ​(List​ ​Roles)
  * Roles​ ​this​ ​user​ ​is​ ​a​ ​member​ ​of.
* Manager​ ​(User)
* Requests​ ​(List​ ​of​ ​Requests)
  * Open​ ​Requests​ ​waiting​ ​for​ ​this​ ​user​ ​to​ ​approve
* Metadata

## Role
A​ ​grouping​ ​of​ ​users​ ​that​ ​are​ ​imparted​ ​the​ ​permissions​ ​based​ ​on​ ​a​ ​list​ ​of​ ​Tasks​ ​this​ ​Role​ ​is​ ​a member​ ​of.
  
### Identifier
Role​ ​are​ ​referenced​ ​by​ ​the​ ​identifier​ ​(signature)​ ​of​ ​the​ ​RoleCreate​ ​transaction​ ​that​ ​add​ ​it​ ​to​ ​the Ledger.

### Data​ ​Fields
* Name​ ​(String)
* Administrators(List​ ​of​ ​Users)
  * Approver​ ​of​ ​new​ ​Owners​ ​and​ ​administrator
  * Request​ ​new​ ​membership​ ​in​ ​Task
* Owners​ ​(List​ ​of​ ​Users)
  * Approver​ ​of​ ​new​ ​Members
* Members​ ​(List​ ​of​ ​Users)
* Roles(List​ ​of​ ​Roles)
  * Roles​ ​this​ ​role​ ​is​ ​a​ ​member​ ​of,​ ​inherits​ ​permissions​ ​from.
* MemberRoles(List​ ​of​ ​Roles)
  * Roles​ ​that​ ​are​ ​a​ ​member​ ​of​ ​this​ ​Role,​ ​grants​ ​permissions​ ​to.
* Tasks​ ​(List​ ​of​ ​Tasks)
  * Tasks​ ​which​ ​grant​ ​permissions​ ​to​ ​this​ ​Role.
* Requests​ ​(List​ ​of​ ​Requests)
  * Open​ ​Requests​ ​waiting​ ​to​ ​be​ ​by​ ​approved​ ​by​ ​an​ ​Owner.
* Metadata

## Task
A​ ​task​ ​defines​ ​a​ ​specific​ ​permission​ ​granted​ ​to​ ​Users​ ​that​ ​have​ ​inherited​ ​that​ ​task​ ​through​ ​roles they​ ​are​ ​members​ ​of.

### Identifier
Tasks​ ​are​ ​referenced​ ​by​ ​the​ ​identifier​ ​(signature)​ ​of​ ​the​ ​TaskCreate​ ​transaction​ ​that​ ​add​ ​it​ ​to​ ​the ledger.

### Data​ ​Fields
* Name​ ​(String)
* Administrators(List​ ​of​ ​Users)
  * Approver​ ​of​ ​new​ ​Owners​ ​and​ ​Administrators
* Owners​ ​(List​ ​of​ ​Users)
  * Approver​ ​of​ ​new​ ​Roles​ ​as​ ​members
* Roles​ ​(List​ ​of​ ​Roles)
* Request​ ​(List​ ​of​ ​Requests)
  * Open​ ​for​ ​Roles​ ​to​ ​add​ ​this​ ​task​ ​waiting​ ​to​ ​be​ ​by​ ​approved​ ​by​ ​an​ ​Owner
* Metadata

## Request

An​ ​action​ ​that​ ​has​ ​been​ ​requested​ ​that​ ​needs​ ​to​ ​be​ ​approved​ ​prior​ ​to​ ​the​ ​change​ ​being committed​ ​to​ ​the​ ​Ledger​ ​Object.

### Identifier
Requests​ ​are​ ​referenced​ ​by​ ​the​ ​identifier​ ​(signature)​ ​of​ ​the​ ​transaction​ ​that​ ​add​ ​it​ ​to​ ​the​ ​Ledger.

### Data​ ​Fields
  * Initiator​ ​(User)
    * User​ ​who​ ​submitted​ ​the​ ​request
  * Change
    * Description
      * Human​ ​description​ ​of​ ​change​ ​to​ ​be​ ​made
      * For​ ​example:​ ​“Add​ ​Bob​ ​to​ ​Inatec​ ​printer​ ​administrator's​ ​task.”
    * ChangeData
      * State​ ​need​ ​to​ ​apply​ ​that​ ​change​ ​to​ ​the​ ​Ledger
  * Approvers​ ​(List​ ​of​ ​Users)

# Transaction​ ​and​ ​validation​ ​rules

This​ ​section​ ​describes​ ​the​ ​Transaction​ ​the​ ​operate​ ​on​ ​the​ ​Ledger​ ​Data​ ​objects​ ​and​ ​the
validation​ ​rules​ ​to​ ​determine​ ​validity. 

## Role​ ​Transactions

## RoleCreate
Create​ ​a​ ​new​ ​Role​ ​in​ ​the​ ​system.

### Data​ ​Fields
* Name​ ​(String)
* Owners​ ​(List​ ​of​ ​Users)
  
### Validation​ ​Rules
* Must​ ​be​ ​submitted​ ​by​ ​a​ ​System​ ​Administrator

### State​ ​Change
* A​ ​new​ ​Role​ ​is​ ​added​ ​to​ ​the​ ​Ledger.

## RoleAddMember
Create​ ​a​ ​request​ ​to​ ​add​ ​a​ ​Member​ ​to​ ​a​ ​Role

### Data​ ​Fields
* Users​ ​(List​ ​of​ ​Users)
  * Users​ ​to​ ​be​ ​added​ ​by​ ​the​ ​role.
* Justification​ ​(String)
  * Information​ ​on​ ​who​ ​the​ ​users​ ​are​ ​and​ ​why​ ​they​ ​should​ ​be​ ​added​ ​to​ ​this​ ​role.

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​validly​ ​signed.

### State​ ​Change
* A​ ​new​ ​request​ ​is​ ​added​ ​to​ ​the​ ​Ledger
  * Request​ ​approver​ ​list​ ​is​ ​set​ ​to​ ​the​ ​Role​ ​Owners
* When​ ​approved​ ​the:
  * User​ ​is​ ​added​ ​to​ ​the​ ​Role​ ​members​ ​list.
  * Role​ ​is​ ​added​ ​to​ ​the​ ​Users​ ​roles​ ​list.

## RoleRemoveMember
Remove​ ​a​ ​User​ ​from​ ​a​ ​Role 

### Data​ ​Fields
* Users​ ​(List​ ​of​ ​Users)
  * Users​ ​to​ ​be​ ​added​ ​by​ ​the​ ​role.
* Justification​ ​(String)
  * Information​ ​on​ ​who​ ​the​ ​users​ ​are​ ​and​ ​why​ ​they​ ​should​ ​be​ ​removed​ ​from​ ​this​ ​role.

### Validation​ ​Rules
* Must​ ​be​ ​signed​ ​by​ ​User​ ​who​ ​is​ ​being​ ​removed​ ​or​ ​a​ ​Role​ ​Owner
  
### State​ ​Change
* A​ ​new​ ​request​ ​is​ ​added​ ​to​ ​the​ ​Ledger
  * Request​ ​approver​ ​list​ ​is​ ​set​ ​to​ ​the​ ​Role​ ​Owners
* On​ ​Request​ ​approval:
  * User​ ​is​ ​removed​ ​from​ ​the​ ​Role’s​ ​Member​ ​list
  * Role​ ​is​ ​removed​ ​from​ ​the​ ​User's​ ​Role​ ​list

## RoleAddTask
Add​ ​a​ ​task​ ​to​ ​the​ ​Role. 

### Data​ ​Fields
* Role
* Task
* Justification​ ​(String)
  * Information​ ​on​ ​the​ ​reason​ ​for​ ​the​ ​request. 

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​a​ ​Role​ ​administrator. 

### State​ ​Change
* New​ ​request​ ​created:
  * Approvers​ ​set​ ​to​ ​Task​ ​Owners
* On​ ​Request​ ​approval:
  * Role​ ​is​ ​added​ ​to​ ​Task​ ​roles​ ​list
  * Task​ ​is​ ​added​ ​to​ ​Role​ ​tasks​ ​list

## RoleRemoveTask

### Data​ ​Fields
* Role
* Task

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​a​ ​Role​ ​Administrator
  
### State​ ​Change
* Role​ ​is​ ​removed​ ​from​ ​Task​ ​roles​ ​list
* Task​ ​is​ ​removed​ ​from​ ​Role​ ​tasks​ ​list 

## RoleAddRole
Add​ ​a​ ​Role​ ​as​ ​a​ ​member​ ​of​ ​another​ ​the​ ​Role. 

### Data​ ​Fields
* RoleToAdd
* RoleToJoin
* Justification​ ​(String)
  * Information​ ​on​ ​the​ ​reason​ ​for​ ​the​ ​request. 

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​an​ ​administrator​ ​of​ ​the​ ​RoleToAdd. 

### State​ ​Change
* New​ ​request​ ​created:
  * Approvers​ ​set​ ​to​ ​RoleToJoin’s​ ​Administrators
* On​ ​Request​ ​approval:
  * RoleToAdd​ ​is​ ​added​ ​to​ ​RoleToJoin​ ​MemeberRoles​ ​list
  * RoleToJoin​ ​is​ ​added​ ​to​ ​RoleToAdd​ ​Roles​ ​list

## RoleRemoveRole

### Data​ ​Fields
* RoleToRemove
* RoleToLeave
* Justification​ ​(String)
  * Information​ ​on​ ​the​ ​reason​ ​for​ ​the​ ​request.

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​an​ ​Administrator​ ​of​ ​RoleToRemove
  
### State​ ​Change
* RoleToRemove​ ​is​ ​removed​ ​to​ ​RoleToLeave​ ​MemeberRoles​ ​list
* RoleToLeave​ ​is​ ​removed​ ​to​ ​RoleToRemove​ ​Roles​ ​list

# Task​ ​Transactions

## TaskCreate
Create​ ​a​ ​new​ ​Task​ ​in​ ​the​ ​system. 

### Data​ ​Fields
* Name​ ​(String)
* Administrators​ ​(List​ ​of​ ​Users)
* Owners​ ​(List​ ​of​ ​Users)

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​a​ ​System​ ​Administrator

### State​ ​Change
* New​ ​Task​ ​is​ ​added​ ​to​ ​the​ ​Ledger
  * Name,​ ​Owners,​ ​and​ ​Administrators​ ​Field​ ​initialized​ ​from​ ​the​ ​Transaction 

# Task/Role​ ​Transactions

## AddOwner
Add​ ​an​ ​Owner​ ​from​ ​a​ ​Role​ ​or​ ​Task 

### Data​ ​Fields
* Destination​ ​(Task​ ​or​ ​Role)
* Users​ ​(Lists​ ​of​ ​Users)
* Justification​ ​(String)
  * Information​ ​on​ ​the​ ​reason​ ​for​ ​the​ ​request.

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​validly​ ​signed.
  
### State​ ​Change
* A​ ​Request​ ​is​ ​generated​ ​with​ ​the​ ​list​ ​of​ ​Role/Task​ ​administrators​ ​as​ ​approvers
* On​ ​approval
  * The​ ​Role/Task​ ​Owners​ ​List
  * The​ ​User​ ​ownerOf​ ​field​ ​has​ ​the​ ​Role/Task​ ​appended​ ​to​ ​it.

## RemoveOwner
Removes​ ​an​ ​Owner​ ​sfrom​ ​a​ ​Role​ ​or​ ​Task 

### Data​ ​Fields
* Destination​ ​(Task​ ​or​ ​Role)
* Users​ ​(Lists​ ​of​ ​Users)
* Justification​ ​(String)
  * Information​ ​on​ ​the​ ​reason​ ​for​ ​the​ ​request.

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​the​ ​user​ ​being​ ​removed​ ​or​ ​an​ ​Administrator​ ​of​ ​the​ ​Role or​ ​Task.
* The​ ​last​ ​owner​ ​cannot​ ​be​ ​removed,​ ​the​ ​Role/Task​ ​must​ ​always​ ​have​ ​at​ ​least​ ​one​ ​Owner.

### State​ ​Change
* The​ ​User​ ​is​ ​removed​ ​from​ ​the​ ​Role​ ​or​ ​Task​ ​administrator​ ​list.
* The​ ​Role​ ​or​ ​Task​ ​is​ ​removed​ ​from​ ​the​ ​Users​ ​OwnerOf​ ​list.

## AddAdministrator
Add​ ​administrators​ ​to​ ​a 

### Data​ ​Fields
* Destination​ ​(Task​ ​or​ ​Role)
* Users​ ​(List​ ​of​ ​users)
* Justification​ ​(String)
  * Information​ ​on​ ​the​ ​reason​ ​for​ ​the​ ​request.
  
### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​validly​ ​signed.

### State​ ​Change
* A​ ​Request​ ​is​ ​generated​ ​with​ ​the​ ​list​ ​of​ ​Role/Task​ ​Administrators​ ​as​ ​approvers
* On​ ​Request​ ​Approval
  * The​ ​Role/Task​ ​Owners​ ​List
  * The​ ​User​ ​ownerOf​ ​field​ ​has​ ​the​ ​Role/Task​ ​appended​ ​to​ ​it.

## RemoveAdministrator
Removes​ ​Administrators​ ​from​ ​a​ ​Role​ ​or​ ​Task 

### Data​ ​Fields
* Destination​ ​(Task​ ​or​ ​Role)
* Users​ ​(List​ ​of​ ​users)
* Justification​ ​(String)
  * Information​ ​on​ ​the​ ​reason​ ​for​ ​the​ ​request.

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​the​ ​user​ ​being​ ​removed​ ​or​ ​an​ ​Administrator​ ​of​ ​the​ ​Role or​ ​Task.
* There​ ​must​ ​always​ ​be​ ​one​ ​administrator​ ​of​ ​an​ ​object.​ ​The​ ​transaction​ ​will​ ​be​ ​rejected​ ​if​ ​it removes​ ​the​ ​last​ ​Administrator​ ​from​ ​an​ ​Object.

### State​ ​Change
* The​ ​User​ ​is​ ​removed​ ​from​ ​the​ ​Role​ ​or​ ​Task​ ​administrator​ ​list.
* The​ ​Role​ ​or​ ​Task​ ​is​ ​removed​ ​from​ ​the​ ​Users​ ​OwnerOf​ ​list.
 
# User​ ​Transactions 

## UserCreate

### Data​ ​Fields
* Name​ ​(String)
* Manager​ ​(User)

### Validation​ ​Rules
* A​ ​user​ ​can​ ​not​ ​already​ ​exist​ ​with​ ​this​ ​Public​ ​Key
* The​ ​Manager​ ​must​ ​exist​ ​as​ ​an​ ​user​ ​on​ ​the​ ​Ledger.
* Transaction​ ​must​ ​be​ ​Signed​ ​by​ ​the​ ​Manager

### State​ ​Change
* A​ ​user​ ​object​ ​created​ ​is​ ​created​ ​on​ ​the​ ​Ledger​ ​with​ ​Name​ ​and​ ​Manager​ ​set​ ​from​ ​the
transaction.

## UserDelete

### Data​ ​Fields
* Name​ ​(String)

### Validation​ ​Rules
* Must​ ​be​ ​signed​ ​by​ ​a​ ​User​ ​that​ ​has​ ​“System​ ​Delete​ ​User”​ ​task​ ​permissions.

### State​ ​Change
* A​ ​user​ ​object​ ​deleted​ ​from​ ​the​ ​Ledger

## UserUpdateManager

### Data​ ​Fields
* User​ ​(User)
* Manager​ ​(User)
   
### Validation​ ​Rules
* Transaction​ ​Must​ ​be​ ​signed​ ​by​ ​the​ ​current​ ​Manager

### State​ ​Change
* A​ ​request​ ​is​ ​created​ ​and​ ​with​ ​the​ ​new​ ​Manager​ ​as​ ​an​ ​approver.
* When​ ​approved
  * The​ ​user’s​ ​manager​ ​field​ ​is​ ​updated​ ​to​ ​the​ ​new​ ​manager

# Request​ ​Transactions 

## RequestApprove
Approve​ ​a​ ​pending​ ​request 

### Data​ ​Fields
* Request​ ​(​ ​the​ ​request​ ​identifier) 

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​an​ ​Approver​ ​on​ ​the​ ​Request
  * Or​ ​anyone​ ​in​ ​the​ ​management​ ​chain​ ​of​ ​an​ ​approver​ ​in​ ​the​ ​list.

### State​ ​Change
* The​ ​change​ ​specified​ ​on​ ​the​ ​request​ ​is​ ​applied​ ​to​ ​the​ ​Ledger​ ​state.
* The​ ​request​ ​is​ ​removed​ ​from​ ​the​ ​Ledger
* The​ ​request​ ​is​ ​removed​ ​from​ ​all​ ​of​ ​the​ ​Approvers​ ​request​ ​lists.

## RequestReject

### Data​ ​Fields
* Request

### Validation​ ​Rules
* Transaction​ ​must​ ​be​ ​signed​ ​by​ ​an​ ​Approver​ ​on​ ​the​ ​Request.
  * Or​ ​anyone​ ​in​ ​the​ ​management​ ​chain​ ​of​ ​an​ ​approver​ ​in​ ​the​ ​list.
  
### State​ ​Change
* The​ ​request​ ​is​ ​removed​ ​from​ ​the​ ​Ledger.
