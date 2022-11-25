1. Sign in as dcrmr-development.
2. Sync GitHub Desktop.
3. From the [rbms-bsc/DCRMR](https://github.com/rbms-bsc/DCRMR/) page, use the drop-down menu to navigate to the current development branch.  
![A screen capture of GitHub.com with an option from the branch dropdown menu outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Merge-pull-request/image3.png)  
4. From the contribute drop-down menu, click the “Compare” button.  
![A screen capture of GitHub.com with the "Compare" button outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Merge-pull-request/image4.png)  
5. Github will compare the main branch with the current development branch and give a message on whether the branch can be automatically merged.  Below this message are tabs that list the commits in the current development branch and that list all of the files changed.  
![A screen capture of GitHub.com with the "Able to merge" message outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Merge-pull-request/image2.png)   
6. Remember, the best way to manage conflicts is to prevent them altogether ([Helpful video on resolving conflicts](https://www.youtube.com/watch?v=mOJazBNrG-c)).
7. Press the green “Create pull request” button.  
![A screen capture of GitHub.com with the "Create pull request button" outlined with a green box.](https://github.com/rbms-bsc/DCRMR/blob/main/assets/pictures/wiki/Merge-pull-request/image1.png?raw=true)  
8. Write the summary of the changes in the branch. Recommend using release summary from Changelog.  Make sure to change any links in the release summary to reflect the production environment.
9. Create pull request.
10. Merge pull request. Use ‘Create a merge commit’ NOT Squash and merge or Rebase and merge.
     * A Squash and Merge will result in a cleaner merge history, but will make it less obvious when commits took place and by whom and are harder to revert in the future, if needed.  For these reasons, we strongly advocate for utilizing merge commits when editing DCRMR.  [ADD NOTE RE: WHY LATER?]
11. Confirm and merge.
12. Don’t delete the merged branch.

## Creation & latest update

Created: 2020-08-19 by kKD  
Latest update: 2022-11-25 by kKD (renamed page; updated with revised text and images from gdocs drafts)
