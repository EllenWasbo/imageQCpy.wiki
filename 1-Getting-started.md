<!-- WIKIDOC PDFONLY
<h2 class="breakbefore">###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

### Exe file

An exe version is coming...

### Install the python package

Clone the repository from GitHub or download the zip. Then create a virtual environment. If using Anaconda start the cmd.exe Prompt:

```bash
conda create --name viQC python=3.9.7
conda activate viQC
cd <to the folder above folder src>
pip install -e .
```
If you have trouble with this (like I have on an hospital computer with restrictions) create an [issue](https://github.com/EllenWasbo/imageQCpy/issues) and hopefully you could get some advices from me or others with similar issues.

Later you can run the application like this:
```bash
conda activate viQC (if not already activated)
python -m imageQC.imageQC
conda deactivate (when finished - I often forget and it probably have no negative effect)
```