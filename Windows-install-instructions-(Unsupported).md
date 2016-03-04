1. Install cygwin-32
2. Install libraries:
    - git (installs python)
    - emacs
    - gcc-core, gcc-g++
    - make
    - hdf5, libhdf5, libhdf5-devel
    - libopencv2.4, libopencv-devel
    - python-h5py
    - python-numpy
    - python-six
3.  `easy_install pip`
4. `git clone https://github.com/nervanasystems/neon`
5. `cd neon`
6. `pip install -r requirements.txt`  (will install a bunch of modules, including Cython hopefully).
7. create `Makefile.Windows7` with a small change, remove IMAGESET_DECODER dep:
  ```
  $ diff Makefile Makefile.Windows7
  153c153
  < sysinstall: sysdeps kernels $(IMAGESET_DECODER) neon_install
  ---
  > sysinstall: sysdeps kernels neon_install
  ```
8. `make -f Makefile.Windows7 sysinstall`
9. Try example:
  ```
  cd examples
  python mnist_mlp.py
  ```
