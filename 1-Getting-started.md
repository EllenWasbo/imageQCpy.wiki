<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Release notes](#release-notes)
* [Download and run as exe](#exe-file)
* [Download and run as python code](#install-the-python-package)
  * [Run the python code in dedicated virtual environment](#run-the-python-code-in-dedicated-virtual-environment)
  * [Run the python code without dedicated virtual environment](#run-the-python-code-without-dedicated-virtual-environment)
  * [Run python code with Spyder](#run-python-code-with-spyder)

## Release notes

Changes to imageQCpy is logged in this document of [Commit messages](https://github.com/EllenWasbo/imageQCpy/blob/main/commit_messages.md).

## Exe file

It is recommended to run the Python version to better report errors, but if that is not an option or too unfamiliar to you, please feel free to use the exe version. The exe version will not be updated as frequent as the Python version so that would be another drawback to consider.
Download [last exe version = v3.1.23](https://www.dropbox.com/scl/fi/czahrmby2gkuekkcnrdeh/imageQC.zip?rlkey=0tof4iuk66a0muxpooi8wzs1k&st=iqgx5xvc&dl=0), unzip and run imageQC.exe from the imageQC folder.

## Install the python package
From [Code](https://github.com/EllenWasbo/imageQCpy) press the Code button and find the link to download the zip in the dropdown menu (or clone the repository if you are familiar with that). 

NB - I have experienced a slow startup of imageQC if the files are started from a network disc. Try copying the imageQCpy-main folder locally and run the program from there. The configuration settings may still be on a shared network disc.
To reduce the size of the folder you could delete the imageQCpy-main/tests folder with test images (which is ~50MB of the total of ~55MB).

## Run the python code in dedicated virtual environment
This is how I prefer running the code. If you are not allowed to create a virtual environment or have other issues with this option due to restrictions on your hospital computer - try the [other options below](#run-the-python-code-without-dedicated-virtual-environment).

Start a project in PyCharm to activate a virtual environment or if using Anaconda start the cmd.exe Prompt:

```bash
conda create --name viQC
conda activate viQC
```
Change directory to the folder above the folder called src.
```bash
cd <to the folder above folder src>
```
If you use Spyder with Anaconda you should, before the next step, consider deleting the lines about PyQt5 and matplotlib from the file setup.cfg from the folder above src. (This depend probably also on which version of Anaconda you are on).
```bash
pip install -e .
```
(If you did not remove pyqt5 from setup.cfg and get warnings about pytq5 try: `pip uninstall pyqt5` and possibly `pip uninstall matplotlib`)
(If trouble starting spyder after this and uninstall pyqt5 fails to fix this problem you could open another cmd.exe and create another virtual environment f.x. called 'spy' and ```conda install spyder```. You could then start spyder from this by typing spyder. At least that is how I have ended up for some computers where I have messed up and are not competent enough to solve the problem.)

On my hospital computer I need to [edit the .condarc file](https://conda.io/projects/conda/en/latest/user-guide/configuration/use-condarc.html) to set the proxy_servers settings before running pip install -e .

To run the application:
```bash
python -m imageQC.imageQC
```
The next time you want to start the program you can run this in the cmd.exe:
 ```bash
conda activate viQC
python -m imageQC.imageQC
```
For simplify updates to later versions you could copy the contents of src\imageQC to C:\users\<username>\anaconda3\Lib\imageQC and just replace this folder with new versions.

To start the program with shorter coding than the above two lines of code you may put this into a iqc.bat file with this content:
```bash
@ECHO OFF
call activate viQC
python -m imageQC.imageQC
```
Make sure this iqc.bat file is located on the default path when you open your cmd-window. Write iQC.bat in cmd-window to run it.

## Run the python code without dedicated virtual environment
If you run other Python programs than imageQC, please make sure that the required python packages (requirements.txt) are not in conflict with your other
Python programs. You could try deleting those lines from requirements.txt. If you are running Spyder you should probably remove PyQt5 and matplotlib from requirements.txt to avoid issues.

Clone the repository from GitHub or download the zip. Then using Anaconda start the cmd.exe Prompt:

```bash
cd <to the folder above folder src>
pip install --user --proxy=http://<proxyserver_name>:<port#> -r requirements.txt
```
On my hospital computer I need the --proxy=http://<proxyserver_name>:<port#> as an argument to the pip install arguments. If your not behind a proxy server skip that argument.

Now to run the code you will need to run a script to redefine import statements (they need to be different than in the solution installing imageQC as a package).

Still in the folder above src:
```bash
cd <to the helper_scripts folder>
python -m replace_import.py
```
Locate src folder in the popup dialog. Yes to remove imageQC. from the import statements.

Now go back to the folder above src and then to the src/imageQC folder.
```bash
cd ..
cd src\imageQC
python -m imageQC
```
Next time cd to src\imageQC and run imageQC is the only thing you will need to start the program. 
On my hospital computer I needed to uninstall PyQt5 after installing all from requirements.txt as Spyder needed an older version. 
If that is also the case for you:
```bash
pip uninstall PyQt5
```
Verify that you remove it from your user folder and accept with Y for yes. Then you can try running imageQC again.


## Run python code with Spyder

Do the same as above except for tha last bit on how to run imageQC. Open ...src\imageQC\imageQC.py in Spyder and run the file.
