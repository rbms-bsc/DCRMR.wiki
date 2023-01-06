## Introduction

Editing and integrating new text into DCRMR can be complicated and fiddly work, especially for a major release that integrates a new format. 

A keeper needs to:
* Make sure the text incorporates all of the edits, deletions, and additions made by the editorial group, as finalized by the chief editor(s)
* Make sure that a change in citation number is reflected in all of links to that section or instruction
* Make sure that deprecated citation numbers are not reused
* Make sure that the style guide has been applied throughout the text ([DCRMR Wiki: Style sheet (full)](https://github.com/rbms-bsc/DCRMR/wiki/Style-sheet-(full)))

It is anticipated that each keeper team will work out their own procedures and methods of updating the text and making sure all of the interconnected pieces remain in alignment. 

What follows are the procedures worked out by ALT and kKD during the initial release of DCRMR and its first update. Because of the many moving parts involved, many of our steps are designed to make sure that our work is double-checked prior to being considered ‘done’ and to minimize the possibility of introducing errors when different parts of the text need to stay in alignment (for example, when updating citation numbers).

Future keepers may find different paths forward to achieve the same goals and revise this page accordingly. [ALT, 2022-11-06]

## General guidelines – DO

Do ask your fellow keeper(s) for help and/or second opinions.

Do reach out to the chief editor(s) with any questions.

Do ask the chief editor(s) if you need clarification about the wanted changes.

Do look at the style guide before editing, especially if it’s been a while ([DCRMR Wiki: Style sheet (full)](https://github.com/rbms-bsc/DCRMR/wiki/Style-sheet-(full))).

## General guidelines – DO NOT

Do not do a global find/replace without thinking it through very, very carefully. 
* Generally, we recommend doing a global find, a manual replace, and then checking the diff files to make sure everything is as wanted

Do not update a citation number without also making sure the links to that number were updated. (See: [DCRMR Wiki: Procedures for renumbering](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-renumbering-the-text-(keepers)).)

## Terminology

For clarity within this wiki page, all terms will be capitalized. This is not practice in the DCRMR text.

First Keeper – the keeper taking lead on updating the text. The first keeper will do the actual edits.

Second Keeper – the keeper who double checks the first keeper’s work. They also serve as a sounding board throughout the process.

Keeper Folder – a dedicated folder to hold all of the keepers’ working documents related to a particular release.

Finalized Edits Copy – the copy of the text with all of the edits (additions, deletions, and changes) made by the editorial group and approved by the chief editor(s); this is sent from the chief editor(s) to the keepers. 

Keeper Copy – the copy of the text with all of the edits (additions, deletions, and changes) made by the editorial group and approved by the chief editors; this copy is not edited by the keepers, although they may comment on it. It lives in the Keeper Folder.

Working Copy – a copy of the Keeper Copy that can be marked up and edited by the keepers. It lives in the Keeper Folder. 

Renumbering Spreadsheet – a spreadsheet that tracks off of the re-numbering required by the edits. It lives in the Keeper Folder.

Semantic Slippage – refers to the ambiguity when a word or phrase may refer to an element (for example, [1.21 Title proper](https://bsc.rbms.info/DCRMR/title/Title-proper/)) or the information recorded in that element (for example, the [title proper](https://bsc.rbms.info/DCRMR/glossary/#title-proper)). 

Localhost – the local environment that displays the DCRMR text in your browser, based on the clone of the repository on your machine; the URL is localhost:4000. (See [DCRMR Wiki: The Keeper's Toolbox; or, setting up a local environment](https://github.com/rbms-bsc/DCRMR/wiki/The-Keeper's-Toolbox;-or,-setting-up-a-local-environment).) 

Development Branch – the branch of the primary DCRMR repository in which edits are made; this is the branch in which keepers will be editing files.

Development Fork – the fork of DCRMR that is synced with the Development Branch at the end of a batch of updates. This is held by a different account than the primary DCRMR repository (currently, this account is GitHub: DCRMR). The Development Fork is used to create the Development Website.

Development Website – created from the Development Fork, the Development Website lets us see what any edits and updates look like in context and as they appear on-line.

## Before integrating updated text

### Update site architecture

If there are new elements, make sure the site architecture is updated so that instructions have a place to go. (See: [DCRMR Wiki: Renaming or adding element pages: best practices and checklist](https://github.com/rbms-bsc/DCRMR/wiki/Renaming-or-adding-element-pages:-best-practices-and-checklist).) 

### Receiving the Finalized Edits Copy

The editorial group works in google docs, annotating and updating the text. Conversations about wordsmithing, etc., may happen in google doc comments, in GitHub discussions, in GitHub issues, in email, in editorial group meetings, or in subgroup meetings. 

The chief editor(s) will finalize the desired edits, additions, and deletions prior to sending the approved revisions to the keepers of the text. From the chief editor(s), the keepers will receive a google doc with all wanted changes listed as “suggestions”. Using suggest mode function makes changes easier for the keepers to see. 

The google doc received from the chief editor(s) is referred to as the Finalized Edits Copy, and it is the basis of the keepers’ work. 

### Create the Keeper Folder

The Keeper Folder is usually a subfolder in google docs that lives in the working folder that’s been used for a release. For example, see the [Keeper Folder for release 2022.2.0.0](https://drive.google.com/drive/u/0/folders/1JLGEp02oTxsY5H5PnTOoDAsfnVB9Q5bP). (This release was referred to as the “summer [2022] edits”, hence the file names.) 

### Create the keepers’ documents

Create two copies of the Finalized Edits Copy in the Keeper Folder. Rename the first copy to, e.g., “keeper copy release ####”; this is the Keeper Copy. Rename the second copy to, e.g., “alt working copy release ####”; this is the Working Copy. 

Note: the Finalized Edits Copy could be named anything, as could the Keeper Copy and the Working Copy. The goal is to have three files: one that stays completely untouched and is as received from the chief editor(s); one that stays almost entirely untouched, although keepers may add comments in it; and one that can be edited as needed while working.

### Create the Renumbering Spreadsheet

If there is any renumbering involved, create the Renumbering Spreadsheet. It has the following columns:
* [Column A] 
   * blank; may be used during renumbering process for tracking
* [Column B] Old number
   * Use when a number won’t be deprecated (for example, when changing an interim citation number or when editing a section title, which necessitates editing links to it)
* [Column C] Deprecated number
   * Use when a citation number will be deprecated
* [Column D] New number
   * In most (all?) cases, this should be an interim citation number, which has “.Y.Y” appended to the number
* [Column E] Change required
   * Explains why the number is changing; this can be particularly useful when something seems off and you’re trying to figure out what is happening or has happened
* [Column F] References that need remapping (deleted instructions)?
   * Notes if instructions are deleted or split, which requires looking at all see and see also references (links) to the instruction to make sure that they’re mapped to the correct new location

The Renumbering Spreadsheet later serves as part of the process for citation number maintenance, so it’s important to have even if the renumbering seems minor or straightforward.

## Integrating updated text

### First pass for integrating updated text

This is a multi-tab – and possibly multi-window – process. I strongly suggest doing edits locally on a clone of the repository and then using GitHub Desktop to push them to the Development Branch.

You’ll want to have open tabs for:
* the Keeper Copy of the edits
* the Working Copy of the edits
* the Renumbering Spreadsheet
* Localhost
* [DCRMR Wiki: Style sheet (full)](https://github.com/rbms-bsc/DCRMR/wiki/Style-sheet-(full)) and/or [DCRMR Wiki: Style sheet (quick reference)](https://github.com/rbms-bsc/DCRMR/wiki/Style-sheet-(quick-reference))

I edit in Notepad++. 

**Make sure you’re working in the Development Branch**. There are two places to check this. First, in GitHub Desktop, the current repository should be "DCRMR" and the current branch should be "[Development Branch name]". Second, when you run GitBash to start your local environment (Localhost), GitBash should say that you’re in, e.g., "~/Documents/GitHub/DCRMR/([Development Branch name])".

When editing, I alternate between:
* the Working Copy
* the *.md file of the element being edited
* Localhost

When editing:
* Consult the [DCRMR Wiki: Style sheet (full)](https://github.com/rbms-bsc/DCRMR/wiki/Style-sheet-(full)) and make sure the style guide is followed. If you’re unsure about how to apply it or interpret something, consult your fellow keeper(s) and/or the chief editor(s)
* Ask if you’re uncertain about an edit (see Consulting with the chief editor(s), below)
   * Keepers see the text very granularly, and we also interact with it differently than the editorial group and the chief editors. That makes us a different set of eyes with a different set of focus. If something seems odd, ask!
* Don’t edit citation numbers until the Renumbering stage

For most edits:
1. Look at the edits in the Working Copy, skimming any associated comments to see if they provide necessary context or elaboration.
2. Copy the edits into the *.md file. This may mean re-keying them or copy and pasting from the Working Copy.
   * If copy and pasting, be very mindful of formatting changes and edit appropriately.
3. Save the *.md file.
4. Check Localhost to make sure everything looks okay. 
5. Mark the edit accepted in the Working Copy and resolve all associated comments.

If a section title has been edited (but not renumbered):
1. Edit the section title in the text.
2. In the Renumbering Spreadsheet, put the section number in the “Old number” column; in the “Change required” column, note that it’s a section title change.
3. Check Localhost to make sure everything looks okay.
Note: section title edits break links to the section titles, because the links use the text in the section title when they’re generated. (For example, the link to 3.21.3, the General Rule in Edition Statement, is: https://bsc.rbms.info/DCRMR/edition/Edition-statement/#3213-general-rule.) Therefore, section titles being renamed are treated like renumbering because all associated references need to be updated.

If a section title has been edited and renumbered, follow the renumbering instructions for released and interim numbers as appropriate.

If a new section or instruction has been introduced:
1. Edit the text.
2. Change the temporary (X.X) citation number assigned by the editorial group to an interim (.Y.Y) citation number.
3. On the Renumbering Spreadsheet, put the interim (.Y.Y) number in the “New number” column; put “section [or instruction] added” in the “Change required” column. 

If a released citation number needs to be changed due to a section/instruction being moved, merged, or deleted:
1. Edit the text as above. But:
2. **Do not change the citation number in the text when editing**. This is taken care of during renumbering. (See [DCRMR Wiki: Procedures for renumbering the text (keepers)](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-renumbering-the-text-(keepers)).) 
   * If you change the citation number in the text when editing, it can throw all of the references to that citation out of alignment when renumbering occurs. We want to keep a tight correlation between a citation number and all references to that citation number.
3. In the Renumbering Spreadsheet:
   * Record the released citation number that will be changed in the “Deprecated number” column. 
   * Determine the new interim (.Y.Y) citation number for the section/instruction, and record it in the “New number” column. If the section/number is being deleted, record “n/a” in the “New number” column.
      * If there are several instructions in the same section that need interim (.Y.Y) numbers, look at them holistically when assigning the interim (.Y.Y) numbers.
   * Record the reason for the change in the “Change required” column.
   * Note any other review or mapping that may be needed in the “References that need remapping (deleted instructions)?” column.

If an interim (.Y.Y) citation number needs to be changed due to a section/instruction being moved, merged, or deleted:
1. Edit the text as above. But:
2. **Do not change the citation number in the text when editing**. This is taken care of during renumbering.  (See [DCRMR Wiki: Procedures for renumbering the text (keepers)](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-renumbering-the-text-(keepers)).) 
   * If you change the citation number in the text when editing, it can throw all of the references to that citation out of alignment when renumbering occurs. We want to keep a tight correlation between a citation number and all references to that citation number.
3. In the Renumbering Spreadsheet:
   * Record the interim (.Y.Y) citation number that will be changed in the “Old  number” column. 
   * Determine the new interim (.Y.Y) citation number for the section/instruction, and record it in the “New number” column. If the section/number is being deleted, record “n/a” in the “New number” column.
      * If there are several instructions in the same section that need new interim (.Y.Y) numbers, look at them holistically when assigning the interim (.Y.Y) numbers.
   * Record the reason for the change in the “Change required” column.
   * Note any other review or mapping that may be needed in the “References that need remapping (deleted instructions)?” column.

#### Final steps for the first pass

When you’ve finished for the first pass, all of the suggested edits in the Working Copy should be accepted and the comments should be resolved. This is your check that you did all of the wanted edits. 

(You’ll probably still accidentally miss one or two, no matter how meticulous you are, but that’s why there’s a second pass.)

The exception will be if you need to seek clarification from the chief editor(s) on an edit (see below). 

Open all of the *.md files in Notepad++. Search all files for “X.X” to make sure that you didn’t accidentally copy a temporary citation number and leave it in the text. 

Once everything looks good (or you’re done for the day), push your local changes to the Development Branch via GitHub Desktop. Then sync the Development Fork with the Development Branch of the main repository; this will allow you to make sure everything looks good live by visiting the Development Website. (See: [DCRMR Wiki: How to sync the development fork](https://github.com/rbms-bsc/DCRMR/wiki/How-to-sync-the-development-fork).)

(Note: sometimes it takes a few minutes for the Development Website to update after the fork has been synced.)

Once the first pass is completed and you’ve updated the Development Fork (and, thus, the Development Website), notify the Second Keeper that you’re ready for the second pass. 

#### Consulting with the chief editor(s) for clarification

Do not hesitate to consult with the chief editor(s) for clarification! 

Common reasons to consult the chief editor(s):
* Questions about Semantic Slippage (e.g., should that "title proper" be a linked to the element page and capitalized, or does it refer to the "chief title of a resource, together with any title information preceding the chief title and any alternative title")
* Parallel edits that seem like they should be in alignment with each other but that vary in, for example, wording or phrasing
* The google documents got very busy plus there are some additional comments, and you can’t quite tell what edit is wanted; usually, the chief editor(s) catch this when preparing the Finalized Edits Copy, but ask if you’re uncertain

If you need to consult the chief editor(s), best practice is to leave a comment at the relevant place in the text on the Keeper Copy (which the Second Keeper consults for the second pass) and the Working Copy. This is particularly true if you’re turning the text over to the Second Keeper for the second pass before all comments are resolved. Don’t forget to update your comment with the resolution of your query.

Depending on the type of consultation, I’ve consulted with the chief editor(s)in different ways. 
* Most commonly is via email (always cc the Second Keeper), although then you need to remember to update/resolve the comments on the Keeper Copy and the Working Copy
* I’ve also commented in the Keeper Copy, using the @ (at) function to flag the chief editor(s); this is best for short, straightforward questions and requires the chief editor(s) have google accounts that they use regularly 
* Finally, particularly for lengthy Semantic Slippage questions, I’ve created a separate google document in the Keeper Folder. This allows me to group like with like, especially if it’s not in text order, and then we can use the comment function for additional commentary as desired. See, for example, the [semantic slippage questions from release 2022.2.0.0](https://docs.google.com/document/d/1xOmCZtY2M4R8WjR6QQovmrSUr4e_i5kasdBSazi_hvo/edit?usp=sharing)

Do whatever works for you, your fellow keeper(s), and the chief editor(s).

### Second pass for integrating text

The purpose of this second pass is to finely tune and double check the edited text as it appears within the development environment against the chief editor(s)' approved changes.  It helps to have two or three computer screens to complete this step.
1. Open the GitHub Desktop application and fetch the most recent version of the current branch by pressing the “Fetch origin” button.
2. Within the Github Desktop application, navigate to the commits containing the integrated text by clicking the “History” tab and scrolling down.  Keep in mind that there may be several commits as the First Keeper consults the chief editor(s) and further refines the text over time.  The filename of each edited file will appear in a list.  The red highlighting represents the unedited text.  The green highlighting represents the edited text.  The diff file can be very helpful in troubleshooting and reverse engineering edits.
3. Open the Keeper Copy in Google Documents.
   * [Example of a previous Keeper Copy](https://docs.google.com/document/d/1HxMDX2XTMUrkjIwAQmPov55VTEXCwQ5N8RFXcByDxrk/edit)
4. Open a copy of the [full stylesheet](https://github.com/rbms-bsc/DCRMR/wiki/Style-sheet-(full)).
5. Navigate to the development repository on Github.com (e.g., dcrmr-development/dcrmr-development.github.io) and sync the current release branch.
6. Navigate to the current environment for the development repository (e.g., https://dcrmr-development.github.io/DCRMR/).
7. Very carefully compare the Keeper Copy to the current development environment.  In particularly pay attention to the following:
   * Slight differences in wording
   * Capitalization of element names, titles, and section titles
   * Mismatched parenthesis
   * Commas, particularly Oxford commas
   * Ending punctuation including periods
   * Alphabetical, numbered, or unnumbered lists 
   * Linebreaks
   * En or em dashes
   * Broken links (open any added links in a new tab to test them)
8. As you discover discrepancies or bugs between the text on the website and the Keeper Copy, consult any ad hoc discussion documents, stylesheets, email chains between the First Keeper and the chief editor(s), and the diff file in GitHub Desktop to gain an understanding of the discrepancy.
9. If no explanation for the discrepancy can be found, open the Working Copy and make a comment on what you have noticed for the First Keeper to review.  Try to be as kind but specific and what you observe as possible.  Once you are done commenting, close the  Working Copy and any other opened ad hoc documentation (so you don’t get confused by it, trust me on this one) leaving only the Keeper Copy open. 
   * Sometimes these comments can be illuminating to see how two keepers can read these same style sheets or instructions slightly differently and causes further necessary refinement of the stylesheets
10. Continue to compare text between the Keeper Copy and the current development environment commenting on the Working Copy as needed.

### Follow-ups

The First Keeper will comment back on the chains and resolve the comments in the Working Copy. They will update the Development Branch and Development Fork with new commits as needed. 

## Renumbering

See[ DCRMR Wiki: Procedures for renumbering the text (keepers](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-renumbering-the-text-(keepers))).

## Deprecated citation numbers

See [DCRMR Wiki: Procedures for citation number maintenance and deprecation](https://github.com/rbms-bsc/DCRMR/wiki/Citation-number-maintenance-and-deprecation).

## Creation & latest update

Created: 2022-11-06 by alt  
Latest update: 2023-01-06 by kKD (updated refs to development branch with new name)

