Development Practices
=====================

This document outlines the development practices adopted in the development work of Publishous.

- [Branching Strategy](Branching-Strategy) - How source code branches are created and used.
- [Work Item Types](Work-Item-Types) - How different work items types are used when developing Publishous.


Azure DevOps
------------
We are currently working on Publishous in an Azure DevOps project where we have both our backlog, source code and build automation for Publishous. We use Github currenlty only for this wiki.

You can access the Azure DevOps project with the links below.
- [Feature Backlog](https://dev.azure.com/chosense/Publishous/_backlogs/backlog/Publishous/Features?showParents=true)
- [Source Code Repo](https://dev.azure.com/chosense/_git/Publishous)



Additional Guidance
-------------------

### Committing Changes
When committing changes to the source control, the commit can be associated with the work item that describes the changes being committed. This can easily be done by adding adding the work item ID to the commit comments, prefixed by a hash, for instance "Implemented saving vertices to the graph database. \#475".

This will automatically link the commit to the work item, and when a pull request is created, all linked work items will automatically be linked to the pull request.