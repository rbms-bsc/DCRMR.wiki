# How to install python-docx

1. Very similar to how pypandoc is installed [as described here](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-the-Public-review-script.ipynb#how-to-install-pypandoc-and-pymarc-if-you-are-so-inclined).  At the command prompt type "pip install python-docx" you will also need pypandoc installed ([instructions here](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-the-Public-review-script.ipynb#how-to-install-pypandoc-and-pymarc-if-you-are-so-inclined))

# Downloading and strategically placing the *.md files and python script

1. Clone/sync the most current version of the files in the _pages folder to your local desktop. If you use Git Desktop to keep these files synced with GitHub, i recommend moving these directories out of the synced location because we really don't accidentally want the '`*`.docx" files synced back to GitHub as well.

1. Wherever it is that you've decided to plop the contents of the _pages folder containing all of the repositories' downloaded "*.md" files, place the DCRMRthebook.ipynb there, and make sure the hierarchy is flat (i.e. copy all the *.md files out of the various subfolders into one root folder).  Remember: the script has to reside in the same folder as the ALL of the files you want to process.

# Update the contents list so it matches the current Order of the Text.

1. The script contains a list of filenames as is depicted in the current Order of the Text.  The Order of the Text changes over time.  You will want to check all the list entries to make sure all files are accounted for, the file names (including capitalization) are correct.  If the script chokes, it probably will choke because a file the script is anticipating is either missing from the folder or named incorrectly (it will whine about a package missing).  All filenames should end in '.md.docx'.

# How to run the script

1. Basically this is the exact same script and has the exact same functionality as the Public review script [as described here](https://github.com/rbms-bsc/DCRMR/wiki/How-to-use-the-Public-review-script.ipynb#how-to-run-the-script) except with an extra function added at the end.  The extra function at the end uses python-docx to collocate all the files together into a single MS Word document.
1. If the script is successful, you will see a new file in the same directory called 'merged.docx'.  Upon initial opening, Word may give you an error that the file is corrupted (this is due to the table formatting in several areas of the text), but confirm that you want to recover the file and the text, although not exactly beautiful or well formatted, the contents should appear.