## Local installation of neon on demo.nervanasys.com

After you have received login information to access demo.nervanasys.com, please
follow the instructions below to install your own local copy of neon.

Note that the following is optional.  If you just want to quickly get started
running experiments on existing models and datasets see the [[Quickstart|Home]]
page.

1. Create ssh keys: `ssh-keygen -t rsa`
2. Add ssh key `~/.ssh/id_rsa.pub` to your github account
3. `git clone git@github.com:NervanaSystems/neon.git`
4. `cd neon`
5. Switch to a tagged release (optional): `git checkout v0.7.0`
6. Setup and activate python virtualenv (highly recommended on shared systems
   like the demo box, instructions can be found below)
7. `make install`
8. if you want to run GPU examples:
   * `export PYTHONPATH=./:/Users/nerv/cuda-convnet2`
   * `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/Users/nerv/cuda-convnet2/cudanet`
9. Run an example
   * `bin/neon examples/convnet/mnist-small.yaml`
   * More details in the neon `README.md`, and [online docs](http://framework.nervanasys.com/docs/latest)


### Setting up virtualenv

1. `cd neon`
2. `virtualenv .venv`  # on python3: pyvenv .venv
3. to activate: `. .venv/bin/activate`
4. The above changes your python and pip executables to point inside the
   `.venv` directory.  Any packages installed will be in there and you can use
   `python`, `pip` as normal.  You’ll also see that your prompt changes to
   `(.venv)` to indicate this.
5. When finished using python virtualenv, type: `deactivate`
