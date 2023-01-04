# Purpose of this documentation

Occasionally a DCRMR release will call for an RDA element to be renamed or for new pages to be added for additional RDA elements that were not previously included within the DCRMR text.  This documentation outlines a maintenance checklist of tasks to limit the amount of broken links within the text.

# Checklist for renaming an element page in DCRMR

1. Rename the *.md file within the _pages folder.  
`On-carrier-unit-with.md`  
2. Open the renamed *.md file and adjust the "title" and "permalink" at the yaml section at the top of the file's contents.  
`title: 9.34 — On carrier unit with`  
`permalink: /DCRMR/additional-notes/On-carrier-unit-with/`  
3. Adjust the embedded links within navigational arrows on the previous and next pages following the new *.md file according to the order of the text.  
`[![Left Arrow](https://rbms-bsc.github.io/DCRMR/assets/pictures/navigation/Arrow_Left.png "9.34 — On carrier unit with")](/DCRMR/additional-notes/On-carrier-unit-with/)`  
`[![Right Arrow](https://rbms-bsc.github.io/DCRMR/assets/pictures/navigation/Arrow_Right.png "9.34 — On carrier unit with")](/DCRMR/additional-notes/On-carrier-unit-with/)`  
4. Edit the title and permalink on the chapter page according to the order of the text.  
`## Contents:  
{: .no_toc }  
...   
[9.34 — On carrier unit with](/DCRMR/additional-notes/On-carrier-unit-with/)   
...   
`
5. Edit the navigation.yml file within the _data folder to reflect the title and permalink to the page (see [DCRMR Wiki: How to maintenance the custom sidebar navigation menu](https://github.com/rbms-bsc/DCRMR/wiki/How-to-maintenance-the-custom-sidebar-navigation-menu)).  
`      - title: "9.34 — On carrier unit with"  
        url: /DCRMR/additional-notes/On-carrier-unit-with/`  
6. Update the order of the text within the DCRMRthebook.ipynb within the _Python Scripts for Keepers folder.  
`... 'On-carrier-unit-with.md.docx',  ...`  
7.  Open all *.md files within the _pages folder (drag overall files and right click "Edit with Notepad++) to find and replace all instances of previous title and permalink within the text.  Save all files.  
7. Test the navigation between the pages on localhost.  
8. Update changelog draft.
9. Commit changes.  

## Example of a previous element renaming
Commit named [2022-09-28 Manifestation described by architectural changes](https://github.com/rbms-bsc/DCRMR/commit/f4b981b10e901f6be061e57ac02aa260b5f94a97)


# Checklist for adding an element page in DCRMR
It is easier to just copy and paste a short *.md file (e.g, Note on [identifier for manifestation](https://bsc.rbms.info/DCRMR/identifiers/Note-on-identifier-for-manifestation/) is fairly short) than to create one a completely new one from scratch. 
1. Copy and paste an *.md file into the appropriate _pages subfolder
2. Open the file and edit the title and permalink at the top of the file in the yaml section
3. Replace contents of file with [placeholder text](https://bsc.rbms.info/DCRMR/mathematical-details/) or editor approved text from the release.
3. Adjust the embedded links within navigational arrows on the previous and next pages following the new *.md file according to the order of the text.
4. Add the title and permalink on the chapter page according to the order of the text.
5. Edit the navigation.yml file within the _data folder to add the title and permalink to the page (see [DCRMR Wiki: How to maintenance the custom sidebar navigation menu](https://github.com/rbms-bsc/DCRMR/wiki/How-to-maintenance-the-custom-sidebar-navigation-menu)). 
6. Add the file to the order of the text within the DCRMRthebook.ipynb within the _Python Scripts for Keepers folder. 
7. Test the navigation between the pages on localhost.
8. Update changelog draft.
9. Commit changes.

# Release cycle into the main branch
1. Before merging the release into the main branch, run a broken link checker and fix any broken links
2. After merging the release into the main branch, use [XML-sitemaps](https://www.xml-sitemaps.com/) to generate and upload a new site map to the root folder.
2. Upload the new XML-sitemap to [Google Console](https://search.google.com/search-console/welcome) (this forces Google to reindex the website).

## Creation & latest update  
Created: 2020-11-19 by kKD  
Latest update: 2023-01-04 by kKD (added note about updating changelog to reflect new architecture)