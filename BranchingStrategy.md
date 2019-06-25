Branching Strategy
==================
This page outlines the branching practices adopted in developing Publishous. The strategy is based on [Microsoft's Release Flow](https://docs.microsoft.com/en-us/azure/devops/learn/devops-at-microsoft/release-flow), which is a robust strategy that enables both continuous development and continuous delivery.

There are, however, some exceptions that are outlined below.


Branch Types
------------
The source code is structured into the following different types of source code branches.

- Main Integration Branch
- Development Branch
- Release Branch
- Bug Fix Branch


### Main Integration Branch
All branches are created off of this main integration branch, `master`. This branch is also configured as the default branch in the repository. When a branch for a new feature, bug fix or release is created, it is always created from the `master` branch. The fact that all branches are created from the `master` branch and eventually merged back into the same branch, ensures that the same bugs will never occur in the product again.


### Development Branch
Each new feature or piece of functionality is created in a separate development branch. Development branches are placed in the `topic` folder, for instance `topic/<topic name>`. Development branches are always linked to the work item describing the work to be done in that development branch.

The topic name should be prefixed with the ID of the work item linked to the development branch. For instance, the development branch linked to a feature (ID: 437) that describes versioning, could be `topic/437-versioning`.

A development branch can be linked either to a **Feature**, **User Story** or **Task**.

When the work in a development branch is completed, it should be integrated with the default branch `master`. This is done using Pull Requests, as described below.


### Release Branch
Release branch description coming...


### Bug Fix Branch
Bug fix branch description coming...


Pull Requests Into `master`
-------------------
When a piece of functionality has been completed in a development branch, (the _Feature_, _User Story_ or _Task_ has been implemented), or when a bug fix has been completed in a bug fix branch, the changes must merged into the default branch, `master`.

This is always done through Pull Requests. A Pull Request is created from the source branch targeting the `master` branch. Pull requests represent the change log of Publishous, since they link to whatever work item that describe the changes. They also give us the ability to formally validate and audit the changes being made to the main integration branch with all the functionality that pull requests offer.

A pull request should always be linked to at least one work item, the work item that describes the changes introduced in the pull request. Further, there should be at least one reviewer added to the pull request. The pull request should not be completed, before the reviewers have approved the pull request.

When the pull request is completed, the source branch should normally be deleted, unless the work will still continue in that branch. All linked work items should also be completed to signal that they are done. In practice, this will close _Feature_, _User Story_ and _Task_ work items, and mark _Bug_ work items as resolved.

By _should_, we mean that it is highly recommended and good practice, but not required.


Forward Merging Changes
-----------------------

Forward merging refers to the process of merging changes from the default branch `master` into each development or bug fix branch. Preferably this should be done as soon as changes are merged into `master` from other branches.

This ensures that development work in different branches is based on the latest changes in the default branch, `master`, and that the development branches do not start to diverge too much from the default branch.

Sometimes there will be conflicts, but it is far better to deal with conflicts in small batches instead of piling up a large amount of conflicts to the end, just before the development branch is pull requested into `master`, because then resolving all conflicts will be much labourious.

Forward merge often and regularly!