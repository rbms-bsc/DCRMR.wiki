These instructions have been written by someone using Microsoft Word for Microsoft 365. 

## Preparation

Save a copy of _composed.docx, renaming it, e.g., "DCRM RDA edition 2022_2_0_0.docx". (It doesn’t matter what you name it; the goal is to have an unmodified copy in case you need it because something when sideways during post-processing.)

Modify the following styles in Word:
* Title
   * Format
      * Font
         * Font style: Regular
         * Size: 26
         * Font color: dark blue [Text 2; in blue column 1, 2nd from bottom]
      * Paragraph
         * Alignment: Left
         * Default level: Body text
         * Indentation: Left 0”; Right 0”
         * Spacing: Before 0 pt; After 15 pt
         * Line spacing: 0
         * Don’t add space between paragraphs of the same style
* Heading 1
   * Format
      * Font
         * Font style: Regular
         * Size: 26
         * Font color: Font color: dark blue [Text 2; in blue column 1, 2nd from bottom]
      * Paragraph
         * Alignment: Left
         * Outline Level: Level 1
         * Indentation: Left 0”; Right 0”
         * Spacing: Before 0 pt; After 15 pt
         * Line spacing: single
         * Don’t add space between paragraphs of the same style
      * Border
         * Custom
            * On the diagram, select the horizontal line that’s at the bottom border
* Hyperlink
   * Format
      * Font 
      * Cambria (Body)
      * Font style: Regular
      * Size: 12
   * Note: The Hyperlink Style needs to be edited to match the default Body Text; this selection is based on the defaults in my version of Word. Later all of the hyperlinks are removed, and that way the text that used to be a hyperlink will match the rest of the text in font selection, style, and size.

## Title and cover

Insert cover. If you're using GitHub Desktop, you can find it in /DCRMR/assets/pictures/DCRMBcover_DarkBlue.png.

Add title, "Descriptive Cataloging of Rare Materials (RDA edition)", before the cover. Format Style as Title.

You may need to shrink the cover so that it fits on the same page as the title.

## Header

Create a header for the document.

Left hand side:  
* Descriptive Cataloging of Rare Materials (RDA edition), release [release number]  
* Compiled [Month DD, YYYY]  

Right hand side:  
* p. [page number]  

Decrease header font size to 9.

Select the "different first page" option so that the header only appears from p. 2 on.

## Delete

Can use global find/replace:  
{: .no_toc }  
{: .no_toc .text-delta }  
TOC {:toc}  
{:target="_blank"}  
layout: single type: docs title:   
sidebar: nav: "docs" ---  

Permalinks following page titles. NOTE: you can't use a global delete because the URL varies by page; however, you can search for “permalink” to find them.

"Contents:" at the top of each element. NOTE: do not use a global delete for "Contents:" -- it is wanted on Chapter pages and in some Examples. In Appendix K, retain "DCRM Contents" and re-enter the DCRM content list.

Delete hyperlinks -- select all text (ctrl+A) then hit Ctrl+Shift+F9

## Tables

i.01.6 - Bold table headers; you may have to adjust the width of the Abbreviation column

0.4.15.1 - the Early letterforms table doesn't import. Replacement method as of Feb. 3, 2022: screencap the table in deployment and insert the images in the Word doc; you'll have to do it in small sections -- I've been doing one screencap per row. Don't forget to add the footnote "[a]See 0.4.23.1."

0.4.16.1 - Bold table title and table headers. Format to add All borders. Delete first row (“Brevigraphs” and empty cells) and add Brevigraphs above table as its title.

0.4.74.2 - Bold table title. Format to add All borders. Delete first row (“Forms of W” and empty cells) and add Forms of W above table as its title.

Appendix J - bold heading row. Add borders to edge of table and between rows (outside borders and inside horizontal borders).

Appendix K - bold heading rows. Add borders to edge of table and between rows.

## Formatting

Reformatting the style allows the navigation bar and table of contents to work correctly.

Reformat Element headers to Style "Heading 1". 

NOTE: make sure each chapter and element page has a header. One way to find relevant pages is to search for "Element information" (this will get you to the top of the element pages) and "Contents:" (this will get you to the chapter pages, although you'll need to scroll up). However, you will need to manually skim the Preface, Introduction, General rules, Appendices, Glossary, Changelog and the pages under construction (Chapter 4, 4.21, 5.1, Chapter 7, 7.21).

NOTE: in Preface, convert "Editor" etc. to "Heading 3"

NOTE: you can customize your keyboard shortcuts in Word to make assigning Style Heading 1 faster; File - Options - Customize Ribbon - Keyboard Shortcuts: Customize - Categories: Styles - Commands: Heading 1.

## Lists

Unordered lists that need checking:
* Acknowledgments -- delete extra line breaks
* 0.1.35.1 - make sure the sub-list under "Preferred sources of information in different languages or scripts" is numbered and correct
* 6.23.3.1 -- delete extra line breaks

Indent lettered list ("a) ... b) ... c)") if they are not the full text of the instruction
* 3.21.37.1
* 6.21.424.6

Lettered lists that are okay as-is:
* 1.21.372.1
* 3.21.37.3
* 9.34.3.2
* 9.45.3.2

Numbered list ("1) ... 2) ... 3) ...")
* 9.3.38.4 -- indent Examples under no. 3 for visual clarity

For reference, a full list of unordered lists in the text: 
Acknowledgments
* i.01.4.1
* 0.1.34.1
* 0.1.35.1 (with ordered (numbered) sub-list)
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

## Images

Recommend copying folders and files from DCRMR/assets to same folder as DCRMR the book. It makes inserting images at, e.g., 6.215.44.2, easier if they're already local.

When searching in Word, `^g` finds graphics. You may have to use Advanced Find / Find and Replace.

NOTE: you can't delete all graphics because there are divider bars at end of each element page that are wanted. Additionally, you don’t want to delete out the early letterforms and brevigraphs.

Delete lines that imported at the top of each page

Delete navigation arrows that imported at the of each .md file. You may need to delete extra spaces if deleting the navigation arrows resulted in a completely blank page. 

## Formatting tweaks

Edit superscripts [Word shortcut keys: ctrl + shift + +], using development deployment as guide, at:
* 0.4.385.2
* 0.4.86.1
* 6.215.44.3 (superscript pi and superscript chi)

Edit smallcaps [Word shortcut keys: ctrl + shift + K], using development deployment as guide, at:
* 0.4.24.1
* 1.25.352.1

## Table of Contents

Once all other edits are completed, insert a Table of Contents immediately before the Preface.

Add "Table of Contents", formatted as Header 1.

In Word, you can automatically generate a ToC. Select References/Table of Contents/Custom table of contents. "Show levels: 1" will have it show Heading 1 entries, which is the Element-level.

After it generates, you'll need to insert a page break between the ToC and the Preface. 

Then update the ToC page numbers. Select References/Update Table/Update page numbers only.

## Uploading and posting

Export the file as a PDF. The filename should be, e.g.,  "DCRM RDA edition release 2022_2_0_0.pdf", with the release number included in the file name.

In the development branch, save it in /DCRMR/assets/pdfs.

Check links to the PDF in the development branch to make sure they link to the forthcoming release. There are two direct links to the PDF in the text: the Preface and the Changelog page. (Note: the links won’t work until after the release, when the new PDF goes from the development branch into the main branch.)

## Creation & latest update  

Created: 2022-02-03 by alt  
Latest update: 2023-06-04 by alt (fixed line breaks)
