The processes documented here is the standard protocol for the creation/movement/closing of tickets for the Sawtooth Next Directory Project.

# Issue Tracking
The project board for tickets can be found in the [Zenhub](https://app.zenhub.com/workspace/o/hyperledger/sawtooth-next-directory/boards?filterLogic=any&activeFilters=assignees&repos=111021627) account here: 

If you need to request access to Zenhub do so through the chat channel.

The board is used to track the progress of each Github issue.  There are 6 columns:

**1. Backlog** --  Issues when they are first created reside here and is the backlog of issues that will need to be addressed and completed

**2. On Deck** -- Candidate issues for the next sprint.  The Backlog gets triaged and sorted and top issues are brought to this pipeline for grooming and sizing.

**3. Sprint Committed** -- Issues assigned to the sprint start here.  They will move to this pipeline as they are accepted by the team at Sprint Planning.

**4. In Progress** -- All issues that have been picked up and are actively being worked on.

**5. In Review** -- Issues that have an associated Pull Request(PR) and are awaiting 2 approvals before they can be be merged.

**6. Closed** -- Issues that have been completed and have been merged into the DEV branch.

Note: each pipeline should be considered to be in priority order _within that pipeline._ Naturally, Items enter the process from the left and exit on the right and as they transition sometimes priority gets scrambled.  If there are questions, please ask in the [team's RocketChat](https://chat.hyperledger.org/channel/sawtooth-next-directory)

# Creating an Issue
1. Select 'New Issue' in Github under the Issues tab
2. Select the type template to use: Bug, Epic or User Story (Note: the use of 'Task' is deprecated)
3. Fill out the fields of the template as best as possible.
5. Click on 'Submit New Issue'
The issue will now be sitting in the backlog - ready to be triaged.

# Issue Progression
Everything else will be done in [Zenhub](https://app.zenhub.com/workspace/o/hyperledger/sawtooth-next-directory/boards?filterLogic=any&activeFilters=assignees&repos=111021627).  The ticket you just created should be sitting in the 'Backlog' column.  It will be moved through the pipelines according to the following criteria:

### To move to the 'On Deck' column:
1. All description details should be fleshed out -- description of the work, user story describing the value, T-shirt size estimate and acceptance criteria. 
2. Product Owner and Scrum Master have met and pulled together candidate issues to review with the team.
3. Team Grooming meeting happens...

    - Issues are discussed with the dev team to check completeness of details on the issue.  Are there blockers?  Is acceptance criteria understood?
    - Team has the chance to add technical issues as well -- is there work required to pave the way for upcoming features?  Is there tech debt that should be addressed?  
    - Priorities are reviewed and dependencies noted.  The team signs off on the order of the stories.
    - Preliminary sizing can be done here. We use the Fibonacci sequence for estimates (1,2,3,5,8,13...).  This is a rough estimate of the amount of work this ticket will be.  If it is quick and well known 1, if it is long, but well known 2 or 3, if it is sort of known, but some parts need to be researched 5.  If it is unknown or large 8.  Typically if it estimated at an 8 or higher you should try to break the ticket into multiple user stories.

### To move to 'Sprint Committed':
Team holds Sprint Planning and reviews candidate issues against team capacity.  Final sizing of stories is done here.  The 'milestone' field is filled in and the Sprint is formally kicked off.

### To move to 'In Progress':
Developer picks up the story and begins work.

### To move to 'In Review':
All work should be done and the branch should be ready to merge.  Linter and code formatting should have been run on it.  All work will need to be submitted into a Pull Request. The Pull Request should be made of one squashed commit of all of your commits.  The commits also must be signed.  Follow the Instructions [here](https://github.com/hyperledger/sawtooth-next-directory/wiki/Git-Pull-Requests).

### To move to 'Closed':
Issue must:
1. Pass Travis
2. Pass DCO validation
3. Have 2 approvals from other members who know the interactions and portion of the code being affected.
4. Be merged.

