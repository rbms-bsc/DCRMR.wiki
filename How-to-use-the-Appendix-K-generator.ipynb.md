## Downloading and strategically placing the *.md files and python script
1. Clone/sync the most current version of the files in the _pages folder to your local desktop. If you use Git Desktop to keep these files synced with GitHub, i recommend moving these directories out of the synced location because we really don't accidentally want the '*.docx" files synced back to GitHub as well.

1. Wherever it is that you've decided to plop the folders of "*.md" files, make sure the '*'.md files are in a flat hierarchy (i.e. no subfolders, all the files dumped into one folder) and place the script in that folder as well.  The script needs to be in the same folder as the files in order for it to work.
 
How to run the script
1. In Anaconda Navigator, launch Jupyter Notebook.
1. In Jupyter Notebook, navigate to the directory containing the "*.md" and python script files.
Double-click the 'Appendix K generator.ipynb' file to open it.

1. Add the directory path to the folder (the one with the script and files in it) before running the cells
1. Run the top cell by hitting shift + enter.
1. From the Kernel menu, click "Restart & Run All".
1. As the script runs, the output should list all the section headers (they start with ##) for all the .md files in the folder.  

## Post-script processing
1. Copy and paste the output into Excel, GoogleDocs, or Calc... your spreadsheet tool of choice.  use "Find replace all" to get rid of the hashtags, fix errors, and sort the column in ascending order.  You may need to fiddle with the roman numerals and get things just so.  Future kalan could make the script better, but for now, this gets the job done even if in a somewhat dirty fashion.