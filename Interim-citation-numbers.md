**DRAFT DRAFT DRAFT**
**2022-11-10**

When working in the DCRMR development branch, there may be two kinds of citation numbers needed:
* citation numbers that have been previously included in a release (published) and that, therefore, **cannot be changed** without formally being deprecated  
and
* citation numbers that have not been previously included in a release (published) and that, therefore, **can be changed** without formally being deprecated

In order to differentiate the latter, which can be changed without deprecation, from the former, which can be changed without deprecation, the keepers use interim citation numbers. 

Interim citation numbers:
* Are assigned by the keepers of the text
* Replace temporary (X.X) citation numbers
* Have not been released (published) in DCRMR previously
* Can be changed in the development branch

Common reasons to assign an interim citation number include text being rearranged and new text being added.

## What does an interim citation number look like?

An interim citation number looks exactly like a regular citation number, except it has “.Y.Y” appended to the end of the citation number. Interim citation numbers may be used for three-part (section) and four-part (instruction) citation numbers. 

## Assigning interim citation numbers

It is expected that interim citation numbers are assigned when keepers are entering the text into the development branch. Usually, the need for an interim citation number will be signaled by the presence of a temporary (X.X) citation number and/or a comment in the development google docs. 

To assign an interim citation number:
* Follow the citation number schema in [DCRMR Wiki: Citation numbers](https://github.com/rbms-bsc/DCRMR/wiki/Citation-numbers)
   * Look at numbers holistically, especially when assigning numbers to several instructions or an entire section simultaneously
* Make sure that the interim citation number is not on the deprecated citation numbers list
* Append “.Y.Y” to the assigned citation number

Related DCRMR Wiki documentation:
* [Citation numbers](https://github.com/rbms-bsc/DCRMR/wiki/Citation-numbers) (schema)
* [Temporary citation numbers for editorial work](https://github.com/rbms-bsc/DCRMR/wiki/Temporary-citation-numbers-for-editorial-work) (X.X numbers)
* [Procedures for renumbering the text (keepers)](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-renumbering-the-text-(keepers))
* [Procedures for integrating updated text into DCRMR for keepers of the text](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-integrating-updated-text-into-DCRMR-for-keepers-of-the-text)
* [Citation number maintenance and deprecation](https://github.com/rbms-bsc/DCRMR/wiki/Citation-number-maintenance-and-deprecation)
* [Deprecated citation numbers list](https://github.com/rbms-bsc/DCRMR/wiki/Deprecated-citation-numbers-list)

### Note

**Do not** assign an interim citation number and renumber the text if an instruction or section is deleted.

For example, the text was:
1.21.39.1
1.21.39.2
1.21.39.3

Then 1.21.39.2 is deleted, and the text becomes:
1.21.39.1
1.21.39.3

The citation number 1.21.39.2 will be added to the list of deprecated citation numbers; links and references to 1.21.39.3 will remain stable.

## Changing interim citation numbers

Interim citation numbers can be changed during development. 

Renumbering for interim citation numbers is planned by the keeper doing the first pass of text integration and executed during a subsequent, separate step for renumbering. 

See[ DCRMR Wiki: Procedures for integrating updated text into DCRMR for keepers of the text ](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-integrating-updated-text-into-DCRMR-for-keepers-of-the-text)and [DCRMR Wiki: Procedures for renumbering the text (keepers)](https://github.com/rbms-bsc/DCRMR/wiki/Procedures-for-renumbering-the-text-(keepers)).

## Converting interim citation numbers to (finalized) citation numbers

One of the last steps prior to a release is to convert the interim (.Y.Y) citation numbers in the development branch to finalized citations numbers that will be included in the release. 

See [DCRMR Wiki: Citation number maintenance and deprecation](https://github.com/rbms-bsc/DCRMR/wiki/Citation-number-maintenance-and-deprecation).

## Creation & latest update

Created: 2022-11-06 by alt  
Latest update: 2022-11-10 (added draft text)