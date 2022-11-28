## Temporary citation numbers

When editing DCRMR text, especially when integrating instructions from new formats, an editorial group member may need to assign a temporary citation number for a new instruction or section. 

Temporary citation numbers:  
* Allow one to talk about and refer to a specific location in the in-progress text  
* Allow one to create a cross-reference to a specific instruction   

Temporary citation numbers:
* Do need to be unique. 
   * This allows any added cross-references that point to the instruction to point to only one place in the text
* Do need to have an X.X in the number. 
   * This allows the Keepers of the Text to know that a new citation number needs to be assigned
Additionally, because X.X is a unique string in the text, the Keepers can search across the entire text for X.X to make sure they assigned numbers everywhere needed and there are no temporary citation numbers left in the text
* Do need to remain stable. 
   * This allows any cross-references that point to the instruction to remain aligned with the instruction

Temporary citation numbers:
* Do not need to be "correct" or "final" or "perfect"
   * The Keepers of the Text will review all locations that need citation numbers, flagged by temporary citation numbers that include an "X.X", and assign a citation number as appropriate
* Do not need to appear in order – they can be out of order due to drafted text being rearranged in the gdocs
   * The Keepers of the Text will review all locations that need citation numbers, and they will assign numbers that are in order
   * Don’t change a temporary citation number; if you assign a new temporary citation number, it will break any cross-references that point to the former temporary citation number

General guidance about assigning temporary citation numbers follows. If you have any questions or aren’t sure what to do when assigning a temporary citation number, please contact the Keepers of the Text.

Note: all of the examples below are arbitrarily picked citation numbers.

## Note: rearranged sections and instructions

**Do not assign a temporary citation number to rearranged sections or instructions**. This will break all of the cross-references that point to the section and/or instructions.

Highlight the affected citation number(s) and add a comment to the gdoc, "Text moved; needs new citation number."

The Keepers of the Text will update the citation number(s) -- and all corresponding cross-references -- when they edit the text in the development branch. 

## Inserted text

### Single instruction

Use the chapter, element, and section numbers, followed by "X.X".

Original sequence:   
1.2.32.1  
1.2.32.2  

With inserted instruction:  
1.2.32.1  
1.2.32.X.X  
1.2.32.2  

### Multiple instructions

Use the chapter, element, and section numbers, followed by "X.Xa", "X.Xb", etc.

Original sequence:  
1.2.32.1  
1.2.32.2  

With inserted instructions:  
1.2.32.1  
1.2.32.X.Xa  
1.2.32.X.Xb  
1.2.32.2  

### Single section

Use the chapter number and element number. For the section number, add "0X.X" (zero-X-X) to the previous section number. 

Original sequence:  
1.29.34  
1.29.35  

With inserted section:  
1.29.34  
1.29.340X.X  
1.29.35  

For instructions in an inserted section, use the chapter and element numbers. Use the temporary section number, which ends in "0" (zero). Number the instructions sequentially, following the number with "X.X".

Inserted section, with new instructions:  
1.29.340X.X  
1.29.340.1X.X  
1.29.340.2X.X  
1.29.340.3X.X  

### Multiple sections 

Use the chapter number and element number. For the section number, add "0aX.X" (zero-a-X-X), "0bX.X" (zero-b-X-X), etc. to the previous section number. 

Original sequence:  
1.21.34  
1.21.35  

With two inserted sections:  
1.21.34  
1.21.340aX.X  
1.21.340bX.X  
1.21.35  

For instructions in an inserted section, use the chapter and element numbers. Use the temporary section number, which ends in "0a", "0b", etc.  

Number the instructions sequentially, following the number with "X.X".

Inserted sections, with new instructions:   
1.21.340aX.X  
1.21.340a.1X.X  
1.21.340a.2X.X  
[etc.]  
1.21.340bX.X  
1.21.340b.1X.X  
1.21.340b.2X.X  

### Inserted elements  

Do not assign a temporary citation number to a new element. Contact the Keepers of the Text, who will assign the element a citation number and update the site architecture in the development branch so that the new element has a place to go.

When assigning temporary citation numbers within a new element:
* look to the guidance in [DCRMR Wiki: Citation numbers](https://github.com/rbms-bsc/DCRMR/wiki/Citation-numbers)
* end all section numbers with "0X.X"
* end all instruction numbers with "X.X" 
* do not worry about if the temporary citation numbers are "correct"; all numbers will be reviewed and finalized by the Keepers of the Text
* contact the Keepers of the Text if you’re not sure what to do

## A note on interim citation numbers (i.e., the .Y.Y numbers)

An interim citation number has a .Y.Y at the end. 

Interim citation numbers are assigned by Keepers of the Text. They: 
* Replace temporary (X.X) citation numbers
* Have not been formally released (published) in DCRMR

When encountering an interim (.Y.Y) citation number, **do not reassign the number**. This will break all cross-references that point to the instruction. 

If an instruction with an interim (.Y.Y) citation number is moved, highlight the affected citation number(s) and add a comment to the gdoc, "Text moved; needs new citation number."

### Why are there interim (.Y.Y) citation numbers?

The DCRMR text in the development branch will have two kinds of citation numbers: 
* citations that have been released (published) and, therefore, cannot be changed without deprecating the numbers  
and
* citations that have not been released (published) and, therefore, can be changed without deprecating the numbers.

The Keepers flag the latter with .Y.Y so that they know those numbers can be changed without deprecation. Before the development branch is merged with the main branch, they will remove all of the ".Y.Y"s at the end of the interim citation numbers. The development branch will then be merged into the main branch; at this point, the citation numbers will be part of a release, and they can no longer be changed without being deprecated. 
 
## Creation & latest update
Created: 2022-11-05 by ALT  
Latest update: 2022-11-28 by alt (added instructions for more than one inserted section)