Hi, future Keepers of the Text!

During the course of building the GitHub site, we have occasionally made decisions or noticed things that may have future impact. kalan and I talked, and decided that the easiest thing to do might be to make notes for the future, whether it's for our future selves or you. Thus: this wiki page. 

As of creation (Aug. 18, 2020), this is an unordered miscellany. I anticipate that it may gain structure over time, as more notes are added. But, for the now, we're keeping it simple so that the future structure can mirror the actual content.

Best,
Amy Tims and kalan Knudson Davis, co-Keepers of the Text
Aug. 8, 2020

* When creating the markdown files, we discussed whether to use character references and character entities for characters that have a meaning in markdown, that are often reserved in other markup formats, or that we thought may cause problems across display; examples include the ampersand, the asterisk, and the dagger. Ultimately, we decided not to with few exceptions. (For example, the dagger in Transcription is coded as &amp;#8224;.) 

**ETA, Aug. 26, 2020**  
Unicode for brevigraphs, contractions, and other special characters:  
`&#8224;` -- &#8224; daggar  
`&#42845;` -- &#42845; [rum]  
`&#8266;` -- &#8266; Tironian sign  
`&#255;` -- &#255;  
`&aelig;` -- &aelig;  
`&oelig;` -- &oelig;  
`&#8208;` -- hyphen (used in 0.2.01.5, 0.4.38, 0.4.62, 1.23.33.1 to prevent -- from displaying as a single dash in deployment)

**ETA, Oct. 8, 2020**
When creating the citation numbering scheme, one of the things we wanted to do was make sure there is space within the numbering and the element to integrate instructions from other manuals. 

We did an experimental branch using Extent of manifestation to see what it would be like to integrate instructions and think through the process. We then used that experience to develop the citation scheme.

If you'd like to see a specced out integrated text, visit [Extent of manifestion](https://github.com/rbms-bsc/DCRMR/blob/extent-integrated/_pages/Phys-desc/Extent-of-manifestation.md) in the [Extent integrated branch](https://github.com/rbms-bsc/DCRMR/tree/extent-integrated). Just note that this has Graphics at .4 instead of at .6, which is what's called for in the [citation numbering scheme](https://github.com/rbms-bsc/DCRMR/wiki/Citation-numbers).

**ETA Oct. 13, 2020**

As the note above indicates, creating the citation numbering was a process. We started with an initial draft, but, based on experience and learning more about how to put the pieces together, it underwent significant revision. As a result, we find ourselves in the middle of re-numbering every citation in the entire text. 

Hopefully, you never find yourself in the same situation. We can't say we recommend it, as it's incredibly time consuming. However, we're leaving you some notes should you find yourself needing to renumbering, either across large portions of the text or a single instruction.

1. Remember to edit the links! DCRMR has a lot of internal links, and editing a citation number also means that all the connecting links need to be edited. 
2. Work backwards! If you need to edit a lot of numbers (for example, you're developing an entirely new section and discover you have to adjust things), you want to prevent temporarily having two rules at the same number.

Our workflow was to do this together. I (Amy) edited the 'target' file through the GitHub web interface, while kalan created a spreadsheet of old citations and corresponding new citations. A nice way to check the old/new citations is to look at Preview changes in your file prior to committing; they'll pop out. Then I committed the target file to the main branch. kalan, interacting with the repository via Github Desktop, then opened everything in Notepad++ and, using the old/new citation spreadsheet, did global find/replace to update the citations in other files, which we called auxiliary files. Then she committed her changes. Once her changes went through, we started over with the next target file. 

During this process, it was important that we stayed in sync with each other, editing the target file and the all of the corresponding links, then the next target file and all of its corresponding links, as an auxiliary file might immediately become the next target file. If we'd edited separately, our commits would have clashed, and then GitHub would have squawked to us about conflicts.

(Technically, one person could edit the target file and then edit the links. We did it as a joint project because it let us check each other's work and talk to another human being during a very tedious and sometimes confusing process. (It's very easy to trip yourself up.))


## Version history
| Date | Initials | Comment |
| ---| ---| ---|
| 2020-08-19 |kkd |Created version history |
| 2020-08-26 |alt |Started Unicode chart |
| 2020-10-08 | alt | Added note re: specced integrated Extent of manifestation|
| 2020-04-14 | kkd | maintenance |