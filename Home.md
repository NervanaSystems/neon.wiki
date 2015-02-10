
## Getting started with neon on demo.nervanasys.com

After you have received instructions to ssh to demo.nervanasys.com, please follow the instructions below to install neon and get started.

1. Create ssh keys: ssh-keygen -t rsa
2. Add ssh key .ssh/id_rsa.pub to github account
3. git clone git@github.com:NervanaSystems/neon.git
4. cd neon
5. Switch to release (optional): git checkout v0.7.0 
6. Setup and activate python virtualenv (optional, but recommended, instructions below)
7. make install
8. if you want to run GPU examples:
   * set PYTHONPATH=./:/Users/nerv/cuda-convnet2
   * export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/Users/nerv/cuda-convnet2/cudanet
9. Run an example
   * bin/neon examples/convnet/mnist-small.yaml
   * More details in the neon README, and [online docs](http://framework.nervanasys.com/docs/latest)

### Setting up virtualenv

1. cd neon
2. mkdir .venv
3. virtualenv .venv
4. to activate: . .venv/bin/activate
5. The above changes your python and pip executables to point inside the .venv directory.  Any packages installed will be in there and you can use python, pip as normal.  You’ll also see your prompt changes to (.venv) to indicate this.     
6. When finished using python venv, type: deactivate


