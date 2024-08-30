## Common

Once you have [cloned the source code](https://github.com/pytorch/pytorch/wiki/Fork-Clone-and-Checkout), enter the PyTorch directory in your terminal and run the following: 

```bash
conda install cmake ninja
pip install -r requirements.txt
```

Now proceed to the section for your OS below: [Linux](#on-linux), [MacOS](#on-macos), or [Windows](#on-windows).

## On Linux

```bash
conda install mkl mkl-include

# CUDA only: Add LAPACK support for the GPU if needed
conda install -c pytorch magma-cuda110  # or the magma-cuda* that matches your CUDA version from https://anaconda.org/pytorch/repo

# (optional) If using torch.compile with inductor/triton, install the matching version of triton
# Run from the pytorch directory after cloning
make triton
```

## On MacOS

```bash
# Add this package on intel x86 processor machines only
conda install mkl mkl-include

# Add these packages if torch.distributed is needed
conda install pkg-config libuv
```

## On Windows

```bash
conda install mkl mkl-include

# Add these packages if torch.distributed is needed.
# Distributed package support on Windows is a prototype feature and is subject to changes.
conda install -c conda-forge libuv=1.39
```

----

## Next Steps
* [[Build PyTorch from source|Build-PyTorch]]