Work Item Types
===============

The development work efforts of Publishous uses different types of work items as described below.

Epic
----
Epics are used to group features together into groups that represent value propositions, high-level functionality or similar things. Epics can be abstract in nature but should contain a description of the goal the epic tries to reach.

Feature
-------
Features represent released functionality, release units. The release of the product can be based on the features completed for a release. A feature must not be an ongoing endeavour, and it must have a clear description
Features represents functionality that supplies added value to the product and its users. Features must describe concrete functionality that is needed to realize the epic's goal each feature is associated with.

User Story
----------
Features are broken down into user stories. A user story might not add value to the product, but it represents production ready code. If features need to be integrated into the default `master` branch, they can be pull requested also at a user story level. For details on how pull requests are used, see [Branching Strategy](BranchingStrategy.md).

Task
----
User stories are broken down into task that are required to complete the user story. If possible, task should have work estimates as _remaining hours_.

Bug
---
Bugs are used to describe problems found in releases.

Further Reading
---------------
For more information on how different work items are used, see this [Azure DevOps documentation](https://docs.microsoft.com/en-us/azure/devops/learn/agile/scale-agile-large-teams).