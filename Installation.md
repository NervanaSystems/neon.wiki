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
5. Switch to a tagged release (optional): `git checkout v0.7.1`
6. Setup virtualenv (instructions can be found below)
7. Activate your virtualenv: `. .venv/bin/activate`
8. Run either `make install` (or `make develop` if you plan on making source code changes
   and don't want to reinstall neon each time).  This will take a few minutes the first
   time as dependencies are installed.
   * if you want to run tests, or build docs, etc. you'll need to add `-e DEV=1` to your `make` call
   * if you want to run in parallel, you'll need to add `-e DIST=1` to your `make` call
   * if you want to run via the GPU, you'd typically add `-e GPU=1` to your `make` call.  However our cuda-convnet2   
     fork currently makes some assumptions so can only be installed once (system-wide).  If you want to run GPU 
     examples, after the `make` command completes, run: 
     `ln -s /usr/local/lib/python2.7/dist-packages/cudanet .venv/lib/python2.7/site-packages/` from the top-level
     neon directory.
9. Run an example
   * `neon examples/convnet/mnist-small.yaml`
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
