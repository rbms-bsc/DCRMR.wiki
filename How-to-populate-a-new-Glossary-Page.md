# Scope and purpose

This DCRMR Wiki page outlines steps for:
* the [creation of glossary pages](https://github.com/rbms-bsc/DCRMR/wiki/How-to-populate-a-new-Glossary-Page/_edit#create-a-new-markdown-file-within-the-appropriate-chapter-the-dcrmr)
* instructions on how to use the [glossary template](https://github.com/rbms-bsc/DCRMR/wiki/Template:-Glossary-Page-Template-for-DCRMR)
* GitHub Markdown guidance on [glossary formatting](https://github.com/rbms-bsc/DCRMR/wiki/How-to-populate-a-new-Glossary-Page/_edit#formatting-the-markdown-files-contents).

*See* [Preparing the glossary](https://github.com/rbms-bsc/DCRMR/wiki/Preparing-the-glossary) for all glossary editorial guidelines and the [Glossary comparison](https://docs.google.com/document/d/1zNMFpvb7UbmXIQDYil57I4m0vm-OpO4V_O_T1hx-K8c/edit).

Glossary pages are created and currently available as a [draft pull request](https://github.com/rbms-bsc/DCRMR/pull/62).  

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

# Markdown file's SAML header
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

# Formatting the Markdown file's contents

1. The term should be bold and formatted as a heading.
1. The term will be followed by a definition.
1. The definition will be followed by a relationship to another entry/reference formatted in italics as needed.
1. The relationship will be followed by the entry/reference.
1. The Entry/reference will be formatted in bold and acts as a link between entries within the glossary.

For example:

`## **Term in bold.** 
[Definition of term].  *See also* **[bolded see also term](/DCRMR/glossary/Letter/#bolded-see-also-term).**`

becomes:

## **Title proper.**
The chief title of a publication, together with any title information preceding the chief title and any alternative title.  This definition excludes parallel titles and any other title information following the chief title.  *See also* **[Chief title](/DCRMR/glossary/C/#chief-title).**

## Version history
| Date | Initials | Comment |
| ---| ---| ---|
| 2020-08-19 |kkd |Created version history |