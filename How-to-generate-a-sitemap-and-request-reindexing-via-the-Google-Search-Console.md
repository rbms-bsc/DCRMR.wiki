# Historical information

During the initial development cycle of the DCRMR text (February-November 2020), the keeper's opted to use the Algolia Search Engine as part of the Minimal Mistakes Jekyll theme. Due to incomplete json snippets not accurately allowing for search of the full-text (in particular, the searching of text formatted as a section header), in late-November 2020, we made the switch to Google CSE.  There were some trade-offs with the switch... the most notable of which is we have less control over when the indexing takes place.

# Google's what now?
Keepers and the DCRM RDA editor's Google account have access to DCRMR's [Google Programmable Search Engine; or Custom Search Engine, CSE for short](https://cse.google.com/cse/) custom search engine.  The CSE interface allows to test the engine, setup various search features, and tinker with the look and feel of the [DCRMR search page](https://bsc.rbms.info/Search/).  In order to make sure that the results of the search engine are accurate, we need to let Google know that there have been changes to the DCRMR website.  

Keepers and the DCRM RDA editor's Google account also have access to the [Google Search Console](https://search.google.com/search-console/welcome).  The Google Search Console is how you tell Google that your webpages need indexing.  There is lots of documentation out there on the Google Search Console tool which i will not repeat or do justice to here. Just know that the Google Search Console is where you will submit the updated sitemap created in the next step (Index > Sitemaps).

# When to request reindexing
As the DCRMR text becomes more stable as time passes, i would say quarterly would be good.  During active development, update the sitemap weekly or whenever a significant project milestone has been achieved.  Personally, i think it is best practice to run a dead link checker [(like this one)](https://www.deadlinkchecker.com/website-dead-link-checker.asp) before updating the sitemap.

# How to create a new sitemap.xml and upload the new sitemap.xml to the GitHub repository
Navigate to [xml-sitemaps.com](https://www.xml-sitemaps.com/) and type in "https://bsc.rbms.info/" follow the prompts to download the xml file to your desktop and then use Git Desktop (or Git Bash or whatever method you prefer), to replace [this file](https://github.com/rbms-bsc/DCRMR/blob/main/sitemap.xml) in the code repository.

# How to add new sitemap to the Google Search Console
As mentioned previously, log into the [Google Search Console](https://search.google.com/u/3/search-console?resource_id=https://bsc.rbms.info/) under >Index >Sitemaps and submit the location of the updated sitemap.  There are two properties for DCRMR update the https://bsc.rbms.info/ one.

NOTE: Log in as dcrm.rda[at]gmail[dot]com, which is the owner of the property (https://bsc.rbms.info/DCRMR/*) in Google Search Console.

## Creation & latest update  
Created: 2020-12-07 by kKD  
Latest update: 2022-11-15 by alt (changed URL for Google Search Console)