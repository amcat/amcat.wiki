# AmCAT version numbers and git branching model

This document describes the branching model / policy for AmCAT development

Note: The branching model is mostly based on [this post](https://www.google.com/url?q=https%3A%2F%2Fbarro.github.io%2F2016%2F02%2Fa-succesful-git-branching-model-considered-harmful%2F&sa=D&sntz=1&usg=AFQjCNHVQyxPQ6w1W77AjaCfk8NynG7G8A). Version numbers are based on the [pip recommendations](https://www.python.org/dev/peps/pep-0440/#version-scheme)

General: `master` is the only long-lived branch. Besides master, we have `feature-...` and `release-X.Y` branches. 

Normal development:

 - master is tagged with the upcoming release, i.e. `release-3.5.dev0`
 - In 'normal' times, almost all development happens directly in `master`
 - If desired, complex and uncertain changes can be made in feature branches

Pre-release:

 - When it is time to release a new version, `master` is temporarily put in feature freeze / bugfix only
 - master is tagged as the upcoming release candidate, i.e. `release-3.5rc0`
 - Remaining bugs in the new release are ironed out in the `master` branch 
 - New features are developed in feature branches 

Release: (i.e., when the first release candidate is ready)

 - A release branch is branched off from master (e.g. `release-3.5`), and tagged as release (e.g. `3.5`)
 - Master is tagged as development for the upcoming release (e.g. `release-3.6.dev0)
 - All feature branches can now be merged back into master
 - Bugfixes to release are cherry picked by master as appropriate (or the other way around)
 - If a new release is ready after bugfixes or backported features (the horror!), the release branch head is tagged 3.5.1, etc