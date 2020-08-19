# Beginning the pull request review process in GitHub
Navigate to the [list of open DCRMR repository pull requests](https://github.com/rbms-bsc/DCRMR/pulls) and click on the open pull request for an entity/prelim Markdown file that needs processing.
1. Click on the "Files changed" tab.

1. Review the contents of the Markdown file by comparing it with the GoogleDoc re-write assignment and the original DCRM(B) text.  There may be a link to this in the [Order of the Text Spreadsheet](https://docs.google.com/spreadsheets/d/1nP4uJPxj6gbfWPcPusKxAqxBXbQW9HG8uoU1SxZMqq0/edit#gid=0) or you may have to locate the information in the [DCRMR Google Drive re-write folder structure](https://drive.google.com/drive/folders/1ZANngAcswYKZgTLEXK6NkkuJ3ruAqVtd).

# Tips for reviewing the file (things that often go wrong)
1. Most errors will be in the YAML header.  Often, the permalink will need to be edited due to some strange reason or the other.

1. Another common error is that folks will often forget the file extension (e.g. *.md) or the connecting hyphens in the filename.  Make sure the file is named correctly.

1. Double-check the citation numbering throughout the Markdown file and compare the numbering to the [Order of the Text spreadsheet](https://docs.google.com/spreadsheets/u/0/d/1nP4uJPxj6gbfWPcPusKxAqxBXbQW9HG8uoU1SxZMqq0/edit).  New iterations in section numbering **should always be formatted** as headers. 

1. Individual instructions fall underneath section numbering and begin with the decimal one and proceed upwards from there.  When instruction .9 is reached, numbering starts as .91 and up.  Remember, these individual instruction numbers are *still* decimal numbers allowing for infinite expansion.  They are not whole numbers.  It is pretty rare a single section will have more than 9 instructions or an entity page will have more than nine sections, but it can and does happen in the longer rewrite documents.

1. Make any necessary changes to the file by clicking the three dots at the upper-right hand corner of the screen and click "edit file" save your changes by committing to the branch.

1. After you are satisfied with changes, click the "Viewed" toggle button to indicate the file has been reviewed.

# Submitting feedback on the file & merging the file to the base branch
1. Navigate back to the "conversation" tab, and leave helpful comments for the reviewer.  Even more importantly, thank them for their work and positively reinforce their excellent work.  They are really doing you a huge favor by taking on these extra tasks.  Make them feel good about it.

1. Press the green "Merge pull request" button to add the double-checked file to the base branch.

# Troubleshooting stubbron files that don't show up when they are supposed to.
View the page in the most [recent website deployment](https://github.com/rbms-bsc/DCRMR/deployments) to guarantee the newly deployed page actually shows up and deploys as intended.  If it doesn't show up, troubleshoot the following:
* Try a hard refresh of your browser cache of the webpage (Ctrl + F5)
* Double-check the permalink in the YAML header, the file name, and the file extension to make sure everything was composed correctly.
* Double-check the [navigational yaml file](https://github.com/rbms-bsc/DCRMR/blob/master/_data/navigation.yml), the appropriate chapter level file (e.g. [PPDM](https://github.com/rbms-bsc/DCRMR/blob/master/_pages/PPDM/PPDM.md), and the format level [Table of Contents](https://github.com/rbms-bsc/DCRMR/blob/master/_pages/Docs.md) to make sure the navigational links between the various pages are formatted correctly.  Annoyingly, sometimes the *.md file is following proper and correct conventions while the website itself is not.  What can i say, you get what you pay for and we are doing this work for free. :)  Mistakes happen.  GitHub versioning helps make those mistakes more forgiving.
* Try to create a local version of the website on your localhost using bundle jekyll exec serve method in GitBash and then keep an eye on the GitBash error log, sometimes the errors become more obvious that way.
* If none of the above work, um, cry?  Pull your hair out?  Beg the GitHub and cataloging gods for mercy?  IDK.  

# Spreadsheets spreadsheets spreadsheets
1. Assuming the webpage actually shows up as intended, add the link to the deployment of that page to the [order of the text spreadsheet](https://docs.google.com/spreadsheets/d/1nP4uJPxj6gbfWPcPusKxAqxBXbQW9HG8uoU1SxZMqq0/edit#gid=0) in the "Ghub" Link column.
1. Annotate your paper copy of DCRM(B) with the new numbering.
1. Transfer the new numbering to the [Xref for DCRM(B) to DCRMR spreadsheet](https://docs.google.com/spreadsheets/d/1nP4uJPxj6gbfWPcPusKxAqxBXbQW9HG8uoU1SxZMqq0/edit#gid=2022670504) and make sure to add the hyperlinks to the GitHub section level.  The purpose of this xref spreadsheet are numerous:
* To help future DCRMR module writers have a record of what we've done in transfering the DCRM(B) text so they don't have to reinvent the wheel.
* Make sure all relevant instructions were transfered successfully (i.e. we didn't accidentally skip or omit anything)
* Create a crosswalk mapping from DCRM(B) to DCRMR for those deeply familiar with the original text
* Have a handy reference list for when we tackle the index.  The idea being we can use the DCRM(B) to DCRMR as a key to rework the index with the new citations without having to rewrite the entire index from scratch.

## Version history
| Date | Initials | Comment |
| ---| ---| ---|
| 2020-08-19 |kkd |Created version history |