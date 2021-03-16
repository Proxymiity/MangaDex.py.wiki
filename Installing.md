# Installing using Pip
Pip is the standard method of installing a package on Python. Here's a list of commands you can try:
- `pip install --upgrade MangaDex.py`
- `python -m pip install --upgrade MangaDex.py`

If these doesn't work then you can try replacing `pip` with `pip3` and/or `python` with `python3`, depending on the version of Python installed on your OS.  

# Installing using the .whl file
If your internet connection isn't working, you can install this using the .whl file.
1. Download the latest .whl file on the [Releases page](https://github.com/Proxymiity/MangaDex.py/releases/latest).
2. Open a terminal to the location where you've downloaded the .whl file, then `pip install MangaDex.py-*.whl`

# Downloading the raw package
If all the methods above aren't working, then you can download the raw package.
1. Download the latest .tar.gz on the [Releases page](https://github.com/Proxymiity/MangaDex.py/releases/latest) and untar it.
2. Inside the `MangaDex.py-x.y.z` folder, copy the `MangaDexPy` folder to the root of your project directory.
3. Install [Requests](https://github.com/psf/requests/tree/master/requests)
4. Try to import it using `import MangaDexPy`