1. Error:
ImportError: /lib64/libstdc++.so.6: version `GLIBCXX_3.4.29' not found
Fix:
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH
export PYTHONNOUSERSITE=1

error: OSError: libcudart.so.11.0: cannot open shared object file: No such file or directory:
Dung phien ban cpu cua toch de cai torch_sparse... (hinh nhu chi can commandline cuoi cung)
PyTorch version: 2.1.0+cu121
CUDA version (compiled): 12.1
cuDNN version: 8902

https://github.com/Lotfollahi-lab/nichecompass-reproducibility/tree/main
conda install cudatoolkit
conda install cudnn
pip install nichecompass[all]==0.2.0
pip install torch-geometric
pip install torch_sparse torch_scatter torch_cluster torch_spline_conv   -f https://data.pyg.org/whl/torch-2.1.0+cpu.html



