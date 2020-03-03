## Maintaining the List 

Designated members of the Federal LCA Commons Technical Working Group and their contractors and associates 
maintain the list.

Maintainers should work directly from the master branch. See [Install-for-Maintainers](Install-for-Maintainers).

The general responsibilities of list maintenance include responding to Federal LCA Commons member and external contributor
pull requests that follow the guidance for [contributions](Contributing) to the list and mappings, and either
 rejecting, recommending further edits,
or approving and merging those into the master list, then [rebuilding](Rebuild-the-List) the list after verifying functionality.
All decisions should be well-documented in the pull request comments.

Before approving and merging changes, we recommend running the appropriate tests in the forked repository from which changes 
are being pulled, which are the same tests described in
[Adding-to-Flow-List](Adding-to-Flow-List]) and [Creating-or-Editing-FlowMappings](Creating-or-Editing-FlowMappings), 
depending on whether changes are made to the flow list input files or flowmapping files, to verify functionality before merging into the code base.

Flow changes to the flow list, after rebuilding the list, use the [compare old list script](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/scripts/compare_old_flowlist.py)
 to document and review changes from the previous version of the list to the new list.

