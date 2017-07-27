# PSU ACI (Linux)

- `cd ~/work`
- If you have not already cloned the repository: type `git clone https://<YOUR_GITHUB_USERNAME>@github.com/mgechter/slums-india.git`
- `module load python/2.7` to make sure this version of python is active.
- `pip install --user beautifulsoup4 Bottleneck colorama cython joblib matplotlib numexpr numpy opencv-python pandas psutil PySAL PyYAML retrying Rtree scikit-image scikit-learn scipy six tables xmltodict`
- Download the linux anaconda version for Python 2.7 from https://docs.continuum.io/anaconda/install/linux and follow the instructions
- When prompted, enter `/storage/work/<YOUR-PSU-USERNAME>/anaconda2` for the install location. Note that the `conda` command will not work until you complete the next step
- To add conda and (pending installation) spfeas to your path and enable headers for numpy, type `vi ~/.bashrc` and add the text

```
module load python/2.7

# anaconda
export PATH=/storage/work/<YOUR-PSU-USERNAME>/anaconda2/bin:$PATH
export CFLAGS=-I/storage/work/<YOUR-PSU-USERNAME>/anaconda2/lib/python2.7/site-packages/numpy/core/include

# spfeas
export PATH=/storage/home/<YOUR-PSU-USERNAME>/.local/bin/:$PATH
export PYTHONPATH=~/.local/lib/python2.7/site-packages:$PYTHONPATH
```

- Close the terminal and log back in
- `conda install gdal`
- `pip install --user /storage/work/<YOUR-PSU-USERNAME>/slums-india/mpglue`
- `pip install --user /storage/work/<YOUR-PSU-USERNAME>/slums-india/spfeas`

At this point spfeas should be installed and ready to use. To test it type `spfeas -h`. The help section should be printed in your terminal.

___

## If SpFeas doesn't work, these are some solutions to problems we've encountered.

### ***You get an ImportError like this:***

```
  File "/storage/home/<YOUR-PSU-USERNAME>/.local/lib/python2.7/site-packages/mpglue/vector_tools.py", line 36, in <module>
    raise ImportError('GDAL must be installed')
ImportError: GDAL must be installed
````
1.Open `.bashrc` typing: `vim ~/.bashrc`

2. To start editing, type `i` and add the following text:

  ```
  export PATH=/storage/work/<myPSUid>/local_software/bin:$PATH
  export LD_LIBRARY_PATH=/storage/work/<myPSUid>/local_software/lib:$LD_LIBRARY_PATH
  export LD_LIBRARY_PATH=/storage/work/<myPSUid>/local_software/lib64:$LD_LIBRARY_PATH
  export C_INCLUDE_PATH=/storage/work/<myPSUid>/local_software/include:$C_INCLUDE_PATH
  export CPLUS_INCLUDE_PATH=/storage/work/<myPSUid>/local_software/include:$CPLUS_INCLUDE_PATH
  ```
  Once you're done with edits, save the changes and exit typing `ESC`+ `:wq`

3. Back in the command line, type `ln -s /usr/lib64/libjpeg.so.62 ~/work/local_software/lib64/libjpeg.so.8`

 If this doesn't work, try intalling the jpeg package:
  + Go to the [libjpeg website](http://libjpeg.sourceforge.net/) and download the sourcecode (tarball)
  + To transfer the file to ACI, in your terminal, type `scp -r ~/Downloads/jpegsrc.v6b.tar.gz psuid@aci-b.aci.ics.psu.edu:~/work/download/`
  + Now, open a session in ACI and type `mkdir ~/work/local_software` (If it already exists, skip this step)
  + To build, and install libjpeg, we type:

```
cd ~/work/download/
tar xzf jpegsrc.v6b.tar.gz
rm -rf jpegsrc.v6b.tar.gz
mkdir /storage/work/<YOUR-PSU-USERNAME>/local_software/bin/
mkdir -p /storage/work/<YOUR-PSU-USERNAME>/local_software/man/man1/
cd ./jpeg-6b
./configure --prefix=/storage/work/<YOUR-PSU-USERNAME>/local_software
make
make install
```
**NOTE:** Since normal users cannot write to the global tree (and it would not be useful to do so, since this part of the system is not shared to the compute nodes), packages need to installed locally. For standard Linux build systems, this is normally accomplished using the --prefix option (note that -- is two -) for configure.

___

### ***You get an MKL FATAL ERROR:***

`Intel MKL FATAL ERROR: Cannot load libmkl_avx2.so or libmkl_def.so.`

Then try 
```
conda install nomkl numpy scipy scikit-learn numexpr
conda remove mkl mkl-service
```
___

### ***You get an ImportError like this:***

```
  File "mpglue/classification/_morph_cells.pyx", line 22, in init mpglue.classification._morph_cells (mpglue/classification/_morph_cells.c:18498)
ImportError: Pymorph must be installed
```
Then try 
```
pip install --user pymorph
```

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

2. Type (this corrects missing headers for numpy):

   ``` export CFLAGS=-I/<YOUR/HOME/PATH>/anaconda2/lib/python2.7/site-packages/numpy/core/include/ ```

   ``` export CC=gcc-6```
You can actually add this to `~/.bashrc`, but it dind't work for me, so I typed it directly in the terminal.

3. change the directory to the path for spfeas in your cloned repository, in my case I typed:

   ```cd /<YOUR/HOME/PATH>/slums-india/spfeas/```

4.  Type: 

   ```python setup.py build```
   ```python setup.py install```

***NOTE***:This step may not be needed if you use the alternative in step 5.

5. ***Alternative***:I think steps 3-4 can also be executed by just typing 
```pip install /<YOUR/HOME/PATH>/slums-india/mpglue/``` 

Now, to install spfeas type (substitute the path of spfeas with your own):

  ```pip install /<YOUR/HOME/PATH>/slums-india/spfeas```

And you have installed spfeas!!

-----------

# Windows

*To be added*