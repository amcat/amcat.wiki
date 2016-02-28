# AmCAT development branching model

This document describes the branching model / policy for AmCAT development

Note: This model is mostly based on [this post](https://www.google.com/url?q=https%3A%2F%2Fbarro.github.io%2F2016%2F02%2Fa-succesful-git-branching-model-considered-harmful%2F&sa=D&sntz=1&usg=AFQjCNHVQyxPQ6w1W77AjaCfk8NynG7G8A).

Normal development:

 - There is only one long-lived branch: `master`
 - In 'normal' times, almost all development happens directly in `master`
 - If desired, complex and uncertain changes can be made in feature branches

Pre-release:

 - When it is time to release a new version, `master` is temporarily put in feature freeze / bugfix only
 - Remaining bugs in the new release are ironed out in the `master` branch 
 - New features are developed in feature branches 

Release: (i.e., when the first release candidate is ready)

 - A `release-3.x` branch is branched off from master, and tagged 3.x.0
 - All feature branches can now be merged back into master
 - Bugfixes to release are cherry picked by master as appropriate (or the other way around)
 - If a new release candidate is ready after bugfixes, the 3.x branch head is tagged 3.x.y