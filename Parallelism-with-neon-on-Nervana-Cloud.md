Currently, neon supports several flavors of data parallelism on the Nervana Cloud. These include:

* multi-GPU within node, synchronous, peer to peer (p2p-sync)
* multi-GPU across nodes, synchronous, peer to peer (p2p-sync)
* multi-GPU across nodes, synchronous, parameter server based (ps-sync)
* multi-GPU across nodes, asynchronous, parameter server based (ps-async)

In addition, Nervana's custom hardware will have much better support for model parallelism compared to GPUs thanks to higher speed interconnects between chips.

## Relevant Literature
* J. Dean, [Large Scale Distributed Deep Networks](http://papers.nips.cc/paper/4687-large-scale-distributed-deep-networks.pdf) (ps-sync and ps-async)
* N. Strom, [Scalable Distributed DNN Using Commodity GPUs](https://drive.google.com/file/d/0B6dKRGPLFSd0UGNOYkNaSC1UZTA/view?pli=1) (p2p-sync ?)
* M. Feng, [Distributed Deep Learning for Answer Selection](http://nlp.hivefire.com/articles/share/51969/) (all)
* F. Niu, [Hogwild! A Lock-Free approach to parallelizing SGD](https://www.eecs.berkeley.edu/~brecht/papers/hogwildTR.pdf) (ps-async)
* C. De Sa, [Taming the Wild: Unified Analysis of Hogwild!-Style algorithms](http://arxiv.org/pdf/1506.06438v2.pdf) (ps-async)
* S. Zhang, [Deep Learning with Elastic Averaging SGD](http://arxiv.org/abs/1412.6651) (ps-sync and ps-async)
* O. Yadan, [Multi-GPU Training of Convnets](http://arxiv.org/abs/1312.5853) (p2p-sync)
* S. Gupta, [Model Accuracy and Runtime Tradeoff in Distributed Deep Learning](http://arxiv.org/pdf/1509.04210.pdf) (ps-sync and ps-async)