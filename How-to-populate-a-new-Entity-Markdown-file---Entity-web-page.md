# Re-write assignment related tasks
1. Finalize comments within the Entity's corresponding Google Document from the re-write assignment [Google Drive folder](https://drive.google.com/drive/u/1/folders/1ZANngAcswYKZgTLEXK6NkkuJ3ruAqVtd).
1. Consider opening a [Github issue](https://github.com/rbms-bsc/DCRMR/issues) for any unresolved comments within the Google document.  In cases of ambiguity, consult with the [DCRMR Editor](mailto:dcrm.rda@gmail.com) directly.

# Entity template related tasks
1. Navigate to the [DCRMR Editorial guidelines wiki](https://github.com/rbms-bsc/DCRMR/wiki).
1. Navigate to the [Entity template for DCRMR sub-page](https://github.com/rbms-bsc/DCRMR/wiki/Entity-Template-for-DCRMR).
1. Click the grey "edit" button in the top right-hand corner of the Entity template sub-page.
1. Click in the box and copy/paste the contents to your clipboard.

# Create a new Markdown file within the appropriate chapter the DCRMR
This can be done in two ways:
1.  Use Notepad to create a file on your local computer and save it with the file extension "*.md".  This file will be "pushed" to GitHub at a later point.
1. Create a new file within the appropriate folder/chapter in the [_pages](https://github.com/rbms-bsc/DCRMR/tree/master/_pages) code directory tree by navigating within that folder/chapter and clicking the white "Create new file" button at the top-right corner of the screen.

# Name the Markdown file
1. Name the file.  The name of the file should be the name of the entity according to these conventions: 1) capitalize ONLY the first word in the entity name 2) if the entity name has more than one word, connect the words with hyphens 3) use ".md" as a file extension (for example, "Name-of-distributor.md").
1. Regardless of where or how the file is created, paste the contents of the [Entity template for DCRMR sub-page](https://github.com/rbms-bsc/DCRMR/wiki/Entity-Template-for-DCRMR) from your clipboard to the contents of the new Markdown file.

# Editing the new Markdown file's SAML header
1. The Markdown file will have the following section at the top:
`---`
`layout: single`
`type: docs`
`title: Name of entity featured on the page`
`permalink: docs/chaptername/Name-of-entity-featured-on-the-page/`
`sidebar:`
`   nav: "docs"`
` ---`
**NB:** It is extremely important that this header be filled in properly and according to proper conventions for Github to understand where the entity fits into the web-page's hierarchical structure and link the file properly.  Here is an example of this area filled out correctly which can be extrapolated from:
`---``
`layout: single`
`type: docs`
`title: Name of distributor`
`permalink: docs/ppdm/Name-of-distributor/`
`sidebar:`
  `nav: "docs"`
`---`

# Editing the new Markdown file's contents

## Editing the 'Process for Gathering Public Review Comments' Section
1. Copy and paste the URL of the appropriate Google Document over the https://linktodgoc placeholder.  For example:
`[Link to Google Document](https://docs.google.com/document/d/1O9sOVfoiwhI8G-E4jUzc-w3BVymnMd3ZEPdEFbc1-ww/edit#){:target="_blank"}`
2. You should not have to edit the link to the Google Form.  This is the same URL across all entity documents.
3. You should not edit anything code pertaining to the file's table of contents as this will be automatically generated.

## Editing the 'Element Information' Section
1. Using the [Order of text spreadsheet](https://docs.google.com/spreadsheets/d/1nP4uJPxj6gbfWPcPusKxAqxBXbQW9HG8uoU1SxZMqq0/edit#gid=0) find the chapter and entity number for your entity.  Append this chapter and entity number as needed throughout the instructions while populating the DCRMR text within the entity Markdown files.  For example,
`## [chapter#].[entity#].1 Element information` becomes `## 4.203.1 Element information`
1. Click the link to the RDA Toolkit within the GoogleDoc and navigate to the entity within the Toolkit.  Depending on how the link was created, you may need to "clean up" the end of the URL a bit.  For example:
`[Link to RDA Toolkit](https://linktotoolkit){:target="_blank"}` becomes `[Link to RDA Toolkit](https://beta.rdatoolkit.org/Content/Index?externalId=en-US_ala-d34564b0-6a8a-384f-b966-a9638b234d89){:target="_blank"}`

## Editing the 'Definition and Scope' Section
1. As noted above, continue to use the chapter and entity number from the Order of the text spreadsheet to populate section headers.  For example:
`## [chapter#].[entity#].2 Definition and scope` becomes `## 4.203.2 Definition and scope`
1. Continue to use the chapter and entity numbers from the Order of the text spreadsheet to populate anchors to individual instructions under section headers.
1. Copy and paste the 'Definition and Scope' from the RDA Toolkit.  For example:
`<a name="[chapter#].[entity#].2.1">[chapter#].[entity#].2.1</a> [Definition from RDA Registry]` becomes `<a name="4.203.2.1">4.203.2.1</a> A nomen that is a name of an agent who is responsible for distributing a published manifestation.`

## Editing the 'General Rule' or '[Name of Entity]' Section and beyond.
From here on out, the structure of the instructions will vary quite a bit by entity, so it is difficult to give guidance on populating the instructions.  However, this section can have important tips to remember as you move forward: 
1. Generally, 







