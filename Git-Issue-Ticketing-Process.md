The processes documented here is the standard protocol for the creation/movement/closing of tickets for the Sawtooth Next Directory Project.

# Issue Tracking
The project board for tickets can be found in the Zenhub account here: https://app.zenhub.com/workspace/o/hyperledger/sawtooth-next-directory/boards?filterLogic=any&activeFilters=assignees&repos=111021627

If you need to request access to Zenhub do so through the chat channel.

The board is used to track the progress of each Github issue.  There are 6 columns:
1. Backlog
2. Groomed
3. In Progress
4. In Review
5. Done
6. Closed

**Backlog**: Issues when they are first created reside and is the backlog of issues that will need to be addressed and completed

**Groomed**: Issues that have been triaged with description details, title, milestone assignment, labels, and point estimation go.

**In Progress**: All issues that have been picked up and are actively being worked on.

**In Review**: Issues that have a Pull Request(PR) associated with it and is waiting 2 approvals to be merged.

**Done**: Issues that have been completed and have been merged in.

**Closed**: Issues that have been completed fully and are operating as expected within the project.

# Creating an Issue
1. Select 'New Issue' in Github under the Issues tab
2. Select the type of issue: Epic, User Story, or Task
3. Fill out the title field with the following 'Milestone[Type] Title' where Milestone is the milestone if known (ex:S3, S4), Type is either Epic, User Story, or Task in brackets, and Title is a short phrase to represent the tickets.
4. Fill out the fields in the template of the ticket as best as possible.
5. Click on 'Submit New Issue'
The issue will now be sitting in the backlog.

# Issue Progression
Everything else will be done in [Zenhub](https://app.zenhub.com/workspace/o/hyperledger/sawtooth-next-directory/boards?filterLogic=any&activeFilters=assignees&repos=111021627).  The ticket you just created should be sitting in the 'Backlog' column.  You move it to the correct column based on the following criteria and by click and dragging.

### To move to the 'Groomed' column:
1. All description details must be fleshed out in a manner where the what is to be done in this issue is understood. 
2. If the Milestone has not been put in the Title and is now known put it in front of the ticket type.
3. In the column to the right three fields should be filled out: Labels, Milestone, Estimate.
   a. There should be at least 2 labels, one for type and one for the portion of the project this addresses.  
      Others can be added if deemed necessary
   b.  Milestone can once again be left alone if is not known yet.
   c. Estimate should be filled out. We use the Fibonacci sequence for estimates (1,2,3,5,8,13...).  This is a rough estimate of the amount of work this ticket will be.  If it is quick and well known 1, if it is long, but well known 2 or 3, if it is sort of known, but some parts need to be researched 5.  If it is unknown or large 8.  Typically if it estimated at an 8 or higher you should try to break the ticket into multiple user stories.
The ticket may now be moved to 'Groomed'

### To move to 'In Progress':
All fields from 'Groomed' should be complete and assignee must be selected in the ticket and a milestone should be selected.  We operate off of Kanban, so try to complete your ticket before selecting another to be assigned to.  Also try to select one in the current milestone, as we would like to hit our sprint goals rapidly so we can work on the backlog further.

### To move to 'In Review':
All work should be done and the branch should be ready to merge.  Linter and code formatting should have been run on it.  All work will need to be submitted into a Pull Request. The Pull Request should be made of one squashed commit of all of your commits.  The commits also must be signed.  Follow the Instructions [here](https://github.com/hyperledger/sawtooth-next-directory/wiki/Git-Pull-Requests).

### To move to 'Done':
Issue must:
1. Pass Travis
2. Pass DCO validation
3. Have 2 approvals from other members who know the interactions and portion of the code being affected.
4. Be merged.

### To move to 'Closed':
Issue should be merged in and all aspects of the tickets description satisfied or made into more tickets, if new issues have arisen.