# Linux
## Commands
`mkdir [folderName]`: make directory. Creates a new folder with the given `folderName` <br>
`ls`: list. Prints the contents of the current folder. <br>
`cd [folderPath]`: change directory. Changes the working folder to the given `folderPath` <br>
`pwd`: print working directory. Prints the path of the current working directory<br>
`Parameter Expansion`: useful for cutting strings, etc. See good explanation [here](https://stackoverflow.com/questions/19482123/extract-part-of-a-string-using-bash-cut-split) <br>
`[Tab]`: autocomplete. Press tab to autocomplete unique file & directory names.<br>
`qsub [fileName]`: qSubmit. Submit a file for processing on the HPCC <br>
`qstat`: qStatus. Check the status of your current active jobs. This is extremely useful for verifying that a submit script has completed successfully. About 30s after submitting a job, perform a qstat. If your job is in the list, then everything worked correctly. If not, try again, and if it continues to be absent, your script failed or has already resolved successfully.
##### Special cases of cd
* `cd ..`: change directory to parent. Changes the working folder to the parent of the current working folder.<br>
* `cd ~`: change directory to home. Changes the working folder to the user's home folder<br>
Additionally, `..` and `~` can always be used to represent the parent folder or the home folder, respectively.<br>


## Directory Structure, File Names, and Naming Conventions
These are the computational equivalent to cleaning glassware, checking tubing, and stocking chemicals. Do this well, and your life will be **much** easier. Do this poorly, and you will struggle to make effective progress.
### Directory Structure
A treed directory is best practice, with subdirectories organized on a continuum from broad theme to specific topic. For naming, see the [IBM Naming Conventions.](https://www.ibm.com/docs/en/aix/7.2?topic=files-file-naming-conventions). This is an [example](https://github.com/SarahEdwards/ConformationalSpace/files/10723988/tree-example.txt) of my current home directory tree. Note the many levels of subdirectories, arranged as described.

### File Names
Should be clear, specific, and easy to type.<br>
When working with multiple files with similar names, prefix codes are useful. Prefix codes are 2-3 digit alphanumeric strings that are placed at the beginning of a file name. Using prefix codes in conjunction with the tab key, it is easy to quickly type long file names.<br>
Example: I have a protein file named `1F6M Isotherm`. I submit this file to Amber for minimization using `1F6M Isotherm Min.in`. It has a corresponding heating file called `1F6M Isotherm Heat.in` and a production simulation called `1F6M Isotherm Prod.in`. Finally, I cool it using `1F6M Isotherm Cool.in` before performing a final production simulation `1F6M Isotherm Prod2.in`. In my directory, I `ls` and the following information is printed:
* `1F6M Isotherm Min.in`
* `1F6M Isotherm Heat.in`
* `1F6M Isotherm Prod.in`
* `1F6M Isotherm Cool.in`
* `1F6M Isotherm Prod2.in` <br>
These five file names are virtually identical. Additionally, they contain spaces and unnecessary capitalization. This means I will need to type 18 characters before I get unique data. Further, after running my simulation, I am given three additional files for each input (`.out`, `.rst`, and `.mdcrd`). This means I will have to type the full file name to identify which file I want to use.<br>
Instead, I should use no spaces, camel case, and prefix codes to yield:
* `i01-1f6mIsothermMin.in`
* `i02-1f6mIsothermHeat.in`
* `i03-1f6mIsothermProd.in`
* `i04-1f6mIsothermCool.in`
* `i05-1f6mIsothermProd2.in`<br>
This ensures I only need to type three characters before tab autocomplete fills in my file name for me.

### Naming Conventions
See the [IBM Naming Conventions](https://www.ibm.com/docs/en/aix/7.2?topic=files-file-naming-conventions) for broad guidelines. In short, best practice is to use lower case or camel case file names with optional prefix codes for commonly accessed files. Be specific in naming your file or directory. Avoid special characters (` / \ " ' * ; - ? [ ] ( ) ~ ! $ { } &lt > # @ & | space tab newline`). There should only be one file with a given name per directory; avoid `*.ext.1, *.ext.2, *.ext.3` or similar situations in long term file storage.

# Python
I have found it helpful to use python for much of my scripting. It is an object-oriented language and is widely used in developing websites and software, task automation, data analysis, and data visualization. Python is comparatively easy to learn, and is a highly transferrable skill, so I recommend using it!

## Version
WKU Chronos is running Python 2.6 as of 02/13/2023.

## References
Google will give you a number of python references for any question you might have. Stack Exchange is particularly helpful in finding problem-adjacent cases that may have a similar solution. Additionally, the [documentation](https://docs.python.org/2.7/) is extraordinarily helpful in providing answers. If you have any familiarity with coding at all, I would recommend beginning with the documentation and moving on from there.

## Support
Codecademy seems like the better tutorial if you aren't yet familiar with computer programming. <br>
[Educative Tutorial](https://www.educative.io/courses/learn-python-3-from-scratch) <br>
[Codecademy Tutorial](https://www.codecademy.com/learn/learn-python)


# AMBER 14

AMBER is the molecular dynamics software we use to perform conformational space searches such as simulated annealing. <br>
[Tutorial (via Web Archive)](https://web.archive.org/web/20150801200019/http://ambermd.org/tutorials) <br>
[Manual](https://ambermd.org/doc12/Amber14.pdf)

## B0 Adjustments
The following changes should be implemented to perform tutorial B0 on the WKU HPCC:
* Step 6: The tutorial indicates xLEaP as the topology & coordinate file creator. However, xLEaP is not installed on the HPCC. Use `tleap` to initialize the tLEaP program instead. Use all commands within tLEaP as indicated. Check your input coordinate and parameter topology files as indicated in step 11.
* Step 13 (And throughout): The tutorial indicates gedit as the text editor of choice. Use `vi [filename]` instead.
* Steps 18, 20, & 22: Don't be concerned if your output files are not identical to the tutorial's. MD is something like rolling a marble down a hill a thousand times in a row. It will likely end up in a very similar place, but it may take different paths to arrive there.
* Steps 26-32: VMD is not installed on the HPCC. You may download it onto your personal computer or a lab computer to complete these steps, but it is not required for our current research.
* Step 36 (And throughout): The tutorial indicates xmgrace as a graphing and plotting program of choice. However, xmgrace is not installed on the HPCC. You may download it on your personal computer or a lab computer to complete these steps, but Microsoft (MS) Excel presents a more accessible option. Note that some manual manipulation is necessary for MS Excel analysis.
* Step 38: You will need to create your own launch script to perform & submit the cpptraj analysis. Good luck!
