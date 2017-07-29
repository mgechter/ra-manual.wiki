1. `mkdir ~/work/local_software`
2. `vi ~/.bashrc`
3. Type `i` and add the following text:

```
export PATH=/storage/group/mygroup/local_software/bin:$PATH
export LD_LIBRARY_PATH=/storage/group/mygroup/local_software/lib: $LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/storage/group/mygroup/local_software/lib64: $LD_LIBRARY_PATH
export C_INCLUDE_PATH=/storage/group/mygroup/local_software /include:$C_INCLUDE_PATH
export CPLUS_INCLUDE_PATH=/storage/group/mygroup/local_software /include:$CPLUS_INCLUDE_PATH
```

Since normal users cannot write to the global tree (and it would not be useful to do so, since this part of the system is not shared to the compute nodes), packages need to installed locally. For standard Linux build systems, this is normally accomplished using the --prefix option (note that -- is two -) for configure.

For example, to get, build, and install libsnappy, this is done like this

```
wget https://github.com/google/snappy/releases/download/1.1.3 /snappy-1.1.3.tar.gz
tar xzf snappy-1.1.3.tar.gz
rm -rf snappy-1.1.3.tar.gz
cd ./snappy-1.1.3
./configure --prefix=/storage/work/mdg5396/local_software/
make
make install
```
