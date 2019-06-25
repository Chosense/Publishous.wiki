Development Practices
=====================

This document outlines the development practices adopted in the development work of Publishous.

- [Branching Strategy](BranchingStrategy.md) - How source code branches are created and used.
- [Work Item Types](WorkItemTypes.md) - How different work items types are used when developing Publishous.


Additional Guidance
-------------------

### Committing Changes
When committing changes to the source control, the commit can be associated with the work item that describes the changes being committed. This can easily be done by adding adding the work item ID to the commit comments, prefixed by a hash, for instance "Implemented saving vertices to the graph database. \#475".

This will automatically link the commit to the work item, and when a pull request is created, all linked work items will automatically be linked to the pull request.