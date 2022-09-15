Recognizing that there is a fine line between creating documentation for additional context within the DCRMR editorial process and needlessly duplicating official GitHub documentation, this wiki document will be a conglomerate of external links, workflow examples, and best practices regarding creating branches and forking repos for future DCRMR development.

# What is a branch and how do i create one?
A [branch](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) is a way to develop features, fix bugs, or add additional instructions to DCRMR as a unit of work.  [Instructions on how to create new branches are found here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository).  Branches and pull requests should be managed carefully and merged back into the main branch as soon as a public review process has ended and after the changes are approved by the DCRMR editors and chief editors.

# Why would i create a branch for DCRMR?  Can you give me an example?
The editors and Chief editors have embarked upon adding instructions to DCRMR for DCRM(G).  The Keepers run the DCRMRtheBook script on the main branch to provide the Chief editors with the most recent version of the text within the rbms-bsc/DCRMR repository.  The Chief editors and editors use the resultant GoogleDocs to create, suggest, and approve changes to the DCRMR text.  The Chief editors handoff the annotated GoogleDocs to the Keepers.  The Keepers create a new branch and put all edits and commits for Graphics instructions into this branch, **N.B.** not the main branch itself.  Once the DCRMR text+Graphics instructions are ready for review, the Keepers switch to the Graphics branch of the repository and create the internal/external review GoogleDocs using the markdown files enriched with the graphics instructions. Again, any additional edits from the review would be added to the Graphics branch.

# How do i know when i need to create a new branch?
A branch solves an issue.  The answer to this question is: what is the issue?  We recommend keeping branches to fulfill distinct purposes and break development into smaller units of work.  Think about which files will be affected and how they will be affected.  Is there overlap?  Will you have to manage a bunch of conflicts upon merging into the main at the end?  Here are examples of previous branch usage:
* Updating the Minimal Mistakes jekyll theme
* Creating, editing, and reviewing the glossary
* Updating a Chapter page
* Adding a new Element page
* Experimenting with fonts and examples formatting
* Testing formatting of tables and brevigraph graphics


# What is a fork and how do i create one?
A [fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) is an exact copy of a repository as it exists in time, in DCRMR we use forks to experiment with code changes and conduct internal/external reviews of instructions before officially publishing those instructions within the main repository itself.  [Instructions for creating forks are here](https://docs.github.com/en/get-started/quickstart/fork-a-repo#forking-a-repository).  There can only be one fork per Github account and the [official development fork](https://github.com/dcrmr/dcrmr.github.io) for the RBMS RDA Editorial Group should always be created and owned by the [DCRMR account](https://github.com/dcrmr).  

# How do i sync a fork?
It is vitally important that this fork be synchronized with the main repository as often as possible using the “fetch upstream” command.  [Instructions for syncing forks are here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork).

# What should i name the fork?
In order for the structure of the URLS within the test fork to function exactly as they do in the official bsc.rbms.info website, the custom domain the fork **must** be named [username] / [username.github.io].  See [Change the URL of my GitHub Pages Page](https://github.community/t/change-the-url-of-my-github-pages-page/10313).  
For example:  
dcrmr / dcrmr.github.io  
ladylazarus3 / ladylazarus3.github.io  

# Why would i create a fork for DCRMR?  Can you give me an example?
The Keepers have finished adding all instructions for Graphics into a branch of the rbms-bsc repository.  Now it is time for the Editors to conduct an internal/external review of the DCRMR text with these added instructions.  The Keepers publish and sync the Graphics branch from the rbms-bsc/dcrmr to the development fork.  The Keepers change the “Source” for the DCRMR development fork to build the website from the Graphics branch instead of the main branch (Settings > Pages).

# Where do i submit issues on the rbms-bsc / DCRMR repo or the fork?
We recommend that all issues and branches be contributed to the [rbms-bsc/DCRMR](https://github.com/rbms-bsc/DCRMR) repository in the event that a development fork needs to be deleted and/or refreshed for any reason. 

# What if a branch isn’t showing up on the fork?
We further recommend that branches from the main repository are [fetched from the upstream](https://stackoverflow.com/questions/30131530/git-sync-to-upstream-newly-created-branch-not-showing-in-my-fork) and published to the development fork as needed.

# How do i know when to make a new fork?
Generally, you shouldn’t have to make a new fork unless it serves a purpose that the official DCRMR development fork can not. 

# What else should i do when setting up a new fork?
You should delete the robots.txt and sitemap.xml from the forked repository as soon as possible.  This is so that the development pages will not be indexed on Google.  If you are creating a fork for BSC or public review, consider changing the “url” and “repository” values in the config.yml as well as creating a new google custom search engine (the search engine on a development fork will continue to bring back results from the main repository unless changed).  Now would also be the time to add contributors (Settings > Contributors).

# Why would i have more than one fork?  Can you give me an example?
The DCRMR+Graphics instructions are currently under public review with the Bibliographics Standards Committee (BSC) and the Chief Editors have already shared the development text and development website URL with the reviewers.  However, this is also an ideal time for further testing and development of the Jekyll theme by the Keepers.  Since these are two different units of work and the files have very little overlap, the development can be done simultaneously in different forks pointing to different source branches.

# The internal/external review is over.  Should i delete the development fork?
No.  You shouldn’t have to delete the fork.  You can delete the GitHub Pages environment (Settings > Environments > Trash can icon).  This will remove the development website from Github pages when you don’t want it publicly available.  You can redeploy the environment again later as needed.  In the event you need to delete a fork the instructions are here (Settings > Options > Danger Zone > Delete this repository).  DO NOT DELETE THE rbms-bsc / DCRMR repository by mistake lest you upset the Keepers mightily.

## Creation & latest update  
Created: 2022-01-03 by kKD  
Latest update: 2022-08-24 by kKD (main branch switchover)