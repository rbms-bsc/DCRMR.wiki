## BEFORE YOU BEGIN (please read this section carefully)

Before creating a new Glossary Page, consider if there is any economy to be had by combining certain letters of the Alphabet together (for example XYZ) or unnecessary glossary pages that may be due to no entries for that letter.  These decisions will have considerable impact on the linking between individual terms and should be thought out completely and thoroughly ahead of time.  Any expansion or contractions of Glossary Letter pages could mean significant amounts of rework and relinking of terms for previously drafted portions of glossary text.  When making the decision to combine pages (or not) consider foremost, these factors: the ease of use by a user of the text, conservation of clicks, logical organization of information, and extreme length of pages for users to navigate through.  It's a balance and i doubt there is a "right" answer.  You've hereby been warned, please don't give the Keepers of the text (or yourselves) extra work by having everyone reformat a bunch of links unnecessarily. :)  Find something that works for you, be flexible, and try to stick with whatever it is you decided.

With that being said, have fun! :) 

# Glossary Re-write assignment related tasks

1. Compare definitions between DCRM Manuals and finalize any changes needed to the terms, definitions, and references from the [re-write assignment](https://docs.google.com/document/d/1UPA_KQew1o-OLlzNX6HIgF7-yVNC3HWWmbCqgEoi6iU/edit).
1. Consider opening a [Github issue](https://github.com/rbms-bsc/DCRMR/issues) for any unresolved issues within the Glossary.  In cases of ambiguity, consult with the [DCRMR Editor](mailto:dcrm.rda@gmail.com) directly.

# Glossary Page template related tasks
1. Navigate to the [DCRMR Editorial guidelines wiki](https://github.com/rbms-bsc/DCRMR/wiki).
1. Navigate to the [Template: Glossary Page Template for DCRMR](https://github.com/rbms-bsc/DCRMR/wiki/Template:-Glossary-Page-Template-for-DCRMR)  sub-page.
1. Click the grey "edit" button in the top right-hand corner of the Entity template sub-page.
1. Click in the box and copy/paste the file's entire contents to your clipboard.

# Create a new Markdown file within the appropriate chapter the DCRMR
Creating a new Markdown file can be done in two ways (probably more):
1.  Use Notepad to create a file on your local computer and save it with the file extension "*.md".  This file will be "pushed" to GitHub at a future point.
1. Create a new file within the glossary chapter in the [_pages](https://github.com/rbms-bsc/DCRMR/tree/master/_pages) chapter/file directory by navigating within the glossary and clicking the white "Create new file" button at the top-right corner of the screen.

# Name the Markdown file
1. Name the file.  The name of the file should be the name of the entity according to these conventions: 1) capitalize Glossary 2) use a hyphen to connect the capitalized letter of the alphabet the Glossary page represents.  3) use ".md" as a file extension (for example, "Glossary-L.md").
1. Regardless of where or how the file is created, paste the contents of the [Template: Glossary Page Template for DCRMR](https://github.com/rbms-bsc/DCRMR/wiki/Template:-Glossary-Page-Template-for-DCRMR) sub-page from your clipboard to the contents of the new Markdown file.

# Editing the new Markdown file's SAML header
1. The Markdown file will have the following section at the top:

`---`

`layout: single`

`type: docs`

`title: Glossary Letter`

`permalink: glossary/Letter/`

`sidebar:`

`   nav: "docs"`

`---`

**NB:** It is extremely important that this header be filled in properly and according to proper conventions for GitHub to understand where the glossary page fits into the web-page's hierarchical structure and link the file properly.  Here is an example of this area filled out correctly which can be extrapolated from:

`---`

`layout: single`

`type: docs`

`title: Glossary C`

`permalink: glossary/C/`

`sidebar:`

  `nav: "docs"`

`---`

# Editing the new Markdown file's contents

1. Work term by term in alphabetical order from the spreadsheet.
1. The term should be bold and formatted as a heading.
1. The term will be followed by a definition.
1. The definition will be followed by a relationship to another entry/reference formatted in italics.
1. The relationship will be followed by the entry/reference.
1. The Entry/reference will be formatted in bold and acts as a link between entries within the glossary.

For example:

`## **Term-in-bold.** 
[Definition of term].  *See also in italics* **[bolded see also term](/DCRMR/glossary/Letter/#bolded-see-also-term).**`

becomes:

## **Title proper.**
The chief title of a publication, together with any title information preceding the chief title and any alternative title.  This definition excludes parallel titles and any other title information following the chief title.  *See also* **[Chief title](/DCRMR/glossary/C/#chief-title).**

## Finishing up
Now, that the rough draft of a Glossary page is completed.  There is only 25ish more to go! ;)  No seriously, great work.  Remember to commit (that is, save) your work to GitHub via a pull request.  This can be done by the save button at the bottom of a screen if using the GitHub create file method or by adding your file to the appropriate DCRMR chapter/file directory using GitHub Desktop.  One more Glossary Page is complete!  Yeay!