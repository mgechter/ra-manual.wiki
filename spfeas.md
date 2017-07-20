# PSU ACI (Linux)

- `cd ~/work`
- If you have not already cloned the repository: type `git clone https://YOUR_GITHUB_USERNAME@github.com/mgechter/slums-india.git`
- `module load python/2.7` to make sure this version of python is active.
- `pip install --user beautifulsoup4 Bottleneck colorama cython joblib matplotlib numexpr numpy opencv-python pandas psutil PySAL PyYAML retrying Rtree scikit-image scikit-learn scipy six tables xmltodict`
- Download the linux anaconda version for Python 2.7 from https://docs.continuum.io/anaconda/install/linux and follow the instructions
- When prompted, enter `/storage/work/YOUR-PSU-USERNAME/anaconda2` for the install location. Note that the `conda` command will not work until you complete the next step
- To add conda and (pending installation) spfeas to your path and enable headers for numpy, type `vi ~/.bashrc` and add the text

```
module load python/2.7

# anaconda
export PATH=/storage/work/YOUR-PSU-USERNAME/anaconda2/bin:$PATH
export CFLAGS=-I/storage/work/YOUR-PSU-USERNAME/anaconda2/lib/python2.7/site-packages/numpy/core/include

# spfeas
export PATH=/storage/home/YOUR-PSU-USERNAME/.local/bin/:$PATH
```

- Close the terminal and log back in
- `conda install gdal`
- `pip install --user /storage/work/YOUR-PSU-USERNAME/slums-india/mpglue`
- `pip install --user /storage/work/YOUR-PSU-USERNAME/slums-india/spfeas`


-----------

# Mac

These are the steps that worked for me to install mpglue and spfeas:

1. Make sure you have installed: 
 - python 2.7
 - homebrew
 - anaconda
 - setuptools ```conda install -c anaconda setuptools```
- install gcc-6 using homebrew
 - I don't know if it is crucial, but I think having Xcode helped.
 - Make sure your pip is up to date ```pip install -U pip```

2. Open **INSTALL_OSX.sh** (I used Xcode) located in india-slums>spfeas>spfeas>files.

3. Run the code **INSTALL_OSX.sh** until **LINE_BREAK3**. I did this by copy-pasting chunks of code directly into the terminal.

4. change the directory to the path for mpglue in your cloned repository, in my case I typed:

   ```cd /Users/ale/slums-india/mpglue/```
  ***NOTE***:This step may not be needed if you use the alternative in step 7.

5. Type (this corrects missing headers for numpy):

   ``` export CFLAGS=-I/Users/ale/anaconda2/lib/python2.7/site-packages/numpy/core/include/ ```

   ``` export CC=gcc-6```

In some cases, it may work to add a text file /Users/ale/.bash_profile with these two lines.

6.  Type: 

   ```python setup.py build```
   ```python setup.py install```
   And you have installed mpglue!!! 
   ***Alternative***:I think this step can also be executed by just typing 
```pip install /Users/ale/slums-india/mpglue/``` 

7. Now, to install spfeas type (substitute the path of spfeas with your own):

  ```pip install /Users/ale/slums-india/spfeas```

And you have installed spfeas!!

-----------

# Windows

*To be added*