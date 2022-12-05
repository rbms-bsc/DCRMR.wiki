1. Log into the [rbms-bsc/DCRMR](https://github.com/rbms-bsc/DCRMR) repository with the dcmr-development account.
2. Click the “# branches” link next to the dropdown menu listing current branches.  
![A screen capture of GitHub.com with the current number of branches link outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image10.png)  
3. Click the “New Branch” button.  
![A screen capture of GitHub.com with the "New branch" button outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image1.png)   
4. Type in a branch name, use the main brain as the Branch source, and click the green “Create branch” button.  Branch names should always start with the current year and month, followed by a one or two word title about the contents of the branch.  For example: “YYYY-DD-Branch-Name”.  
![A screen capture of GitHub.com displaying the Create branch and branch name dialog box](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image6.png)  
5. If necessary, follow the directions under [DCRMR Wiki: Best practices for forks and branches](https://github.com/rbms-bsc/DCRMR/wiki/Best-practices-for-forks-and-branches) to create the dcrmr-development / dcrmr-development.github.io fork.  Ideally, the dcrmr-development fork will already be created for you to use.  
6. Log into the GitHub Desktop application (again, as DCRMR or as an account that has write access to the dcrmr-development / dcrmr-development.github.io fork).  Navigate to the *main branch of dcrmr-development / dcrmr-development.github.io fork* and click the “Fetch origin” button.  
![A screen capture of GitHub Desktop with the Current repository drop-down menu, the Current branch drop-down menu, and the Fetch orgin button outlined in green boxes.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image7.png)  
7. From the Repository menu, select “Show in Explorer” menu option.  
![A screen capture of GitHub desktop with the "Show in Explorer" Repository menu option outlined with a green box](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image12.png?raw=true)  
8. If necessary, follow the directions under [DCRMR Wiki: The Keeper's Toolbox](https://github.com/rbms-bsc/DCRMR/wiki/The-Keeper's-Toolbox;-or,-setting-up-a-local-environment); or, setting up a local environment to install GitBash.  Ideally, the GitBash installation will have been completed previously.
9. Right-click from the directory containing the dcrmr-development fork’s files and click “Git Bash Here” context-sensitive menu option.  
![A screen capture of a right-click context sensitive menu in Windows explorer with the "Git Bash Here" option outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image9.png)  
10. Verify that you are in the correct repository and in the correct branch by scanning the yellow and blue text above the command prompt before proceeding further. 
11. At the GitBash command prompt, type the following to create the new branch on the development fork:  
**git fetch upstream [YYYY-DD-Branch-Name]:[YYYY-DD-Branch-Name]**  
Where [YYYY-DD-Branch-Name] is replaced by the name of the newly created branch.  *Especially please note the presence of the colon*.  For example:  
**git fetch upstream 2022-11-Graphics-Test:2022-11-Graphics-Test**  
![A screen capture of Git Bash "git fetch upstream" code snippet](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image4.png)  
12. Next at the Git Bash command prompt, type the following to get the current status of the main branch and confirm that the branch is up-to-date with the rbms/bsc DCRMR repository:  
**git status**  
![A screen capture of Git Bash snippit of code for a git status command](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image8.png)    
13. Next at the GitBash command prompt, type the following to make the newly created branch appear on the dcrmr-development forked repository:  
**git push origin [YYYY-DD-Branch-Name]**  
Where [YYYY-DD-Branch-Name] is replaced by the name of the newly created branch.  For example:  
**git push origin 2022-11-Graphics-Test**  
![A screen capture of a git bash push origin command example.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image11.png)  
14. From within the GitHub Desktop application and from the dcrmr-development fork, select the newly created branch which should now appear within the current branch drop-down menu.  
![A screen capture of GitHub Desktop branch drop-down menu with an available branch outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image5.png)  
15. From within the GitHub Desktop application and from the dcrmr-development fork with the newly created branch selected, click the “Publish branch” button.  
![A screen capture of GitHub desktop with the "Publish branch" button outlined with a green box](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image2.png)  
16. Using your favorite browser, navigate to the [dcrmr-development](https://github.com/dcrmr-development/dcrmr-development.github.io) fork on github.com and select the newly created branch from the branches drop-down menu.  
![A screen capture of GitHub.com with the name of the development fork and a branch from the branch dropdown menu outlined with green boxes.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Create-new-branch-publish-to-dev-fork/image3.png)  
17. You will now be able to deploy the development environment from this newly created branch (See [DCRMR Wiki: Best practices for forks and branches](https://github.com/rbms-bsc/DCRMR/wiki/Best-practices-for-forks-and-branches)) or sync the fork with ongoing development work with the branch in the rbms/bsc repository (See [DCRMR: Wiki: How to sync the development fork](https://github.com/rbms-bsc/DCRMR/wiki/How-to-sync-the-development-fork)).
18. Always remember to make development-related edits to the development branch in the rbms-bsc/dcrmr repository NOT in the development branch on the dcrmr-development/dcrmr-development.github.io repository.

Created: 2022-11-22 by alt  
Latest update: 2022-12-05 by kKD (added reminder about location of development edits)