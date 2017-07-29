# Mac and PSU ACI (Linux)

```
module load python/2.7
pip install --user theano
```

---

# Windows

Requirement to install the theano (Python 2.7)

1. Install both theano and pygpu using conda: (in the command prompt)
```
conda install theano pygpu
```
See installation instructions ([Mac OS](http://deeplearning.net/software/theano/install_macos.html#), [Windows](http://deeplearning.net/software/theano/install_windows.html)) if needed.

2. Replace line 17 of `BldgExtr.py` with
```
from theano.tensor.signal import pool
```

3. Replace line 193 of `BldgExtr.py` with
```
        pooled_out = pool.pool_2d(
```

4. Make sure that both `parafile` and an input image are in the working directory.

5. To test the code, use the following command: (under file > Open windows powershell> type the follow code in
```
python BldgExtr.py -f <input filename> -o <output filename>
```
For instance,
```
python BldgExtr.py -f testImg1.png -o out.png
```