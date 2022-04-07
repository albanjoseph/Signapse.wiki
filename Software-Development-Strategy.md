# Release Sprints

Development efforts have been split across three major sprints and at the conclusion of each sprint, a release of Signapse has been created. The first sprint has focussed on building a bare-bones video processing pipeline, training neural network models for recognition of hand signs and providing an interface to the user via the command line. The second sprint has re-architected the system to make use of the callback design pattern, integrated unit testing with Google's test framework and provided a GUI for user interaction. In the final sprint, (...) 

For a given release, the `dev` branch is merged to `main` and a release is constructed after integration tests are shown pass. Software on the `main` branch is always ensured to be passing tests, and is always a copy of the latest Signapse release. 


# Branching

GitHub branches have been used to allow parallel work on a range of features in tandem. Branches are always made from `dev` and usually constitute one or two features. When work on a branch is completed, the branch owner may merge to dev locally and push or a pull request can be carried out and approved by another team member, both these approaches have been used. 

# Integration Machines

A key challenge is ensuring feature additions do not break the existing software. To aid with this, GitHub actions have been configured for continuously evaluating the system throughout development. Upon each push, the a test is run which first checks the software runs and builds and then executes the suite of unit tests written. If a merge to `dev` includes a breaking change, the team is notified via email and effort expended to fix problems quickly. 
A separate integration machine builds and hosts documentation for our code-base. This ensures that the written docs are syntactically valid and are always up to date with each `push`. 

# Issues

GitHub issues have been used to divide work among the team. When issues are addressed, their numbers have been included in commit messages where possible. Milestones have been used to assign issue work to the three project sprints, this gives a clear indicator of how much work is required for the next sprint and helps effectively organise efforts to meet the nearest target. 
