for Mac
---------------------------
- **Losing connection due to a _broken pipe_**: 
one simple fix would be to create a local ssh config file for your user profile on your Mac.  Simply create a file called config in the same directory as your ssh known_hosts file (e.g. /Users/<username>/.ssh/config) and add the following to it:
```
 Host aci-b.aci.ics.psu.edu
           ServerAliveInterval 60
```
- **Not being able to connect to ACI and receiving an unknown host warning**: 
try removing the offending key by running the following command,

`ssh-keygen -R aci-b.aci.ics.psu.edu`

If this command does not work, try running

`sed -i '/aci-b.aci.ics.psu.edu/d'  ~/.ssh/known_hosts`

If this command does not work either, you will need to manually edit you known_hosts file by deleting the line that begins with aci-b.aci.ics.psu.edu .
- **When using spfeas, you get an ImportError like this:**
```
  File "/storage/home/axl5463/.local/lib/python2.7/site-packages/mpglue/vector_tools.py", line 36, in <module>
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
  Once you're done with edits, save the changes and exit typing `ESC`+ `:wq``
  3. Back in the command line, type `ln -s /usr/lib64/libjpeg.so.62 ~/work/local_software/lib64/libjpeg.so.8`

 If this doesn't work, try intalling the jpeg package:
  1. Go to the [libjpeg website](http://libjpeg.sourceforge.net/) and download the sourcecode (tarball)
  2. To transfer the file to ACI, in your terminal, type `scp -r ~/Downloads/jpegsrc.v6b.tar.gz psuid@aci-b.aci.ics.psu.edu:~/work/download/`
  3. Now, open a session in ACI and type `mkdir ~/work/local_software` (If it already exists, skip this step)
  4. To build, and install libjpeg, we type:

```
cd ~/work/download/
tar xzf jpegsrc.v6b.tar.gz
rm -rf jpegsrc.v6b.tar.gz
mkdir /storage/work/yourPSUid/local_software/bin/
mkdir -p /storage/work/yourPSUid/local_software/man/man1/
cd ./jpeg-6b
./configure --prefix=/storage/work/yourPSUid/local_software
make
make install
```
**NOTE:** Since normal users cannot write to the global tree (and it would not be useful to do so, since this part of the system is not shared to the compute nodes), packages need to installed locally. For standard Linux build systems, this is normally accomplished using the --prefix option (note that -- is two -) for configure.
