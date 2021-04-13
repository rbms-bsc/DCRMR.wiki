# Custom sidebar navigation menu

The Jekyll theme of the DCRMR website is called [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes).  The [quick-start guide](https://mmistakes.github.io/minimal-mistakes/docs/quick-start-guide/) for this Jekyll theme includes incredibly robust documentation on most configuration and customization topics.  DCRMR Keepers of the Text and Editors should look to the official documentation in most respects, but this guide is to give additional context for usage of the [custom sidebar navigation menu](https://mmistakes.github.io/minimal-mistakes/docs/layouts/#custom-sidebar-navigation-menu) setup and maintenance for DCRMR where official guidance and documentation is lacking.

# Setup and organization principles

The custom sidebar navigation menu should always reflect [The Order of the Text](https://docs.google.com/spreadsheets/d/1nP4uJPxj6gbfWPcPusKxAqxBXbQW9HG8uoU1SxZMqq0/edit#gid=0) as according to the DCRMR Editors.  Overall, the custom sidebar navigation menu is organized by DCRMR chapter and then entity.  The Chapter is represented by a whole number.  Each Entity is represented by a decimal number allowing for expansion.  For more information and best practices see the [citation number documentation](https://github.com/rbms-bsc/DCRMR/wiki/Citation-numbers).

# Maintenance of the custom sidebar navigation menu

From time to time, the custom sidebar navigation menu will need to be edited to accurately reflect the order of the text spreadsheet.  The file that controls the list is located at `DCRMR>_data>navigation.yml` within the [DCRMR code](https://github.com/rbms-bsc/DCRMR/blob/master/_data/navigation.yml).  This file can be edited by GitHub contributors by logging in to GitHub and clicking the pencil button to edit, editing the file, and committing their edits as a pull request.  Alternately, the repository can be cloned to a local machine for editing in Notepad++, etc., and those changes synced back to the repository

The formatting of this "navigation.yml" file can be very particular especially when it comes to indentation of the naming, structure, and syntax of the list.  This is an error which will cause the "bundle exec jekyll serve" Git command to fail on the localhost.  using the --Trace addition will indicate the line number and column of the syntax error so one can see what needs adjustment.

## Main Links
The "Main Links" display across the top of the web page horizontally.  Generally, these should be left as is unless the DCRMR Editor has indicated otherwise.

## Example of custom sidebar navigation menu text
The "example navigation" section is what controls the custom sidebar navigation menu.  The title should be a chapter level heading followed by a relative link to the chapter's contents.  N.B.: Problems in the breadcrumbs and website architecture can usually be traced back to malformed URLS to a chapter's contents page.

This is an example of a correctly formatted navigation.yml file

`  - title: "Chapter of DCRMR"

    url: /DCRMR/chapter-of-DCRMR/

    children:

      - title: "Entity number one"

        url: /DCRMR/chapter-of-DCRMR/Entity-number-one/

      - title: "Entity number two"

        url: /DCRMR/chapter-of-DCRMR/Entity-number-two/

      - title: "Entity number three"

        url: /DCRMR/chapter-of-DCRMR/Entity-number-three/

      - title: "Entity number four"

        url: /DCRMR/chapter-of-DCRMR/Entity-number-four/`

This is an excerpt from the navigation.yml file

`
    
    - title: "Chapter 1. Title"

    url: /DCRMR/title/

    children:

      - title: "Title of manifestation"

        url: /DCRMR/title/Title-of-manifestation/

      - title: "Title proper"

        url: /DCRMR/title/Title-proper/
`

## Version history
| Date | Initials | Comment |
| ---| ---| ---|
| 2020-08-19 |kkd |Created version history |
|2021-04-13 |kkd|Update to current practice|