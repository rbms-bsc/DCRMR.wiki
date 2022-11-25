This document outlines the steps for the DCRMR development cycle. It’s not comprehensive, and it’s anticipated that not all releases will require every step of the cycle – for example, PDFs are only generated for major releases. 

This document assumes a single development branch at a time; this branch may contain multiple updates, but all of the updates are being done within the same set of files. 

If there are multiple development branches, it is strongly encouraged that they not conflict. For example, perhaps one is for CSS updates and the other is for text updates. It is highly recommended that there only be a single development branch for text updates at a time in order to prevent merge conflicts. The only exception to this is if the text being updated is entirely self-contained, such as the [Membership roster](https://dcrmr.github.io/DCRMR/preface/Membership-roster/). 

## Pre-development 
To prepare for the development phase:
* Create a development branch; we recommend naming it something that is succinct but describes the development work being undertaken  
     * See [DCRMR Wiki: Best practices for branches and forks](https://github.com/rbms-bsc/DCRMR/wiki/Best-practices-for-forks-and-branches)  
     * See [DCRMR Wiki: How to create a new branch on rbms bsc and publish it to the dcrmr development fork](https://github.com/rbms-bsc/DCRMR/wiki/How-to-create-a-new-branch-on-rbms-bsc-and-publish-it-to-the-dcrmr-development-fork)  
* For development work that necessitates seeing the updates in context on the development website, set the fork’s environment as the development branch 
     * See [DCRMR Wiki: Best practices for branches and forks](https://github.com/rbms-bsc/DCRMR/wiki/Best-practices-for-forks-and-branches)  
     * See [DCRMR Wiki: How to create a development fork environment](https://github.com/rbms-bsc/DCRMR/wiki/How-to-create-a-development-fork-environment)  
* For development work that encompasses text updates, generate any necessary google docs for editorial group members to work on
     * Run the DCRMR the book script  
          * See [DCRMR Wiki: How to use DCRMR the book.ipynb](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-the-DCRMR-the-book.ipynb)  
     * Do minimal post-processing on _composed.docx, the file that results from running the DCRMR the book script. You want the text you give the editorial group to be clean enough to use, but it doesn’t have to be perfect  
          * See [DCRMR Wiki: DCRMR the book post-processing](https://github.com/rbms-bsc/DCRMR/wiki/DCRMR-the-book-post-processing)
     * Split _composed.docx into multiple .docx files; each .docx file will eventually become a google doc  
          * One google doc per chapter has worked well thus far  
          * If there is a possibility of architectural changes, include a page that’s generated from the Table of Contents. This will allow editorial group members to note where changes to the architecture of the text need to occur; this may be the addition, deletion, or renaming of pages (preliminaries, elements, appendices and other back matter)  
     * Transfer the .docx files into the google drive folder dedicated for the development task  
     * Open the .docx files and then save them as gdoc files  
          * This has been the cleanest and fastest conversion process we’ve found thus far, although there are probably easier ways  
* For work that touches on the text or any other file within the DCRMR repository, assign a keeper ex officio to liaise with the relevant subgroup and attend subgroup meetings  

## Development 
The development phase may be long and iterative, involving one or more editorial subgroup and multiple rounds of review, or it may be very short, involving a single keeper doing a bugfix. Not all steps outlined below will be necessary for every release.

All work occurs within the development branch.

### Development, editorial group
When the editorial group or subgroup has finished a phase of their work and have passed it to the keepers of the text:  
* Add, delete, or rename pages within the site architecture as necessary (e.g., new preliminary, chapter, element, or appendix pages)  
     * Update the order of the text in the DCRMR the Book script  
     * See [DCRMR Wiki: Renaming or adding element pages: best practices and checklist](https://github.com/rbms-bsc/DCRMR/wiki/Renaming-or-adding-element-pages:-best-practices-and-checklist)
     * See [DCRMR Wiki: How to maintenance the custom sidebar navigation menu](https://github.com/rbms-bsc/DCRMR/wiki/How-to-maintenance-the-custom-sidebar-navigation-menu)
* Integrate the editorial group’s edits into the text of the repository
     * See [DCRMR Wiki: Procedures for integrating updated text into DCRMR for keepers of the text](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-integrating-updated-text-into-DCRMR-for-keepers-of-the-text)
* Renumber the text as necessary
     * See [DCRMR Wiki: Procedures for renumbering the text (keepers)](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-renumbering-the-text-(keepers))
     * See [DCRMR Wiki: Citation number maintenance and deprecation](https://github.com/rbms-bsc/DCRMR/wiki/Citation-number-maintenance-and-deprecation), especially the [During development](https://github.com/rbms-bsc/DCRMR/wiki/Citation-number-maintenance-and-deprecation#during-development) section
* Update the development fork; this will automatically re-deploy and update the development website
     * See [DCRMR Wiki: How to sync the development fork](https://github.com/rbms-bsc/DCRMR/wiki/How-to-sync-the-development-fork)
* Generate new google documents for the editorial group members to work on
     * See above, in Pre-development

Repeat until ready for external review.

### Development, external review
There are two kinds of external review: BSC review and public review.

For BSC review:
* The chief editors generate a feedback form 
* Link to the form at the top of the chapter pages `([Google Doc for BSC review](https://docs.google.com/LINK){:target="_blank"})` on the development branch and then sync the updates to the development fork
* Generate a full-text copy of the DCRMR development text as a .docx file; this will be distributed to select reviewers for a holistic, full-text review
     * It does not need to have full post-processing done to it
     * The header will be 
          * DEVELOPMENT DRAFT Descriptive Cataloging of Rare Materials (RDA edition) DEVELOPMENT DRAFT
          * Compiled [Month DD, YYYY]
     * Name the file “development draft dcrm rda edition YYYY-MM-DD”
     * Note: we’ve selected not to watermark the file as a draft because that can make it difficult to read the text
     * See [DCRMR Wiki: How to use DCRMR the book.ipynb](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-the-DCRMR-the-book.ipynb) and [DCRMR Wiki: DCRMR the book post-processing](https://github.com/rbms-bsc/DCRMR/wiki/DCRMR-the-book-post-processing)
* Generate chapter-level google docs (see above)
* (Feedback may also come to the `dcrm.rda[at]gmail[dot]com account`)

After BSC review, remove the link to the review form at the top of the chapter pages in the development branch and then sync the updates to the development fork

The chief editors will review BSC feedback and start the “Development, editorial group” cycle as necessary.

For external review:
* The chief editors generate a feedback form 
* Link to the form at the top of the chapter pages (Please submit any comments and feedback via the `[Public Review of DCRMR Feedback Form](https://docs.google.com/LINK){:target="_blank"}.)`
* Generate a full-text copy of the DCRMR development text as a .docx file; this will be distributed to select reviewers for a holistic, full-text review
     * It does not need to have full post-processing done to it
     * The header will be
          * DEVELOPMENT DRAFT Descriptive Cataloging of Rare Materials (RDA edition) DEVELOPMENT DRAFT
          * Compiled [Month DD, YYYY]
     * Name the file “development draft dcrm rda edition YYYY-MM-DD”
     * Note: we’ve selected not to watermark the text because that can make it difficult to tread the text
     * See [DCRMR Wiki: How to use DCRMR the book.ipynb](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-the-DCRMR-the-book.ipynb) and [DCRMR Wiki: DCRMR the book post-processing](https://github.com/rbms-bsc/DCRMR/wiki/DCRMR-the-book-post-processing)
* Generate chapter-level google docs (see above)
* (Feedback may also come to the `dcrm.rda[at]gmail[dot]com` account)

After public review, remove the link to the review form at the top of the chapter pages in the development branch and then sync the updates to the development fork.

The chief editors will review public feedback and may start the “Development, editorial group” cycle as necessary.

## Pre-release 

Prior to a release:
* Draft updates to the [DCRMR FAQs](https://github.com/rbms-bsc/DCRMR/wiki/DCRMR-FAQs), consulting and collaborating with the chief editors as appropriate
* Run a check for broken links
* Update the Changelog
     * Add link to “View DCRMR [version number] release details” for previous release
     * See [DCRMR Wiki: Changelog versioning system](https://github.com/rbms-bsc/DCRMR/wiki/Changelog-versioning-system)
* Convert [interim (.Y.Y) citation numbers](https://github.com/rbms-bsc/DCRMR/wiki/Interim-citation-numbers) to permanent citation numbers
     * See [DCRMR Wiki: Citation number maintenance and deprecation: pre-release](https://github.com/rbms-bsc/DCRMR/wiki/Citation-number-maintenance-and-deprecation#pre-release)
* Update the deprecated citation numbers lists (in the wiki and in assets/citations)
     * See [DCRMR Wiki: Citation number maintenance and deprecation: Updating the deprecated citation numbers list](https://github.com/rbms-bsc/DCRMR/wiki/Citation-number-maintenance-and-deprecation#updating-the-deprecated-citation-numbers-list) 
* Generate a new PDF and upload it to assets/pdfs in the development branch; update the PDF link in the preface for the new release (major release only)
     * Note: the PDF link in the Preface won’t work until after the release is life; it has to be constructed so that it points to the [assets/pdfs folder](https://github.com/rbms-bsc/DCRMR/tree/main/assets/pdfs) on the main branch, but the new PDF won’t be in that folder until after the development branch is merged into the main branch
     * See [DCRMR Wiki: How to use DCRMR the book.ipynb](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-the-DCRMR-the-book.ipynb) and [DCRMR Wiki: DCRMR the book post-processing](https://github.com/rbms-bsc/DCRMR/wiki/DCRMR-the-book-post-processing)

## Release and post-release 

Doing a release comprises, in essence, merging the development branch into the main branch. This will update the text and any associated files and assets. GitHub will re-deploy the DCRMR website (https://bsc.rbms.info/DCRMR/), and the release will be live. See [DCRMR Wiki: How to merge a pull request](https://github.com/rbms-bsc/DCRMR/wiki/How-to-merge-a-pull-request/).

### Immediate bugfixes

After the release:
* Run a check for broken links
* If the site architecture was updated, regenerate the sitemap. See [DCRMR Wiki: How to generate a sitemap and request reindexing via the Google Search Console](https://github.com/rbms-bsc/DCRMR/wiki/How-to-generate-a-sitemap-and-request-reindexing-via-the-Google-Search-Console)

If there are broken links and/or the sitemap was re-generated, create a new branch to fix the broken links and/or save the updated sitemap; these are considered bugfixes. In the bugfix branch, update the changelog and version numbering to include the bugfix release, then merge the bugfix branch into the main branch.

Once the new sitemap has been uploaded into the main branch, request reindexing from Google. See [DCRMR Wiki: How to generate a sitemap and request reindexing via the Google Search Console](https://github.com/rbms-bsc/DCRMR/wiki/How-to-generate-a-sitemap-and-request-reindexing-via-the-Google-Search-Console). 

Once the release is stable and everything is working as expected, notify the chief editors of the successful release. 

### Supporting documentation

Update the [DCRMR FAQs](https://github.com/rbms-bsc/DCRMR/wiki/DCRMR-FAQs).

Review [DCRMR Wiki](https://github.com/rbms-bsc/DCRMR/wiki) documentation, especially the [Citation numbers](https://github.com/rbms-bsc/DCRMR/wiki#citation-numbers) and [Keepers’ guidance](https://github.com/rbms-bsc/DCRMR/wiki#keepers-guidance). Update Wiki pages as necessary for, e.g., changes in practices, workflow, or recommended tools. 
### Branches and forks clean-up

Tidy up old development branches
* For bug fixes and minor releases, we retain the most recent development branch (the one that was just merged) and delete the previous branch
* Retain a major release development branch until the next major release
* At the time of a major release, also delete any bug fix/minor release branch associated with the previous release

Housekeeping in the development repository, held by [GitHub: dcrmr-development](https://github.com/dcrmr-development)
* Log in as dcrmr-development
* Update main branch on development fork
* Delete stale branches in development fork (i.e., all but most recent merged branch)
* Unpublish development website (Settings / Pages / [three dot menu])
     * Double check by visiting https://dcrmr-development.github.io; you should get a 404 error (refresh if necessary)

## Creation & latest update

Created: 2022-11-22 by alt  
Latest update: 2022-11-25 by kKD (updated placeholder page with text from gdoc draft)