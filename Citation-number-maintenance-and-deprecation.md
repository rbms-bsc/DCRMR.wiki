DCRMR does not reuse citation numbers. 

To help ensure that we don’t reuse a citation number, we:
* Generate a list of every citation number in the DCRMR text at the time of a major release and keep a copy of the list in the [assets/citations](https://github.com/rbms-bsc/DCRMR/tree/main/assets/citations) folder
* Compare every citation number in the development branch of DCRMR against the most recent major release 
* Maintain a list of deprecated citation numbers in the  [assets/citations](https://github.com/rbms-bsc/DCRMR/tree/main/assets/citations) folder and at DCRMR wiki: [Deprecated citation numbers list](https://github.com/rbms-bsc/DCRMR/wiki/Deprecated-citation-numbers-list)

Throughout the development process for a major release, there are several points at which the keepers check citation numbers to make sure that citation numbers are not being reused and that all new citation numbers are clearly identified as such during development. 

Note: all releases that involve renumber citation numbers are considered a major release.

## Related citation number documentation 

Citation number documentation in the DCRMR wiki:
* [Citation numbers](https://github.com/rbms-bsc/DCRMR/wiki/Citation-numbers) (schema)
* [Temporary citation numbers for editorial work](https://github.com/rbms-bsc/DCRMR/wiki/Temporary-citation-numbers-for-editorial-work) (X.X numbers)
* [Interim citation numbers](https://github.com/rbms-bsc/DCRMR/wiki/Interim-citation-numbers) (.Y.Y numbers)
* [Procedures for renumbering the text (keepers)](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-renumbering-the-text-(keepers))
* [How to use the CitationDumper.ipynb](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-CitationDumper.ipynb)

## Notes

For this purposes of this documentation:
* the citation number list for the most recent major release of DCRMR will be referred to as the released_citation_numbers
* the citation number list for the in-development release of DCRMR will be referred to as development_citation_numbers
* the citation number list for the forthcoming release of DCRMR, once it’s no longer in development, will be referred to as forthcoming_citation_numbers 

## During development

When interim citation numbers are added and/or the text is renumbered, run the CitationDumper script. This generates the development_citation_numbers list.

Open the released_citation_numbers list for the most recent major release of DCRMR; this can be found in the [assets/citations](https://github.com/rbms-bsc/DCRMR/tree/main/assets/citations) folder.

Compare released_citation_numbers to development_citation_numbers (see below). Any citation number that is in development_citation_numbers but not released_citation_numbers should have a “.Y.Y” appended to it, indicating that it’s an interim citation number. 

Development_citation_numbers shouldn’t contain any temporary (X.X) numbers. 

## Pre-release

One of the last steps, prior to a new release, is to convert all of the interim (.Y.Y) citation numbers to final citation numbers and generate a list of citation numbers deprecated at the release. Do not do this until all edits are done and approved. 

### Converting interim citation numbers to citation numbers

It is highly recommended to do this as a single commit that includes no other edits. If something goes awry, you can revert the commit if necessary. 

Remove the ".Y.Y" that’s appended interim citation numbers. Once you do this, they are no longer interim. 

Steps to remove the appended ".Y.Y":
1. Open all *.md files in Notepad++.
2. Search for “.Y.Y” in all opened documents. Skim the results to make sure all seems to look as it should.
3. In the Replace tab, find all “.Y.Y” and replace with nothing (don’t enter anything on the "Replace with" line) in all opened documents.
4. Search for "YY" in all opened documents. Skim the results to make sure all seems to look as it should. (This will catch links to sections that had interim citation numbers).
5. Delete all instances of "YY" in links to sections.
6. Save all files. 
7. Check the diff files in GitHub Desktop to make sure everything looks good.
8. Commit the change to the development branch.

Once the interim citation numbers have become citation numbers in the development branch:
1. Sync the development fork.
2. Once the development website has updated, run a broken link checker.

### Generating a citation number list for the release

Use the CitationDumper.ipynb script to generate a list of citation numbers in the release. (See: [DCRMR Wiki: How to use CitationDumper.ipynb](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-CitationDumper.ipynb).)

Make sure to remove the LC PCC PS number (1.7.5, 1.7.5.4 cited in DCRMR at [0.4.14.2](https://bsc.rbms.info/DCRMR/general-rules/Transcription/#0.4.14.2)) and the release numbers from the Changelog (will begin with a year).

Save the citation list as, for example "citations_DCRMR_release_2022_2_0_0"; the final part of the file name will be the release number. 

This is forthcoming_citation_numbers.

## Updating the Deprecated Citation Numbers List

Compare released_citation_numbers and forthcoming_citation_numbers (see below). 

Any number that is in released_citation_numbers but not in forthcoming_citation_numbers is deprecated. Add them to the [DCRMR Wiki: Deprecated citation numbers list](https://github.com/rbms-bsc/DCRMR/wiki/Deprecated-citation-numbers-list) and to deprecated_citation_numbers.txt in assets/citations.

## How to compare citation numbers

ALT note: This is probably not the most elegant or efficient method, but it’s worked for me as I’ve been wrapping my head around the different pieces of keeping citation numbers in alignment and generating (and maintaining) a deprecated citation numbers list. Future Keepers, if y'all come up with a better way, cheers! 

Transfer released_citation_numbers to Excel; you can do a copy/past from the .txt file. I always put released_citation_numbers in Column A.

Transfer development_citation_numbers or forthcoming_citation_numbers to Excel; you can do a copy/paste from the .txt file. I always put development/forthcoming_citation_numbers in Column B.

The columns won’t align; that’s okay.

To look for deprecated citation numbers, look for numbers that are in Column A but not Column B. 
* In a new column, Column C, use the formula "=countif(B:B,A2)=0" 
   * This assumes you’ve used headers for your column, so the first citation number in released_citation_numbers is in Row 2
* Fill down until Column C accounts for every row in Column A (released_citation_numbers) 
* Sort column C. (Recommend sorting by Column C and then by Column A.)
* Everything TRUE should be a deprecated number 
   * You can double check by looking at the Renumbering Spreadsheet. The deprecated numbers should be in the “Deprecated numbers” column

To look for new citation numbers, look for numbers that are in Column B but not Column A. (This is usually done with development_citation_numbers to make sure all interim numbers are identified as interim citation numbers and have ".Y.Y" appended.)
* In a new column, Column D, use the formula "=countif(A:A,B2)=0" 
   * This assumes you’ve used headers for your column, so the first citation number in development_citation_numbers is in Row 2
* Hiding Column C, if you’ve used it to look for deprecated numbers, might be worthwhile
* Fill down until Column D accounts for every row in Column B (development_citation_numbers) 
* Sort column D. (Recommend sorting by column D and then by Column B.)
* Everything TRUE should be an interim citation number (i.e., newly introduced to DCRMR) and should have ".Y.Y" appended to the number
   * You can double check by looking at the Renumbering Spreadsheet. The interim (.Y.Y) numbers should be in the “New number” column

## Creation & latest update

Created: 2022-11-06 by alt  
Latest update: 2022-11-12 (added text, taking page out of placeholder status)