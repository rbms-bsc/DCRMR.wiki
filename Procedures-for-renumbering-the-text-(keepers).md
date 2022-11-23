## General guidelines
* DO reach out to elder keepers for help as needed
* DO NOT renumber alone.  You will absolutely confuse yourself and regret your life

## Terminology
For clarity within this wiki page, all terms will be capitalized. This is not practice in the DCRMR text.

**Target File**   
A target file is a markdown file containing the linear numbering for an element (e.g., all citations starting with “1.23” are contained within the markdown file named Other-title-information.md which is the target file).

**Target Keeper**  
The keeper of the text editing linear citation numbering within the target file.

**Auxiliary Files**  
Auxiliary files are markdown files containing the cross-reference numbering for an element (e.g., all citations starting with “1.23” that appear anywhere in the text besides the file name “Other-title-information.md” are considered auxiliary files).

**Auxiliary Keeper**  
The keeper of the text editing cross-reference citation numbering across the entire text (excepting the target file).

## Procedure

### Consulting the renumbering spreadsheet
1. Open the renumbering Google spreadsheet created during the [first pass for integrating text steps](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-integrating-updated-text-into-DCRMR-for-keepers-of-the-text#first-pass-for-integrating-updated-text).
      * [Example of a previous renumbering spreadsheet](https://docs.google.com/spreadsheets/d/1SVYnrLyE9osWKLPPCkv1f1TmGinv19rgA0iJ7aXmbBI/edit#gid=0)
2. Confirm that each grouping of citation numbers (e.g., a group of citations starting with the same chapter and element number) are highlighted with the same color.  Alternate colors between groups of citations.
3. Scroll to the bottom of the spreadsheet before moving onto the next steps.  Remember, renumbering always needs to start at the end of the text and proceed forward towards the beginning.

### Renumbering the Target File (Target Keeper)
1. Navigate to the [rbms-bsc/DCRMR](https://github.com/rbms-bsc/DCRMR) repository on Github.com.
2. Select the current development branch from the dropdown menu.
3. Navigate to the _pages folder and into the subfolder containing the Target File.
4. Click on the filename of the file to be edited and click the pencil button at the top of the screen to open the raw file for editing.
5. Renumber all the citations within the markdown file that require editing for that group of numbering edits.  Remember to use Y.Y. for newly-added or altered citations.  Follow any procedures related to [Temporary citation numbers for editorial work](https://github.com/rbms-bsc/DCRMR/wiki/Temporary-citation-numbers-for-editorial-work).
6. Once the renumbering edits are completed, **stop and wait** for the Auxiliary Keeper to finish the renumbering edits on the Auxiliary File as outlined below.

### Renumbering the Auxiliary Files (Auxiliary Keeper)
1. Open the GitHub Desktop application and fetch the most recent version of the current branch by pressing the “Fetch origin” button.
2. Navigate to the current root folder of the repository (Repository menu > Show in Explorer).
3. Navigate to the _pages folder.
4. Left click and drag over all the folders and markdown files contained in the _pages folder.
5. With all the files highlighted, right-click on one of the markdown files and select “Edit with Notepad++” to open all of the files within the _pages folder in the Notepad++ editor all at one time.
6. Press Ctrl+F to bring up the ‘Find’ dialogue box and search for the very last depreciated number in the spreadsheet by filling in the “Find what:” text box and clicking the “Find All in All Opened Documents” button.
7. Visually confirm and hand-edit all found instances of the depreciated citation number with the new citation number that are found in Auxiliary Files (i.e., in the case where the citation numbers start with “1.23” you will not be editing the citations within “Other-title-information.md” but rather every cross-reference citation in the text besides the ones contained within the Target File).  Do not globally change the text by using Find/Replace.
8. Continue to find, confirm, and hand-edit all the cross-references within a group (i.e., work through all cross-references starting with the same chapter and element number, such as all citations in the renumbering spreadsheet starting with “1.23”).  Again, find each depreciated number, visually confirm, and hand-edit it with the new number starting with the lowest number listed first.)
     * Take special care when finding and hand-editing three digit citations.  The results will bring up many hits to comb through.  The Auxiliary Keeper will also need to hand-edit any links where a section title has been changed (e.g., citation number for 1.23.29 changes to 1.23.3.Y.Y and the url link to the edited section header changes to /DCRMR/title/Parallel-title-proper/#1233yy-general-rule)
9. Once the Auxiliary Keeper is confident with the changes for a grouping of citation numbers, save all files that have been altered (File > Save All).
10. **Close all the files** in the Notepad++ editor (File > Close All).
11. Once the edits are saved and closed, **stop and wait** for the Target Keeper to finish the edits on the Target File before consulting the diff file together as outlined below.

### Consulting the diff file together
1. The Auxiliary Keeper will verbally call out the total number of files edited as they appear within the diff file.  
     * The “diff” appears in the Github Desktop application under the “changes” tab.  It constitutes a log of all historical changes to the files.  The text appearing in red highlighting is the unedited text.  The text appearing in green highlighting is the edited text.  In some cases, the green and red highlighting might extend over both the label and URL portions of a hyperlink (e.g., both the `[label text](/and/url/text/#citation-number)`)
2. Beginning with the first file, the Auxiliary Keeper will verbally walk through every cross-reference citation change made while the Target Keeper will double check the changes against the Target File.  The conversation goes something like this:
     * Auxiliary Keeper: “citation number 1.215.31.1 changed to citation number 1.215.3.1.Y.Y.”  
     * Target Keeper: “Yes.  Correct.  Next.”  
     * Auxiliary Keeper: “citation number 1.215.31.2 changed to citation number 1.215.3.2.Y.Y.”  
     * Target Keeper: “Yes.  Correct.  Next.”  
     * And so on.  This verbal call and response is key to making sure no errors have been made in the cross-reference renumbering process.  
3. Repeat this verbal call and response for every file in the diff.
4. Once both Keepers are confident in the changes for a group of citation numbering edits, they proceed to commit their changes to the development branch as outlined below.

### Committing renumbering changes to the repository
1. The Target Keeper will name their commit (e.g., “renumber Parallel title proper (target)”) and add additional description and commit their changes to the branch containing the current release using Github.com’s web interface.
2. The Auxiliary Keeper will press the “Fetch origin” button within GitHub Desktop and bring down the Target Keeper’s changes.
3. The Auxiliary Keeper will name their commit (e.g., “renumber Parallel title proper (aux)”) and add additional description and commit their changes to the branch containing the current release using the Github Desktop application.
4. The Auxiliary Keeper will push their changes back to the origin and re-open all of the _pages files within Notepad++.

### Repeating the cycle
1. The Target and Auxiliary Keepers continue this cycle of editing, consulting, and committing until the top of the renumbering spreadsheet is reached.

## Creation & latest update

Created: 2022-11-06 by alt  
Latest update: 2022-11-23 by kKD (populated placeholder page with contents of the keeper gdoc draft)