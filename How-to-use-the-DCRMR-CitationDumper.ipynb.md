## How do i install Anaconda Navigator?
1. Download the [Anaconda Navigator installer](https://www.anaconda.com/products/individual) that is compatible with your operating system.
2. Refer to the official [Anaconda install docs](https://docs.anaconda.com/anaconda/install/) for your operating system.

## How do i check which packages are in my current Anaconda environment?
1. After Anaconda Navigator is installed, open the application from your Start menu.
2. Select Environments.
3. Scroll down and review the current list of installed packages on the right.

## Which packages do i need to run CitationDumper.ipynb?
You will need the following packages to run the script.
* Docx (probably installed from DCRMR the book script)
* Re (usually comes pre-installed)
* csv (usually comes pre-installed)

## Where do i put the *.docx file and script?
1. Using Github, sync the most current version of the '_composed.docx' *from the appropriate branch*. If necessary, generate _composed.docx by running the [How to use the DCRMR the book.ipynb](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-the-DCRMR-the-book.ipynb) using files *from the appropriate branch*.
2. Create a temporary folder on your local desktop or other preferred location.
3. Copy and paste the '_composed.docx' to this temporary folder. Reminder: We recommend copy/pasting these files out of the GitHub-synced location because we do not want the files created through this process accidentally pushed to GitHub.
4. Copy/paste the CitationDumper.ipynb out of the GitHub desktop repository directory into that same temporary folder. Remember: the script has to reside in the same folder as the  '_composed.docx' file.

## How do i get started with Jupyter Notebook?
1. In Anaconda Navigator, launch Jupyter Notebook.
2. Use Jupyter Notebook to navigate to the folder with the script and '_composed.docx' file.
3. Double click CitationDumper.ipynb to open the file.

## How do i create the list of citations?
1. Press “ctrl+enter” to run the first cell.
2. If needed, adjust the file name of the *.docx file before running the second cell.
3. Run all the remaining cells in succession “ctrl+enter”.
4. If the script is successful, a new file will appear in the temporary folder named 'citations.txt'.
5. Copy and paste the list into a spreadsheet, format as a number, and sort ascending. 
6. Delete unwanted numbers, including LC PCC PS numbers (1.7.5) and DCRMR release numbers (start 202_) from the Changelog. 
7. Copy and paste the list back into a text document. If it’s the official citation number list for a release, give it the file name, e.g., “citations_DCRMR_release_2022_2_0_0” (the final part of the file name is the release number) and save it in the [assets/citations](https://github.com/rbms-bsc/DCRMR/tree/main/assets/citations) folder.



## Creation & latest update
Created: 2022-11-06 by ALT  
Latest update: 2022-11-23 by kKD (populated placeholder page with contents of the keeper gdoc draft)