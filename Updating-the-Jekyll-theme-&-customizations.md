# What is a Jekyll theme?
Jekyll takes the DCRMR text and turns it into a website using various layouts.  The DCRMR text is stored in markdown files within the rbms-bsc repository.  Much of the rest of the repository is the html, javascript, css, and ruby that makes the rbms.bsc.info website work.

# What is Jekyll theme does rbms-bsc/DCRMR use?
rbms-bsc/DCRMR uses [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes).   The [documentation is here](https://mmistakes.github.io/minimal-mistakes/docs/quick-start-guide/).

# Where is the most recent release of Minimal mistakes?
The most recent release of Minimal mistakes [is here](https://mmistakes.github.io/minimal-mistakes/docs/history/#4240).

# How do i update the rbms-bsc/DCRMR with a new release?
We recommend following the Minimal Mistakes instructions to update files manually.  There are enough tweaks and changes within the DCRMR repository’s code that the process, although tedious, is well-worth doing by hand.  
1) Start by making a new development branch within the rbms-bsc/dcrmr repository.  
2) Open Github Desktop and navigate to this branch within the repository.  
3) Download the latest release of Minimal Mistakes and replace the files within the theme branch with their updated counterparts from the latest Minimal Mistakes release.  
4) Make the customizations as listed below and commit all changes back to the development branch.  
5) Test before opening a pull request and merging with the main branch.

# How long does it take to update the rbms-bsc/DCRMR with a new release?
Depending on familiarity with the structure of the code repository, plan on anywhere from 4-6 hours.

# What DCRMR customizations do i need to be aware of when updating the theme?
For the most part, many of the changes from the Minimal Mistakes theme can be accepted without review.  However, the following modifications will need to be made to ensure a similar DCRMR user experience.  The modifications listed below are ordered by folder within the code repository.

## _Layouts
### _layouts/splash.html
splash.html needs to retain the a href to the preface and the DCRMR cover art  
`<section class="page__content" itemprop="text">`  
`      <a href="http://bsc.rbms.info/DCRMR/preface/">`  
`         <img alt="Cover" src="https://rbms-bsc.github.io/DCRMR/assets/pictures/DCRMBcover_DarkBlue.png"`  
`      </a>`  
`    </section>`  

## _Includes
### _includes/Footer/custom.html
custom.html needs to retain custom snippet for licensing  
`<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Creative Commons License" style="border-width:0"  
 src="https://i.creativecommons.org/l/by-nc-sa/4.0/80x15.png" /></a><br />This work is licensed under a <a rel="license"  href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>`

### _includes/Footer.html  
footer.html needs to retain custom sidebar script  
`<script src="https://rbms-bsc.github.io/DCRMR/assets/js/advanceSidebar.js"></script>`

Remove copyright symbol from footer  
`<div class="page__footer-copyright">&copy; {{ site.time | date: '%Y' }}`

### _includes/masthead.html  
delete search magnifying glass button from masthead  
`       <button class="search__toggle" type="button">  
          <span class="visually-hidden">{{ site.data.ui-text[site.locale].search_label | default: "Toggle search" }}</span>  
          <i class="fas fa-search"></i>  
        </button>  
        {% endif %}  
        <button class="greedy-nav__toggle hidden" type="button">  
          <span class="visually-hidden">{{ site.data.ui-text[site.locale].menu_label | default: "Toggle menu" }}</span>  
          <div class="navicon"></div>  
        </button>  
`
## _Assets
no modifications needed

## _Sass
blockquote, cite, and smallcaps heavily modified  
`blockquote {
  background: $lighter-gray; 
  margin: 0em 0em 0em 0;
  margin-bottom: 0em;
  margin-top: 0em;
  margin-left: 1.5em;
  line-height: 1.3;
  padding-top: 0em;
  padding-right: 1em;
  padding-bottom: 0em;
  padding-left: .5em;
  font-size: 17px;
  table{
  border: 0px solid black;
  }
  cite {
	font-family: $sans-serif;
    font-style: normal; 
	 font-weight: 500;  
    font-size: 17 px;
    &:before {
      padding-right: 0px;
    }
  }
  smallcaps {
	font-variant: small-caps; 
	}
} 
`
## _sass/_navigation.scss
change font families to serif

