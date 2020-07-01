1. Navigate to https://www.algolia.com/users/sign_in
1. Log into the account using the dcrm.rda credentials (the Keepers of the Text and Editors should have this log-in information)
1. Locate the app associated with the DCRMR webpage.
1. Click "API Keys" from the left-hand menu.
1. Copy the Admin API Key to your clipboard (DO NOT use the Search-Only API Key)
1. Open Git Bash on your computer.
1. Type the following command to re-index the Algolia search app:
> ALGOLIA_API_KEY=your_admin_api_key bundle exec jekyll algolia

