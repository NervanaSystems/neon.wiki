
## Getting started with neon on demo.nervanasys.com

After you have received login information to access demo.nervanasys.com, please
execute the following to login and train your first model (email demo@nervanasys.com for access if you don't have an account).

1. log into the demo box: `ssh your_username@demo.nervanasys.com`
2. Train your first 3 layer multi-layer perceptron model on the MNIST digit
   dataset: `neon neon_examples/mlp/mnist-small.yaml`

There are lots of other examples under the `neon_examples` directory on the demo box 
(mirrors what comes distributed with neon in the `examples` directory_.  The YAML
format is plain-text and can be edited to change various aspects of the model.
See the `ANNOTATED_EXAMPLE.yaml` for some of the definitions and choices
possible.

Additional documentation is also available from the
[online docs](http://framework.nervanasys.com/docs/latest) <br>
Username: nfuser <br>
Passwd: deepnf

If you'd prefer to have your own installation (to add new models, datasets, and so forth), check out the [[Installation|Installation]] page.