## _sass/_page.scss
change font families to serif

## _sass/_sidebar.scss
change font families to serif

## _sass/_utilities.scss
change font families to serif

## _sass/_variables.scss
change system typefaces  
`/* system typefaces */  
$serif: Lora, "Palatino Linotype", Georgia, Times, serif !default;  
$sans-serif: "IBM Plex Sans", "Inconsolata", -apple-system, BlinkMacSystemFont, "Roboto", "Segoe UI", sans-serif !default;  
`
## _data/navigation.yml
no modifications needed.  Verify that there were no major structural changes or additions

## _data/ui-text.yml
no modifications needed.  Verify that there were no major structural changes or additions

## _config.yml
no modifications needed.  Verify that there were no major structural changes or additions

# How do i test an updated theme?
Use the best practices for forks and branches documentation to change the source of a development fork to the branch with the theme updates

# What exactly should i be looking for when i am testing an updated theme?
You are looking to make sure the DCRMR development fork functions as the production environment does.  A good way to compare the development fork with the production environment is to have the production bsc.rbms.info environment on one screen and the development fork open on another screen and perform go through the test tasks and questions simultaneously.  Keep an eye on the URL throughout the testing process.  Don't accidently test the wrong website by mistake.

To get you started, try performing some of the following tasks and asking yourself the following questions:
1)  Use the left-menu to navigate to an Element Page.  
2)  Use the navigation arrows at the bottom of an Element Page to navigate to another Element Page.  
3)  Click on a citation hyperlink within a DCRMR instruction to navigate to another instruction.  
4)  Click on an Element hyperlink within a DCRMR instruction to navigate to  another Element Page.  
5)  Verify the left-menu is advancing to the Element page within the text (N.B. doesn't work for Chapter Pages, Element Pages only).  
6)  Verify the footer text regarding licensing looks correct and no copyright symbol is present.  
7)  Analyze the overall look of the development site.  Are all the fonts and formatting generally the same as the production site?  
8) Does the top header have all the correct options?  Is there anything extra or anything missing?  Click on them, do they work?  
9) Use the search function.  Does it work?  (Note, the results will be for the bsc.rbms.info site and that is ok, just don’t accidentally test the wrong website by clicking on one)  
10) Look at the example formatting.  Does the font look correct?  Is the CSS displaying the example text as it should?  
11) Look at the tables in the transcription chapter.  Are they displaying correctly?  Is anything cut off?  
12) Try to type a URL to an individual citation.  Does it work?  Does it navigate to the correct spot?  
13) Try to use the header from an Element Page TOC to navigate down to a section.  Does it navigate to the right spot?  
14) Look at a few TOCs throughout the text, especially in heavily used areas (transcription, for example) do the levels of the TOC look correct?  
15) Look at small caps formatting (see 0.4.21.1) make sure it looks ok.

# How much time should i spend testing the updated theme?
No more than 1-2 hours at the very most.  Previous theme tests have take from anywhere from 15 to an hour (30 minutes would be ideal).  If there is something really really wrong, it will make itself apparent to a sharp eye quickly.  We are just trying to catch the bigger things before merging with the main.

# What if the GitHub Pages build fails?
If the build fails, step through the summary of the build on the Actions page.  There will be a clue to which part of the build is choking.  The build failing could be due to a modification being added or code being removed incorrectly.  If the GitHub Pages build fails after merging with main or any other problems are encountered revert to previous state.

# Version history
| Date| Initials |Comment|
|---|---|---|
|2022-01-11|kKD|initial draft; plan to revise and train the trainer next minimal mistakes release cycle|
|2022-08-18|kKD|updated for font and examples formatting updates|



