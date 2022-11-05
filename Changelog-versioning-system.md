## What is a changelog?

A changelog is traditionally used in versioned software to keep a chronological record of all of the changes made in each version of a project. 

DCRMR uses a changelog to communicate changes to the text, site architecture, and code repository to users of DCRMR. The changelog is the last page on the DCRMR website, and it lists a history of DCRMR releases and their content. 

## Changelog page in DCRMR

At the top of the changelog page will be an overview of the most recent release. As appropriate, it will include two components. 

The first is a release summary, written by the Chief Editors, providing an overview of the changes in the release. This may draw heavily from the formal announcement of a release, especially for major releases.

The second is a list of architectural and code changes, written by the Keepers of the Text. This will include information in the following categories:
* Added (new features or elements)
* Changed (changes in existing functionality or cataloging outcomes)
* Removed (deleted features or elements)
* Renamed (for elements that are renamed)
* Fixed (any bug fixes)
* Security (in case of vulnerabilities)
Within each category, information will be listed in reverse chronological order, based on the commit history within the development branch. 

Following the most recent release will be a list, in reverse chronological order, of previous releases. The release summary may be streamlined. The list of architectural and code changes is retained in full.

## Terminology

A major release is one that affects cataloging outcomes, substantially or significantly alters the DCRMR text, and/or restructures the DCRMR text. A new PDF of the DCRMR text will be generated for all major releases. 

A minor release is one that makes changes to the user experience of the DCRMR website, updates DCRMR’s code repository in a substantial or significant way, and/or edits the text of DCRMR in a way that does not impact cataloging outcomes. 

A bug fix is a release that corrects the text of DCRMR, includes a small update to DCRMR’s code repository, and/or changes or updates supplemental files for the DCRMR website. 

The Editorial Group will designate releases as major or minor based on judgment and experience, using the above as guidelines. Factors they will consider include, but are not limited to:
* Does the release change cataloging outcomes?
* Would the release necessitate updating documentation and references for instructors using DCRMR? 
* How much does the user experience of the website change due to the release?
* Could people continue to use the previous DCRMR release?
* Are the textual edits discrete and self-contained, or do they impact interconnected portions of the text?

### Examples of release types

A major release:
* Integrating an additional format from the DCRMR manuals
* The addition or deletion of elements 
* The addition or deletion of appendices
* Significant rearrangement of the text

A minor release:
* Editing, adding, or deleting examples
* Updating element definitions without changing cataloging outcomes
* Renaming elements following RDA Registry 
* Updating the Editorial Group roster
* Updating the Jekyll theme
* Changes to the DCRMR website theme, colors, and/or fonts
* Changes to the DCRMR’s repository file structure

A bug fix:
* Correcting a typo
* Fixing a broken link
* Correcting errors in Markdown
* Minor changes to CSS files
* Updating scripts

## Version numbering: an explanation

Structure of version numbering: 
DCRMR Year.Major.Minor.Bug

### Year.Major

The year of a major release and number of the release. 

How to understand the Year.Major numbers:
* 2022.1 – the first major release of 2022
* 2023.1 – the first major release of 2023
* 2023.2 – the second major release of 2023

### Minor

Minor – how many minor releases have happened following a major release. 

How to understand the Year.Major.Minor numbers: 
* 2022.1.0 – the first major release of 2022; no minor release has happened
* 2022.1.1 – the most recent major release was 2022.1; one minor release has happened
* 2023.1.0 – the first major release of 2023; no minor release has happened
* 2023.2.1 – the most recent major release was 2023.2; one minor release has happened

### Bug

Bug – how many bug fixes have happened following a major release. 

How to understand the Year.Major.Minor.Bug numbers:
* 2023.1.0.1 – the most recent major release was 2023.1; no minor release has happened; one bug fix has happened
* 2023.2.1.5 – the most recent major release was 2023.2; one minor release has happened; five bug fixes have happened

## Version numbering: a note and changelog example

A minor release and a bug fix could occur in any year between major releases. 

For example, if there is a major release in Dec. 2023 and the next major release is in Aug. 2025, all minor releases and bug fix releases until Aug. 2025 would still have the Year.Major number 2023.2.

The changelog, which is in reverse chronological order, would appear thusly:  
* 2025.1.0.0 [Aug. 2025: major release]
* 2023.2.1.5 [June 2025: bug fix]
* 2023.2.1.4 [Jan. 2025: bug fix]
* 2023.2.2.3 [Dec. 2024: minor release]
* 2023.2.1.3 [Nov. 2024: bug fix]
* 2023.2.1.0 [Feb. 2024: minor release]
* 2023.2.0.0 [Dec. 2023: major release]

## Acknowledgement

DCRMR’s versioning borrows heavily from the implementation of semantic and chronological versioning in [Describing Archives: A Content Standard (DACS)](https://saa-ts-dacs.github.io/dacs/), by the Society of American Archivists (SAA), as defined in the [DACS changelog](https://saa-ts-dacs.github.io/dacs/changelog.html).

## Creation & latest update

Created: 2022-10-06 by alt  
Latest update: 2022-11-05 by alt, removed draft status