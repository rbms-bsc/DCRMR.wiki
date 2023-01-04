When changes have been committed to the DCRMR Development branch, the development environment (i.e., the development website) has to be synced in order to display those changes.  This documentation will walk through the steps of syncing the development fork, which is the basis of the development environment.  

1. Open the Github Desktop application and “Fetch origin” for the rbms-bsc/DCRMR repository for the current development branch to bring any changes down to your local remote clone, if needed.  
![A screen capture of GitHub Desktop with Fetch Origin button outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Sync-dev-fork/image3.png)  

2. On the [rbms-bsc/DCRMR github.com](https://github.com/rbms-bsc/DCRMR) page, navigate to the current development fork (e.g., dcrmr/dcrmr.github.io) in your browser by clicking the “# fork” listing in the About section on the right-hand side of the screen.  
![A screen capture of GitHub.com with the current number of forks outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Sync-dev-fork/image2.png)  

3. From the drop-down menu, select the current development branch.  
![A screen capture of GitHub.com with a branch outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Sync-dev-fork/image4.png)  

4. Click the “Sync fork” drop-down menu and press the green button to update the branch.  (NOTE: You will need to be logged in with commit access to the development fork.)  NOTE: **DO NOT** press the red "Discard ## commits" button (now, or like, ever).
![A screen capture of GitHub.com with the "Update branch" button outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Sync-dev-fork/image1.png) 

5. Github will redeploy the current development environment.  It may take 2-3 minutes for the web site to redeploy.  A yellow dot will indicate that the rebuild is in progress.  A green checkmark indicates that a build is complete and successful.

## Creation & latest update

Created: 2022-11-08 by alt  
Latest update: 2023-01-04 by kKD (updated with message about unfortunate red button of doom)