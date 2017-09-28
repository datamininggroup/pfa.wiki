Source Control

We are using GitHub for maintaining issues and specification for PFA, along with branches for approved resolutions and working proposals. We maintain two kinds of branches:

Master Branch
    A single master branch (named master) where the release manager prepares the upcoming version.
Approved Branches
    A separate branch is created and maintained for each released version. This is where all approved proposals for that particular version are merged. Such a branch stems from the latest version of the master branch and is named with the version number followed by the suffix -approved.

In order to reap the benefits of using the source control system, different versions of each file should be easily diff-ed and compared. For this reason, it is critical that checked in files use consistent formatting. 