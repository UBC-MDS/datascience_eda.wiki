# Group Objectives
* Achieve good grade for DSCI-524 course: complete project objectives
* Demonstrate our technical capability to future employers?
* Make our lives easier?

# Communication
* GitHub issues
* Slack group for short, simple messages
* Meetings: a required meeting at the beginning of the week to review the new milestone objectives, other meetings as needed for complicated discussions

Member |Availability
-------|------------
Mai|9:00-18:00, 21:00-22:00 GMT+7 (18:00-03:00, 6:00-7:00 PST)
Rahul|10:30 - 22:30 GMT + 5:30 (21:00 - 09:00 PST)
Aditya|
Charles|11:00 - 23:00 GMT + 5:30 (21:30 - 9:30 PST)

# Task collaboration
* follow the [GitHub Flow workflow](https://guides.github.com/introduction/flow/). In particular, once the repositories are set up, each team member will
  * create a branch
  * work on the function you are responsible for in this branch
  * add commits
  * open a pull request
  * wait for the code review and feedback from another team member, and once you have addressed the feedback from the other team member(s), one of them will merge your pull request
* Tasks are tracked as Github issues
* Task assignment by volunteering
* Changes are made in person repo -> Create a pull request once ready to merge -> Reviewed and merged by another member
* Code freeze by midnight GMT+7 Saturday so that we have time for final review and release on Sunday

# Project Coordinator
* **Responsibilities**
  * Create task/Github issues for the new milestone
  * Coordinate meetings:
  * Get agreement on meeting time
  * Schedule meeting
  * Prepare meeting agenda
  * Host the meeting:
    * Facilitate topic discussions
    * Ensure focus on the meeting agenda within meeting duration
    * Ensure task assignment
    * Update meeting notes
  * Update Github issues with the right assignees
  * Final review of all the project deliverables for the milestone
  * Create release version and submit to Canvas
* **Rotation**

Week 1|Week 2|Week 3|Week 4
------|------|------|------
Mai Le|Charles|Rahul|Aditya

# Review and merge task
* Each member will be paired with a teammate as their reviewer with the responsibilities as below:
  * Review and merge all pull requests (PR) from the member in a timely manner (pay attention to timezone difference)
  * Review all commits related in the PR following Definition of Done (DoD)
  * Make proper comments and constructive feedback
  * Merge the PR
* Two other members will be "guest-reviewers" for each PR, who will have 24 hours to review and comment on the changes, if this period expires, the PR will be merged into `main` by the main reviewer
* We will be changing reviewer assignments every week so that every member can learn from the whole team.

Member|Week1 - Reviewer|Week2 - Reviewer|Week3 - Reviewer|Week4 - Reviewer
------|----------------|----------------|----------------|----------------|
Mai Le|Charles|Aditya|Rahul|Charles
Charles|Aditya|Rahul|Mai|Aditya
Aditya|Rahul|Mai|Charles|Rahul
Rahul|Mai|Charles|Aditya|Mai

# Definition of Done
- [ ] Code is executable and self-tested
- [ ] Accomplish the task requirements
- [ ] Unit test is written, all existing unit tests pass
- [ ] Follow code quality guideline (Black for Python, Tidyverse for R): docstring, comments