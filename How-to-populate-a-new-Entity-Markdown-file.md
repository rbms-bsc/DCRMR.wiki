# Re-write assignment related tasks
1. Finalize comments within the Entity's corresponding Google Document from the re-write assignment [Google Drive folder](https://drive.google.com/drive/u/1/folders/1ZANngAcswYKZgTLEXK6NkkuJ3ruAqVtd).
1. Consider opening a [Github issue](https://github.com/rbms-bsc/DCRMR/issues) for any unresolved comments within the Google document.  In cases of ambiguity, consult with the [DCRMR Editor](mailto:dcrm.rda@gmail.com) directly.

# Entity template related tasks
1. Navigate to the [DCRMR Editorial guidelines wiki](https://github.com/rbms-bsc/DCRMR/wiki).
1. Navigate to the [Entity template for DCRMR sub-page](https://github.com/rbms-bsc/DCRMR/wiki/Template:-Entity-Template-for-DCRMR).
1. Click the grey "edit" button in the top right-hand corner of the Entity template sub-page.  (you will have to be logged in as a collaborator to see the grey button-- it should be next to a bright green "new page" button)
1. Click in the box and copy/paste the file's entire contents to your clipboard.

# Create a new Markdown file within the appropriate chapter the DCRMR
Creating a new Markdown file can be done in several ways:
1.  Use Notepad. Notepad++, OxygenXML, or your favorite file editor to create a file on your local computer and save it with the file extension "*.md".  This file will be "pushed" to GitHub or copy/pasted into GitHub at a future point.
1. Create a new file within the appropriate folder/chapter in the [_pages](https://github.com/rbms-bsc/DCRMR/tree/master/_pages) chapter/file directory by navigating within that folder/chapter and clicking the white "Create new file" button at the top-right corner of the screen.

# Name the Markdown file
1. Name the file.  The name of the file should be the name of the entity according to these conventions: 1) capitalize ONLY the first word in the entity name 2) if the entity name has more than one word, connect the words with hyphens 3) use ".md" as a file extension (for example, "Name-of-distributor.md").  N.B. It is super easy to forget the file extension in this step. The file extension has to be there in order for the file to deploy correctly in GitHub.
1. Regardless of where or how the file is created, paste the contents of the [Entity template for DCRMR sub-page](https://github.com/rbms-bsc/DCRMR/wiki/Template:-Entity-Template-for-DCRMR) from your clipboard to the contents of the new Markdown file.

# Editing the new Markdown file's SAML header
**N.B.** If you are editing the files in GitHub, it can be helpful to use the "soft wrap" feature (The default dropdown menu is set to "No wrap.  Click this to change the wrap to "Soft wrap"  This will wrap the lines on your screen

1. The Markdown file will have the following section at the top:

`---`

`layout: single`

`type: docs`

`title: Name of entity featured on the page`

`permalink: chapter-name/Name-of-entity-featured-on-the-page/`  **N.B.** YAML header chapter names are in the Order of the Text Spreadsheet.

`sidebar:`

`   nav: "docs"`

`---`

**NB:** It is extremely important that this header be filled in properly and according to proper conventions for GitHub to understand where the entity fits into the web-page's hierarchical structure and link the file properly.  Here is an example of this area filled out correctly which can be extrapolated from:

`---`

`layout: single`

`type: docs`

`title: Name of distributor`

`permalink: ppdm/Name-of-distributor/` **N.B.** YAML header chapter names are in the Order of the Text Spreadsheet.

`sidebar:`

  `nav: "docs"`

`---`

# Editing the new Markdown file's contents

## Editing the 'Process for Gathering Public Review Comments' Section
1. Copy and paste the URL of the appropriate Google Document over the https://linktodgoc placeholder.  For example:
`[Link to Google Document](https://docs.google.com/document/d/1O9sOVfoiwhI8G-E4jUzc-w3BVymnMd3ZEPdEFbc1-ww/edit){:target="_blank"}`
2. You should not have to edit the link to the Google Form.  This is the same URL across all entity documents.
3. You should not edit anything code pertaining to the file's table of contents as this will be automatically generated.

## Editing the 'Element Information' Section
1. Using the [Order of text spreadsheet](https://docs.google.com/spreadsheets/d/1nP4uJPxj6gbfWPcPusKxAqxBXbQW9HG8uoU1SxZMqq0/edit#gid=0) find the chapter and entity number for your entity.  Append this chapter and entity number as needed throughout the instructions while populating the DCRMR text within the entity Markdown files.  For example,
`## chapter#.entity#.1 Element information` becomes `## 4.203.1 Element information`
1. Click the link to the RDA Toolkit within the GoogleDoc and navigate to the entity within the Toolkit.  Depending on how the link was created, you may need to "clean up" the end of the URL a bit due to the RDA Toolkit's strange way of adding highlighting for searched words in the URL.  For example:
`[Link to RDA Toolkit](https://linktotoolkit){:target="_blank"}` becomes `[Link to RDA Toolkit](https://beta.rdatoolkit.org/Content/Index?externalId=en-US_ala-d34564b0-6a8a-384f-b966-a9638b234d89){:target="_blank"}`

## Editing the 'Definition and Scope' Section
1. As noted above, continue to use the chapter and entity number from the Order of the text spreadsheet to populate section headers.  It can be helpful to use the "find and replace all" function to change all the section headers and instruction numbering consistently.

***

For example: `## chapter#.entity#.2 Definition and scope` 

becomes `## 4.203.2 Definition and scope`  

***

1. Continue to use the chapter and entity numbers from the Order of the text spreadsheet to populate anchors to individual instructions under section headers.
1. Copy and paste the 'Definition and Scope' from the RDA Toolkit.  

***

For example: `<a name="chapter#.entity#.2.1">chapter#.entity#.2.1</a> [Definition from RDA Registry]` 

becomes `<a name="4.203.2.1">4.203.2.1</a> A nomen that is a name of an agent who is responsible for distributing a published manifestation.`

***

## Editing the 'General Rule' or '[Name of Entity]' Section and beyond.
From here on out-- the structure of the instructions will vary quite a bit by entity; therefore, it is difficult to give exacting guidance on populating the instructions.  However, this section can have important tips to remember as the work moves forward: 
1. Consistently work back and forth between the Google Documents and GitHub Entity and work instruction by instruction.
1. Generally, group the instructions into logical sections.  It is helpful to look at previous DCRM manuals for guidance.  Remember to add section labels, anchor instructions, and add numbering as you go.   
1. Remember: everything is fixable!  Don't worry about messing up too much.  In order to have a final text, we gotta get through these rough initial steps.  Reach out for help if you need to!
1. The [Entity Template](https://github.com/rbms-bsc/DCRMR/wiki/Template:-Entity-Template-for-DCRMR) has some helpful instructions on GitHub markdown coding as does [this helpful markdown cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).  Pay particular attention to the coding for examples and bold and italics for emphasis.
1. Undoubtedly, there will be situations where links need to be created between pages. **CURRENT BEST PRACTICE FOR CREATING "SEE REFERENCES" AND LINKS BETWEEN INSTRUCTIONS** `(see [chapter#.entity#.section#.instruction#](/DCRMR/chapter-name/Name-of-entity-featured-on-the-page/#chapter#.entity#.section#.instruction#)).` becomes `(see [4.221.3.1](/DCRMR/ppdm/Note-on-manufacture-statement/#4.221.3.1)).`  **N.B.:**  There is no space between the [] and () portions of the link.  Adding a space there will cause the link to format incorrectly.  Also, the hashtag before the citation number (e.g. #4.221.3.1) needs to be included in the hyperlink as it indicates that the web browser to navigate directly down to that portion of the web page.
1.  Tf the page you need to link to hasn't **ACTUALLY** been populated yet, the easiest way to find the link to the entity is by browsing the navigation pane within the [DCRMR website's current deployment](https://github.com/rbms-bsc/DCRMR/deployments/activity_log?environment=github-pages) and the Order of the Text spreadsheet to figure out what the chapter and entity/prelim numbering is **supposed to be in the future** and use "X.X" for the as of yet unknown Section and Instruction numbering (e.g. 7.20.X.X).  The idea being that we can search the string "X.X" and find all occurrences of "X.X" in the web page as we further refine and tweak pages as they are fully populated to add an anchor to a particular instruction. 
1. If the facilities are available, use a "preview mode" to look over your work before committing (that is, saving) the changes on GitHub.  Sometimes this preview mode makes small Markdown encoding errors more obvious. 
1. After making your commit to the repo, you may get a scary email with the subject line 
Page buildwarning" from GitHub about the theme not being supported by Github Pages.  Just ignore the email and trash it.  We know the theme isn't supported by GitHub Pages and simply haven't had the time to turn off the emails yet.

## Helpful tips for formatting examples and comments

At the time of writing these instructions, we do not currently have formal formatting guidelines for examples in DCRMR.  However, this section should give some guidance on how to go about entering them.

1. Examples should be preceded and followed by back-ticks to format them as code in a Courier Font.
1. The line with the 'Examples:' caption and the examples themselves need to be preceded and followed by a blank line in Markdown so they will show up on their own line on the webpage.
1. Examples should be preceded by the word "Example" followed by a colon.
1. If an RDA element is named in an example, the name of the RDA element is **bold** and only the first word is capitalized.
1. If a comment is included on an example, the word "Comment" is followed by a colon.  Both should be *italicized*.
1. Comment captions and text are enclosed in parenthesis.
1. When in doubt on examples formatting, take a look at a previously published DCRM manual for formatting guidance keeping in mind that precedence may have to be slightly modified in a web environment to accommodate accessibility concerns for screen readers, etc.  In other words, don't rely on a font or color to solely convey information about the example you are trying to include in the DCRMR text.  

## Helpful tips for formatting examples and comments

At the time of writing these instructions, we do not currently have formal formatting guidelines for examples in DCRMR. We are following the precedent of previously published DCRM manuals extremely closely, but with some slight modifications to make the text more web accessible for screen readers (i.e. we are not relying solely on fonts to convey example information).  However, this section should give some guidance on how to go about entering them.

1. Start all examples with a ">" to format as blockquotes.
1. The alpha/numeric strings in examples should be preceded and followed by `tick-backs` to format them in Courier Font.
1. The line with the 'Examples:' caption and the examples themselves need to be followed by two spaces "  " This is a Github Markdown line break.
1. Multiple examples in a row should be separated by a horizontal rule.
1. Examples should be preceded by the word "Example" followed by a colon.
1. If an RDA element is named in an example, only the first word is capitalized.
1. If a comment is included on an example, the word "Comment" is followed by a colon.  Both should be *italicized*.
1. Comment captions and comment text are enclosed in parenthesis.
1. When in doubt on examples formatting, take a look at a previously published DCRM manual for formatting guidance keeping in mind that precedence may have to be slightly modified in a web environment to accommodate accessibility concerns for screen readers, etc.  **In other words, don't rely on a font or color to solely convey information about the example you are trying to include in the DCRMR text.**
1. we fully expect these examples to be gone over again with a fine-toothed comb in the future.  

### Example of examples, RDA entities/references in examples, and accompanying comments (very meta)

>Example:  
>`London : printed for George Eversden, at the Mayden-head in St. Pauls-Church yard, 1657`  

---
>Example:  
>`Sadopolis : Chez Justin Valcourt ... à l'enseigne de la Vertumalheureuse, an 0000 [i.e. Brussels : Jules Gay, 1866]`  
>Note on publication statement: `Corrected imprint from: Pia, P. Livres de l'Enfer`  

---
>Example:  
>`London : publish’d Feby. 27th. 1799 by J. Harris, Sweetings Alley, Cornhill, [February 27, 1799]`  
>(*Comment:* The date of publication has not been transposed because it is a grammatically inseparable element)  

## Finishing up
Now, that the rough draft of an Entity page is completed.  There are only 100 more to go! ;)  No seriously, great work.  Remember to commit (that is, save) your work to GitHub via a pull request.  Remember.  Creating a pull request is very similar to saving a MARC record to the online save file in Connexion.  You and everyone else can see your work, but your work is not actually in the database yet.   You can still make changes to your work as needed.  If you would like to continue working on your file and are not ready to submit it to the Keepers of the Text, consider using a Draft Pull Request instead.

There are several methods for pushing your work to GitHub.  At the bottom of the Create File screen, there is a green button to create a pull request (press the arrow to display the "Draft pull request option).  This can be done by the save button at the bottom of a screen if using the GitHub create file method or by adding your file to the appropriate DCRMR chapter/file directory using GitHub Desktop.  One more Entity is complete!  Yeay!

## Update the Order of the Text spreadsheet columns and values:
* Text Finalized?  Y
* Transferred to GitHub? Y
* Gdoc [link to Googledoc formatted as a hyperlink]
* Ghub [link to GitHub formatted as a hyperlink]
* who transferred to GitHub? [add your mark on DCRMR history]  

## Version history
| Date | Initials | Comment |
| ---| ---| ---|
| 2020-08-19 |kkd |Created version history |
