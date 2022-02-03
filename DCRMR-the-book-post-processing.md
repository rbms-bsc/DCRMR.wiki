### General Word things

Under Style Set, selection Custom - DCRMR. (ALT has this saved locally; in the future, we'll try to get something consistent within the script or in a location where it can be imported.)

In Styles, modify Hyperlink -- change the font size to 11, un-select bold.

### Cover

Insert cover. If you're using GitHub Desktop, you can find it in /DCRMR/assets/pictures.

Add title, "Descriptive Cataloging of Rare Materials (RDA edition)", before cover. Format Style as Title.

### Header

* Left hand side:  
  * Descriptive Cataloging of Rare Materials (RDA edition)  
  * Compiled [date]  
* Right hand side:  
  * p. [page number]  

Recommend decreasing font size for header.

### Delete

Can use global find/replace:
{: .no_toc }
{: .no_toc .text-delta }
TOC {:toc}
{:target="_blank"}
[from new scripts]
layout: single type: docs title: 
sidebar: nav: "docs" ---

Permalinks following page titles. NOTE: you can't use a global delete because the URL varies by page.

"Contents:" at the top of each element. NOTE: do not use a global delete for "Contents:" -- it is wanted on Chapter pages and in some Examples. In Appendix K, retain "DCRM Contents" and re-enter the DCRM content list.

Delete hyperlinks -- select all text (ctrl+A) then hit Ctrl+Shift+F9

### Tables

i.01.6 - Bold table headers; you may have to adjust the width of the Abbreviation column

0.4.15.1 - the Early letterforms table doesn't import. Replacement method as of Feb. 3, 2022: screencap the table in deployment and insert the images in the Word doc; you'll have to do it in small sections -- I've been doing one screencap per row. Don't forget to add the footnote "[a]See 0.4.23.1."

0.4.16.1 - Bold table title and table headers. Format to add All borders.

0.4.74.2 - Bold table title. Format to add All borders.

Appendix J - bold heading row. Add borders to edge of table and between rows (outside boarders and inside horizontal borders).

Appendix K - bold heading rows. Add borders to edge of table and between rows.

### Formatting

Reformatting the style allows the navigation bar and table of contents to work correctly.

Reformat Element headers from Style "Title" to Style "Heading 1". Recommend updating Heading 1 style to match Title (highlight Title, then select Update Heading 1 to match selection). C

NOTE: make sure each chapter and element page has a header. One way to find relevant pages is to search for "Element information" (this will get you to the top of the element pages) and "Contents:" (this will get you to the chapter pages, although you'll need to scroll up). However, you will need to manually skim the Preface, Introduction, General rules, Appendices, and Under Construction (Chapter 4, 4.21, Chapter 7, 7.21).

NOTE: in Preface, convert "Editor" etc. to "Heading 3"

NOTE: you can customize your keyboard shortcuts in Word to make assigning Style Heading 1 faster; File - Options - Customize Ribbon - Keyboard Shortcuts: Customize - Categories: Styles - Commands: Heading 1. [ALT: customizations saved locally as "DCRMR"; Ctrl+1 = Header 1, etc.]

### Lists

Lists import incorrectly. Sometimes list items collapse into a paragraph with no line breaks; other times a "+" or "*" imported, but Word doesn't recognize it as a list; sometimes a list is converted to a numbered list that doesn't start at "1". 

Check and reformat unordered lists at:
* Acknowledgments
* i.01.4.1
* 0.1.34.1
* 0.1.35.1 (make sure numbered sub-list under "Preferred sources of information in different languages or scripts" is correct)
* 0.1.7.1
* 0.3.1.1
* 0.4.25.1 
* 0.4.31.4 
* 0.4.31.5 
* 0.4.88.2 
* 0.4.94.05
* 1.21.381.1 
* 6.21.4235.1
* 6.22.31.1
* 6.23.3.1
* 6.27.3.1
* 9.3.25.1
* 9.4.25.1
* Appendix A.A1

Convert numbered list to lettered list ("a) ... b) ... c)")
* 1.21.372.1
* 3.21.37.1
* 3.21.37.3
* 6.21.424.6
* 9.34.3.2
* 9.45.3.2

Convert imported numbered list to correctly numbered list ("1) ... 2) ... 3) ...")
* 9.3.38.4

### Subfield markers

Subfield markers ($) do not import correctly. Check:
* Appendix A - A1
* Appendix A - A2
* Appendix A - A6

### Images

Recommend copying folders and files from DCRMR/assets to same folder as DCRMR the book. It makes inserting images at, e.g., 6.215.44.2, easier if they're already local.

Images break upon import. 

When searching in Word, `^g` finds graphics. You may have to use Advanced Find / Find and Replace.

NOTE: you can't delete all graphics because there are divider bars at end of each element page.

Delete navigation arrows that imported at the of each .md file. You may need to delete extra spaces if deleting the navigation arrows resulted in a completely blank page. 

Replace images with text (review gdocs) or image (for publication) at the following instructions:

0.4.16.3 - delete images in Example; replace with /DCRMR/assets/pictures/transcription/ye.png. 

0.4.23.4 - insert image in Example; DCRMR/assets/pictures/transcription/And-Iehu-said-Vnto.png

0.4.61.1 - delete image in Example; replace with /DCRMR/assets/pictures/[rum]-1.png.

0.4.62.1 - delete image in "Amico[rum?] example; replace with /DCRMR/assets/pictures/[rum]-1.png.

6.215.44.2 - delete images in example comments. Replace with appropriate image from /DCRMR/assets/pictures/phys-desc/.

6.215.44.75 - delete image in Example. Replace with /DCRMR/assets/pictures/phys-desc/Hebrew-alphabetic-signature.jpg.

### Formatting tweaks

Edit superscripts [Word shortcut keys: ctrl + shift + +], using deployment as guide, at:
* 0.4.385.2
* 0.4.86.1
* 6.215.44.3

Edit smallcaps [Word shortcut keys: ctrl + shift + K], using deployment as guide, at:
* 0.4.24.1
* 1.25.352.1

Indent Examples
* don't forget the transposition exemplars in Element order on chapter pages for Chapter 1 (Title), 2 (Statement of Responsibility), 3 (Edition), 5 (PPDM), and Chapter 8 (Series)

### Table of Contents

Once all other edits are completed, insert a Table of Contents immediately before the Preface.

In Word, you can automatically generate a ToC. Select References/Table of Contents/Custom table of contents. "Show levels: 1" will have it show Heading 1 entries, which is the Element-level.

After it generates, you'll need to insert a page break between the ToC add the Preface. 

Then update the ToC page numbers. Select References/Update Table/Update page numbers only.

### Uploading and posting

Export the file as a PDF. 

Deprecate the previous PDF and upload this one to the GitHub Repository. The PDFs live in /DCRMR/assets/pdfs.

Change the file name of the previous PDF to "DCRM RDA edition YYYY MM DD", where "YYYY MM DD" is the date it was compiled (present in the header).

Upload the new PDF. If necessary, change its name to "DCRM RDA edition". The link in the Preface should still work, since the filename is the same.