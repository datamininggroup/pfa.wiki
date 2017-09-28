## Release Manager 

The PFA working group will nominate a release manager to review and track issues and commits.  

## Issue Tracking

Changes to the standard are made to either correct defects (bug fixes) or support new features (including enhancements to existing features). Every request for a change should be tracked as a Github issue. The life-cycle of an issue includes the following statuses:

| Status   |      Description    |
|----------|-------------|
|NEW| 	Newly reported change request|
|FEEDBACK| 	DMG requests more information from the reporter|
|ACKNOWLEDGED| 	Issue is being reviewed, investigated, or discussed to be accepted|
|CONFIRMED| 	Issue has been accepted and is waiting to be assigned|
|ASSIGNED |	Issue has been assigned and, hopefully, is being worked on. A target version has also been identified for the issue|
|GROUPREVIEW| 	Assignee has worked on the issue, and it is ready for the group to review on a call. If the group needs more information, this is toggled back to Assigned. If approved, this moves to Resolved|
|RESOLVED| 	Proposed changes for issue have been finalized and DMG proceeds to vote on the resolution. The issue is assigned to the release manager to track votes|
|CLOSED|	If resolution required a change in the standard, the change has been approved and merged into appropriate branch. If no change was required, DMG closes issue with "no action required"|

## Change Management

The PFA change management process is present below, broken down to five different tasks: reporting new issues, reviewing active issues, resolving issues, planning releases, and releasing new versions.

### Report a New Issue

A new issue can be reported to identify a defect of the published standard, request an enhancement, or propose new feature. Go to Report Issue page and enter all relevant information. Please make sure you select a category, indicate severity, enter a descriptive enough (but short) summary, and provide a full description. If necessary, you may use the additional information field to add extensive details. You may also upload files related to the issue.

### Issue Review

Issues are being reviewed by the PFA Working Group on the regular calls. The review has three goals:

    Review and vote on any GROUPREVIEW issues.
    Quickly assess and update issues not yet accepted (NEW, FEEDBACK, and ACKNOWLEDGED). Discussed issues may be rejected (CLOSED), accepted (CONFIRMED), or require further assessment (FEEDBACK or ACKNOWLEDGED). In some cases, critical issues may be ASSIGNED and scheduled for an forthcoming release.
    Review and discuss proposed resolutions for active (ASSIGNED) issues. Issues remain in that status while the resolution is being worked on and until a final resolution is approved.

### Release Planning

The PFA Working Group will allocate CONFIRMED issues in future version releases. Each issue tied to a particular version is ASSIGNED to DMG member. The assignee (or owner) of the issue is the lead person responsible for the resolution of the issue (see below).

When a new version is planned, the release manager creates the corresponding approved branch for the version our of the latest version of the master branch (see Source Control above)

### Resolving an Issue (Proposals)

The assignee (owner) of an issue takes the lead for making and updating a proposal to resolve the issue. The owner must:

    Create a new .prehtml document and attached to relevant issue in Mantis. NOTE: for small changes, this can sometimes be bypassed and handled by the release manager.
    Modify files and/or create new files as necessary to reflect the proposed changes. Proposed changes should NOT be specially marked in the HTML files (no need to mark new text as red or strike through deleted text).
    Run scripts to check, correct, and generate html from the prehtml files.
    Email the group about your changes and update the issue in Mantis.

This process requires familiarity with GIT and the ability to run the /bin/makeHTML.py script. It also requires sufficient access privileges to the PMML GIT repository. If, for some reason, you cannot execute all the tasks yourself, you may identify someone as your "proxy committer" (e.g. the release manager).

Proposed changes checked in the source control system or MantisBT are reviewed by DMG during the regular issue review calls. The GIT web browse facilities, including differences between version, can be used to review changes. If recommendations for further changes are made, the owner repeats the change steps above in preparation for the next review.
Resolution Approval

When no more changes are recommended for an issue, the resolution is ready to be voted on. The status of issue changes to RESOLVED. At the same time, it is assigned to the release manager who announces (by email) the call for vote and tracks submitted votes.

Upon approval, the working branch for the issue is merged or added to the appropriate version approved branch by the release manager. The release manager also marks the corresponding issue as CLOSED.
Version Release

When all issues associated with a particular (target) version are closed, that version is ready to be released and made publicly available as the new standard. The release manager has to perform the following tasks:

    Manage and make sure issues resolved in Mantis are incorporated into Sourceforge, then mark the Mantis issue as closed.
    Use the /bin/makeHTML.py script to validate the branch, generate the final html and xsd
    Update pages like Changes, Output, Conformance, to include any changes in the new version
    Publish the released version onto the DMG web site, including the new XSD.
    Publish the released files as a ZIP archive on SourceForge.
    Create a branch in Sourceforge with the new release number.




## Version control

The PFA Working Group will use feature branch workflow for development workflow, with release process following [this post](http://endoflineblog.com/oneflow-a-git-branching-model-and-workflow). 
1. Developer A creates a feature/fix/chore/doc branch, do development there.

2. Feature completed, make a pull request, developer A should also squash redundant commits before merge. If this pr is created for a github issue, you should create the pr with [resolve issue #XX](https://github.com/blog/1506-closing-issues-via-pull-requests) in the description.
   
   To squash your latest 3 commits, you can `git rebase -i HEAD~3`, then choose which commit to squash.

3. The release manager will review the code, make comments, then give a final sign off

4. Developer A merge to master, and **click "Delete branch"**

   Before merging your branch, if there is another developer merged it and now your branch has conflict, you can:
```
git checkout master
git pull origin master
git checkout feat/branch
git pull origin feat/branch
git rebase origin/master
git push -f origin feat/branch
```


### Pull Requests

- Put "\[[keyword](https://help.github.com/articles/closing-issues-using-keywords/)\] \[issue number\]" in pull request descriptions.
- Describe what you changed in this pull request
- Connect pull requests to issues

### Commit Messages

[commit messages]: #commit-messages

[(Details here.)][2]

The format is:

    <type>(<scope>): <subject>

    <body>

    <footer>

- Allowed `<type>`:
  - feat
  - fix
  - docs
  - style
  - refactor
  - test
  - chore
- Allowed `<scope>`:
  - Anything specifying the place of the committed changes.
- `<subject>` text:
  - Imperative present tense
  - First letter not capitalized
  - No period at the end

## Style

Follow the [style guide](https://github.com/datamininggroup/pfa/wiki/Style-Guide).

## Review

An issue is only considered finished if it's merged. So leave enough time for review and 1~2 iteration of further developments after review. 

