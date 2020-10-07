# How to install Anaconda Navigator
1. Download the [Anaconda Navigator installer](https://www.anaconda.com/products/individual) that is compatible with your operating system.  
1. If you have a Windows machine and unsure if your architecture is 32-bit or 64-bit, right-click on "This PC" in File Explorer and select "properties."  Locate this information under "System type:"  Usually, architectures are x64-bit these days.  Mac folks, you are on your own.  IDEK.

# How to install pip (it may already be installed)
1. After Anaconda Navigator is installed, open the application from your Start menu.
1. In the left-hand navigation pane, select "Environments."
1. There will be a triangular "play" button next to the words "base (root)," left click this play button and click, "Open Python."
1. At the command prompt, type "pip -V" to see if pip is already installed and its version. **ALT note: I had to open in iPython; if I type "pip -V" in python, I'm told "name 'pip' is not defined".**
1. If pip is not already installed, at the command prompt, type "install pip."
1. You should see the package downloading to your environment and installing followed by a happy success message.  If this doesn't happen, stop and seek help.

# How to install pypandoc (and pymarc if you are so inclined!)
1. Click on the triangular "play" button again, but this time, click "Open with iPython"
1. To install [pypandoc](https://anaconda.org/anaconda/pypandoc) at the command prompt, type "conda install -c anaconda pypandoc".
1. You should see the package downloading to your environment and installing followed by a happy success message.  If this doesn't happen, stop and seek help.
1. To install [pymarc](https://gitlab.com/pymarc/pymarc) at the command prompt, type "pip install pymarc".
1.  You should see the package downloading to your environment and installing followed by a happy success message.  If this doesn't happen, stop and seek help.

# Downloading and strategically placing the *.md files and python script
1. Clone/sync the most current version of the files in the [_pages folder](https://github.com/rbms-bsc/DCRMR/tree/master/_pages) to your local desktop.  If you use Git Desktop to keep these files synced with GitHub, i recommend moving these directories out of the synced location because we **really** don't accidentally want the '*.docx" files synced back to GitHub as well. 
1. Wherever it is that you've decided to plop the folders of "*.md" files, navigate to the 'chapter level' contents (e.g. ppdm chapter, other-notes chapter, etc.) and download the [Public-review-script Jupyter Notebook](https://github.com/rbms-bsc/DCRMR/blob/master/Python%20scripts%20for%20Keepers/Public-review-script.ipynb) to that same location.  The script has to reside in the same folder as the files you want to process.

# How to run the script
1. In Anaconda Navigator, launch Jupyter Notebook.
1. In Jupyter Notebook, navigate to the directory containing the "*.md" and python script files.
1. Double-click the 'Public-review-script.ipynb' file to open it.
1. Run the top cell by hitting shift + enter.
1. Insert a new cell, and type "pwd" to display the directory path and run the cell.
1. Replace "C:\\Path\\to\\Directory\\with\\files" with the directory path.
1. From the Kernel menu, click "Restart & Run All".
1. As the script runs, the output should list the "*.md" files processed and the File Explorer will show the populated "*.docx" files.
1. Navigate to the folder with the *.md files.  You should see the *.docx files there as well.  same filename as *.md files but with *.docx appended to the end.

## Version history
| Date | Initials | Comment |
| ---| ---| ---|
| 2020-08-19 |kkd |Created version history |