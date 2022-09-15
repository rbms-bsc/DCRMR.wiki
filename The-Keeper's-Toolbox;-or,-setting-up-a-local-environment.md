# Why this guide exists
This wiki documentation will walk through installing software and readying an environment appropriate for local dcrmr development.  Although these steps are not required to manage and update the repository, the following tools and steps will allow Keepers to compile the dcrmr website on a localhost readily enabling testing, tweaking, and adding instructions without committing and waiting for GitHub Pages to compile and build the website.  Going through this process will save keepers a lot of precious time and development effort in the long run.  Again, this document is not to duplicate pre-existing documentation out there in the world, but rather contextualize it for the dcrmr editorial process.

# Can you give me an example of why i would develop on the localhost?
Let's say the RBMS RDA Editorial Group has requested a series of small css formatting tweaks.  Without using the localhost, you would have to git commit, git push, wait for GitHub Pages to build and deploy those changes, see if you actually like the results, and then start the whole process over again if you don't with making yet more tweaks.  Using these instructions can help you test out changes such as this in *almost* real-time.  It also helps to spot typos or other formatting errors while adding new instructions by previewing work done before committing that work to GitHub.

# What tools will i need to install?
You will need to install Ruby, the Ruby Jekyll gem, the Algolia gem, the bundler gem, Notepad++, and GitHub Desktop.  If you are a Windows user, we also recommend installing Git Bash.  Mostly, you’ll only need to follow the instructions for installation once at the initial setup per machine. 

# Do i **HAVE** to use these tools?  What if i like using X tool or Y method instead?
The workflow listed below is one that we've tried and tested and found to be true (and relatively easy to teach to new Keepers).  We've tried to stick with tools that are free and/or open source (in the spirit of DCRMR).  You do what works for you.  You are the Keeper now.  This is what has been working for us (and in all transparency, in a largely Windows-based environment).

# How do i install Git Bash?
For Windows users, we strongly recommend downloading Git Bash from [Git for Windows](https://gitforwindows.org/).  This will allow you to contextually right click and run Git from the command terminal within the current windows folder structure (i.e., this saves a lot of time changing directories through endless folders and inevitably getting annoyed and/or lost).

# How do i install Ruby?  
You install Ruby by following the instructions appropriate to your operating system as listed below.  
* [Windows](https://jekyllrb.com/docs/installation/windows/)
* [MacOS](https://jekyllrb.com/docs/installation/macos/)

**N.B.** Be patient during the ruby install.  It can take a long while to install and will cycle through some attempts.

# How do i install Jekyll?
After [Ruby+Devkit and the other prerequisites](https://jekyllrb.com/docs/installation/) are installed, you should install the jekyll and bundler gems in a command terminal.  See the [quickstart guidelines](https://jekyllrb.com/docs/#instructions) or type the following command into a Git terminal:
`gem install jekyll bundler`

# How do i install GitHub Desktop?
We strongly recommend following [these prompts](https://desktop.github.com/) to download the version of GitHub Desktop appropriate to your operating environment.

# How do i install Notepad++?
Notepad++ is a life changing experience.  Prepare your body by [following these instructions](https://notepad-plus-plus.org/downloads/) for your own operating system.

# How do i clone the remote repository to my machine?
1. Open GitHub Desktop.
1. Select the File menu and click “Clone a repository” (or follow the instructions [Cloning a repository from GitHub to GitHub Desktop](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop)).  Generally, you'll only have to clone the repository to your local machine once during the initial setup.
1. Copy and paste the https://blah.git from the bright green code dropdown button on the middle of the repository code page on the repository website (You will have to do this twice in two different folder structures.  Once for production: rbms-bsc/DCRMR and once for development: dcrmr/ dcrmr.github.io)
1. Fetch the origin for good measure.

# Where is the cloned repository on my machine?
In GitHub Desktop, click the Repository menu and click “Show in Explorer”.  A window should appear displaying the root structure of the repository as it exists on your machine.

# How do i install the ruby gems that i need?
After navigating to the root structure of the repository, you will need to install several ruby gems.  [More on installing bundler](https://bundler.io/) Right-click within the "DCRMR" folder and select "GitBash here".  (If you are a mac user, you'll have to navigate to the repo's root folder in some similar fashion.)  In the Git terminal type the following:  
`gem install bundler`  
`gem install algolia`  

When installing Ruby 3.0 and above, you will also need to run:  
`bundle add webrick`

# Okay, my gems are installed.  What next?
After the ruby gems are installed, you will still have to install the bundle itself. ([More on bundle](https://dzone.com/articles/rails-bundle-install-and-gemfile-So)) You may also have to add a Gemfile if one is not present.  Again, GitBash within the root directory from the cloned repository on your desktop and type the following:  
`bundle install`  
`git add Gemfile Gemfile.lock`

# Install fonts
Make sure that the [DCRMR preferred fonts](https://github.com/rbms-bsc/DCRMR/wiki/Preferred-fonts) are installed.  If not, install them.

# How do i create a local environment?
1. Right click within the repository’s Explorer window that appears and select “Git bash here”.  
1. In the Git terminal, type the following command:
`bundle exec jekyll serve`
1. Wait for the website to compile.
1. Open your favorite browser window and navigate to: 
`http://localhost:4000/DCRMR/preface/`.
1. Make changes to the repository as needed and test the changes locally by viewing on localhost and working back and forth between Notepad++ and the localhost.

**N.B.** Keep an eye on the domain throughout the development process.  There are various links (e.g., clicking on the cover image or doing a search) that will take you back to the production version of the website.  This generally just causes mirthful Keeper confusion rather than harm.  

**N.B.** Always be aware and LOOK at where your commits are going  (this will also show at the top of a Git Terminal) to see whether you are in the production or forked repository AND which branch you are committing to within that repository.  You should never make changes to the main branch without testing and/or editorial permission.  Commits should generally be made on a development branch.

## Okay, i like what i did.  How do i make those changes appear in GitHub?
Save your changes.  Open GitHub Desktop.  Review the changed files.  Comment and commit to the repository.  Push the changes back to remote.  Again, please review the official GitHub documentation on [Git Commit](https://github.com/git-guides/git-commit) and [Git Push](https://github.com/git-guides/git-push).  Also make sure to review the local documentation on [Best practices for forks and branches](https://github.com/rbms-bsc/DCRMR/wiki/Best-practices-for-forks-and-branches).

# How do i stop the local development environment when i’m done?
In the terminal window tasked with compiling the website on localhost, type Ctrl+C.  

## Creation & latest update  
Created: 2022-03-02 by kKD  
Latest update: 2022-09-09 by kKD (main branch switchover)