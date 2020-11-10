1. Navigate to https://www.algolia.com/users/sign_in
1. Log into the account using the dcrm.rda credentials (the Keepers of the Text and Editors should have this log-in information)
1. Locate the app associated with the DCRMR webpage.
1. Click "API Keys" from the left-hand menu.
1. Copy the Admin API Key to your clipboard (DO NOT use the Search-Only API Key)
1. Navigate to the root directory of the repository that is synced with your local machine (e.g. C:\blah\blah\blah\DCRMR); make sure that you're on the MasterBranch in GitHub Desktop.
1. Open Git Bash on your computer and navigate to the root directory.
1. Type the following command to re-index the Algolia search app:
> ALGOLIA_API_KEY=your_admin_api_key bundle exec jekyll algolia

You should see progress bars and a report of all the files indexed, if not stop and ask for help.
Add the date and your initials to the log below.

Reindexed Log:  
2020-07-23 kKD  
2020-07-29 kKD  
2020-08-07 ALT  
2020-08-24 kKD  
2020-08-31 kKD  
2020-09-03 kKD  
2020-09-09 kKD  
2020-09-24 kKD  
2020-09-28 kKD  
2020-11-10 ALT

## Version history
| Date | Initials | Comment |
| ---| ---| ---|
| 2020-08-19 |kkd |Created version history |