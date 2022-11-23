1. Log into the [rbms-bsc/DCRMR](https://github.com/rbms-bsc/DCRMR) repository with the dcmr-development account.
2. Click the “# branches” link next to the dropdown menu listing current branches.  
[pic1]
3. Click the “New Branch” button.  
[pic2]  
4. Type in a branch name, use the main brain as the Branch source, and click the green “Create branch” button.  Branch names should always start with the current year and month, followed by a one or two word title about the contents of the branch.  For example: “YYYY-DD-Branch-Name”.  
[pic3]  
5. If necessary, follow the directions under [DCRMR Wiki: Best practices for forks and branches](https://github.com/rbms-bsc/DCRMR/wiki/Best-practices-for-forks-and-branches) to create the dcrmr-development / dcrmr-development.github.io fork.  Ideally, the dcrmr-development fork will already be created for you to use.  
6. Log into the GitHub Desktop application (again, as DCRMR or as an account that has write access to the dcrmr-development / dcrmr-development.github.io fork).  Navigate to the *main branch of dcrmr-development / dcrmr-development.github.io fork* and click the “Fetch origin” button.  
[pic4]  
7. From the Repository menu, select “Show in Explorer” menu option.  
[pic5]  
8. If necessary, follow the directions under [DCRMR Wiki: The Keeper's Toolbox](https://github.com/rbms-bsc/DCRMR/wiki/The-Keeper's-Toolbox;-or,-setting-up-a-local-environment); or, setting up a local environment to install GitBash.  Ideally, the GitBash installation will have been completed previously.
9. Right-click from the directory containing the dcrmr-development fork’s files and click “Git Bash Here” context-sensitive menu option.  
[pic6]  
10. Verify that you are in the correct repository and in the correct branch by scanning the yellow and blue text above the command prompt before proceeding further. 
11. At the GitBash command prompt, type the following to create the new branch on the development fork:  
**git fetch [YYYY-DD-Branch-Name]:[YYYY-DD-Branch-Name]**  
Where [YYYY-DD-Branch-Name] is replaced by the name of the newly created branch.  *Especially please note the presence of the colon*.  For example:  
**git fetch upstream 2022-11-Graphics-Test:2022-11-Graphics-Test**  
[pic7]  
12. Next at the Git Bash command prompt, type the following to get the current status of the main branch and confirm that the branch is up-to-date with the rbms/bsc DCRMR repository:  
**git status**  
[pic8]  
13. Next at the GitBash command prompt, type the following to make the newly created branch appear on the dcrmr-development forked repository:  
**git push origin [YYYY-DD-Branch-Name]**  
Where [YYYY-DD-Branch-Name] is replaced by the name of the newly created branch.  For example:  
**git push origin 2022-11-Graphics-Test**  
[pic9]  
14. From within the GitHub Desktop application and from the dcrmr-development fork, select the newly created branch which should now appear within the current branch drop-down menu.  
[pic10]  
15. From within the GitHub Desktop application and from the dcrmr-development fork with the newly created branch selected, click the “Publish branch” button.  
[pic11]  
16. Using your favorite browser, navigate to the [dcrmr-development](https://github.com/dcrmr-development/dcrmr-development.github.io) fork on github.com and select the newly created branch from the branches drop-down menu.  
[pic12]  
17. You will now be able to deploy the development environment from this newly created branch (See [DCRMR Wiki: Best practices for forks and branches](https://github.com/rbms-bsc/DCRMR/wiki/Best-practices-for-forks-and-branches)) or sync the fork with ongoing development work with the branch in the rbms/bsc repository (See [DCRMR: Wiki: How to sync the development fork](https://github.com/rbms-bsc/DCRMR/wiki/How-to-sync-the-development-fork)).

Created: 2022-11-22 by alt  
Latest update: 2022-23-11 by kKD (populated placeholder page with text of the keeper gdoc draft; still need to add pics to assets folder)