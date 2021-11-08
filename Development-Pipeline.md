# Development pipeline
How to implement a task using Github issues, branches and pull requests

<!-- TABLE OF CONTENTS -->
## Table of Contents

* [Task management](#task-management)
* [Milestones](#milestones)
* [Where development begins](#where-development-begins)
* [Branches](#branches)
* [Pull request](#pull-request)
  * [Creating a Pull Request](#pull-request)
  * [Pull Request Checks](#pull-request-checks)
  * [Out of Date](#out-of-date)
  * [Merge Conflicts](#merge-conflicts)
* [Reviewing changes](#request-review)
  * [Request review](#request-review)
  * [How to review](#how-to-review)
* [Merging the Pull Request](#merging-the-pull-request)
___

### Task management
Task management is done with a combination of GitHub and Jira, where Github is used for pull requests and technical aspects of the task, while Jira is used to define the requirements and associated information like time estimates.

### Milestones vs Epics
The tasks are split into epics based on the common functionality requirements. The epics are defined and managed via Jira and do not have a representation in Github.

The existing milestones in Github are a part of a legacy task management system and can be ignored for new tasks.
The new system has become active as of 08/11/2021.
  > You can view the wiki history to see the legacy development pipeline

### Where development begins
From the Developers' point of view, the development process begins with the Sprint backlog column in [Jira](https://treecreate.atlassian.net/jira/software/c/projects/TC/boards/1). It contains a list of issues that are supposed to be worked on.
Each issue has a time estimate and a list of requirements.\
When a developer starts working on an issue, they get assigned to it and the issue gets moved to the in-progress column.\
After the developer starts working on an issue, they move it to the **In Progress** column in the project.\
Once the assignee deems the issue ready for review, they mark the pull request as ready for review (they can make a draft PR during development) and request a review.
  > The time estimation and issue assignment happen during sprint planning, and daily standup respectively

### Branches
Each issue has its own dedicated branch that is based on development. The base may differ if the issue requires functionality from a different branch.\
The branch name has the following syntax: `type/#jiraIssueId-fullIssueName`.\
For example, an issue `Add License information to readme` with an id of `7`, and a label of `docs`, would be worked on in a branch named `docs/#7-add-license-information-to-readme`.\
If more than one label is present, the label with the highest impact is chosen _(feature>fix>chore>perf>refactor>test>docs>style)_\
If the issue name is too long (above 50), the developer should shorten it while keeping it verbose

### Pull request
Once the developer deems the issue ready for review, they create a pull request.\
Pull requests' name gets auto-generated and can remain unchanged unless the branch name was incorrect.\
For example, the previously mentioned issue would have a pull request named `Feat:/#TC-7 Add License information to readme`.\
The Description contains information about what has been implemented and how it affects the project. Related issues should be mentioned.\
At the bottom of the description, a `Closes #` keyword has to be added. For example, for issue #TC-7, the description would say
```md
✅ Closes: #TC-7
``` 
The Developer is to assign themselves to the PR and fill out the description with information about the implemented changes.
  > TODO: Modify requirement regarding IDs depending on how we decide the issue replication between Jira nad Github should function

### Pull Request Checks
When a Pull request is created, a series of checks are run (also known as Github Actions). They test the project, validate the formatting etc. All checks must be successful in order to continue.

### Out of Date
If the branch happens to be out of date to development, it will be stated below the checks.
![Pull request Out of Date](https://user-images.githubusercontent.com/6311784/38159810-cd0f73b8-34b0-11e8-928c-0ffad49b10f6.png)\
The developer must update the branch before continuing. This can be done by either clicking the `update branch` button or manually merging development into their branch.

### Merge Conflicts
If merging the branch with development would cause merge conflicts, it will be stated under the checks.
![Merge Conflict](https://i.stack.imgur.com/iy0GI.png)\
The conflict has to be resolved before continuing. This can be done [in the browser](https://github.blog/2016-12-12-resolve-simple-merge-conflicts-on-github/) or by manually merging development into your branch and resolving the conflict via your preferred tool

### Request review
Once the checks have passed, the branch is up-to-date, and the merge conflicts are gone, the pull request is ready for a review.\
This is done by selecting a reviewer in the Pull request sidebar. The reviewer will receive a notification and be able to look through the code.

### How to review
The reviewer should go through the changes and ensure that the code is okay, there are no typos and it follows the best practices.\
If any changes are needed, they should be [commented and requested](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/reviewing-proposed-changes-in-a-pull-request#starting-a-review).\
If changes are requested, the developer has to resolve them (either implement them or discuss them with the reviewer and cancel them) before the Pull Request can be merged.\
Once the requested changes are resolved, the developer has to re-request a review, which may introduce new changes. This cycle continues until the pull request is approved by the reviewer(s).

### Merging the Pull Request
Once the review is finished and the pull request is approved, the Pull request status changes to green and an option to merge gets enabled\
![Pull Request Ready for merge](https://user-images.githubusercontent.com/22862227/108643709-03b01380-74ac-11eb-9c6d-037207e10466.png)\

The reviewer can merge the pull request by clicking the `merge` button. Github will fill out the title and description will the branch name and Pull Request name, and they don't need to be modified.\
![Pull Request Merge Description](https://user-images.githubusercontent.com/22862227/108643710-04e14080-74ac-11eb-8b73-0c43892e1394.png)

If there are multiple reviewers, the last one to approve the changes should perform the merge.

Once confirm merge button is clicked, the Pull Request will get merged and change its status.\
It will also automatically close the related issue and both the issue and the pull request to the **Done** column in Jira.\
This marks the end of work on a given issue. If any problems related to it arise, a new issue has to be created and the cycle begins again.