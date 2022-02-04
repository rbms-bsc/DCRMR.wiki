# How to install Anaconda Navigator
1. If you have a Windows machine and unsure if your architecture is 32-bit or 64-bit, right-click on "This PC" in File Explorer and select "properties."  Locate this information under "System type:".  Usually, architectures are x64-bit these days. 
1. Download the [Anaconda Navigator installer](https://www.anaconda.com/products/individual) that is compatible with your operating system.  
1. Refer to the official [Anaconda install docs](https://docs.anaconda.com/anaconda/install/) for your operating system.

# How to check which packages are in your current Anaconda environment.
1. After Anaconda Navigator is installed, open the application from your Start menu.
1. Select Environments.
1. Scroll down and review the current list of installed packages on the right.

# Which packages do i need to run DCRMR the book.ipynb?
You will need the following packages to run the script.
* pip (usually comes pre-installed)
* os (usually comes pre-installed)
* docx
* pypandoc
* docxcompose

# How do i install the packages i need?  
1. In the left-hand navigation pane, select "Environments".
1. Locate the triangular "play" button next to the words "base (root)". 
1. Click the play button.
1. Click "Open iPython".
1. At the command prompt, type "[package name] -V" (without the brackets) to see if the package is already installed and its version. 
1. If the package is not already installed, you will need to install it using the following commands respectively:
*  install pip
*  install os
*  pip install python-docx
*  conda install -c anaconda pypandoc
*  pip install docxcompose
*  (Optionally) pip install pymarc

7. You should see the packages downloading to your environment and installing followed by a success message.  If this doesn't happen, stop and seek help.

# Downloading and strategically placing the *.md files and python script
1. Using Github, sync the most current version of the *.md files **FROM THE APPROPRIATE BRANCH**.  The Markdown files are located within the _pages folder and organized by chapter subfolders.
2. Create a temporary folder on your local desktop or other preferred location.
3. Copy and paste the contents of the GitHub-synced chapter folders to this temporary folder.  Reminder: We recommend copy/pasting these files out of the GitHub-synced location because we do not want the "*.docx" files created through this process accidentally pushed to GitHub.
4. Copy/paste the DCRMRthebook.ipynb out of the GitHub desktop repository directory into that same temporary folder.  Remember: the script has to reside in the same folder as the ALL of the *.md files you want to process. Also, if you right-click and save-as in a browser, the script may not work. 
5. Make sure the *.md hierarchy is flat (i.e., all the *.md files of the various chapter subfolders must be organized into a root folder).

# Get the script ready to go in Jupyter Notebook
1. In Anaconda Navigator, launch Jupyter Notebook.
2. Use Jupyter Notebook to navigate to the folder with the script and *.md files.
3. Double click DCRMRthebook.ipynb to open the file.

# Creating the *.docx files
1. (If necessary) Put your cursor in the first cell (starts with "import pypandoc") and click the "Run" button (or press Cntl+Enter). 
2. Run the second cell.  The output from the second cell will be the location of the folder you're in; for example, "C:\\Users\\username\\Desktop\\CurrentFolder".
3. In the third cell, change 'path\to\directory' to your current location by copy and pasting the output from the second cell; for example, change "directory = 'path\to\directory'" to "directory = 'C:\\Users\\username\\Desktop\\CurrentFolder'".
4. Run the third cell. 
5. Run the fourth cell.  As the fourth cell runs, an alphabetical printout of the files created will display below. Wait until all files have been created.  The last one is usually "Year-degree-granted".

# Combining all *.docx files into one 
1. Before running the fifth cell, update the list of files so it matches the current Order of the Text.  The Order of the Text changes over time.  You will want to check all the list entries to make sure all files are accounted for and that the file names (including capitalization and hyphens) are correct.  If the script chokes, it probably will choke because a file the script is anticipating is either missing from the folder or named incorrectly (that is, there will be an error message regarding a missing package).  All filenames should end in '.md.docx', be surrounded by single quotes, and a comma needs to between each entry.  You are able to add a hard return if it helps with the lengthy display.
2. After the Order of the Text is updated, run the fifth cell.
3. Wait patiently.  The composer that combines all the files can take up to 3 or more minutes to complete.
4. If the script is successful, a new file will appear in the same directory as the individual *.docx files called '_composed.docx'.  

# Post-processing
See [DCRMR the book post processing](https://github.com/rbms-bsc/DCRMR/wiki/DCRMR-the-book-post-processing) for next steps.

|Date|Initials|Comment|
|---|---|---|
|2020-08-19|kkd|Created page|
|2021-04-13|kkd|Updated page and links; depreciated Public review script instructions and added relevant sections here |
|2022-02-04|kkd|Updated script and documentation to use docxcompser library which fixed many formatting problems from version 1|