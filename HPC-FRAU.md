1. Error:
ImportError: /lib64/libstdc++.so.6: version `GLIBCXX_3.4.29' not found
Fix:
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH
export PYTHONNOUSERSITE=1

