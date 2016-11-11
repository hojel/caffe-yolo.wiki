## Installation

* [Nvidia GPU](https://yangcha.github.io/GTX-1080/)

## LeNet

> [Tutorial](http://caffe.berkeleyvision.org/gathered/examples/mnist.html)

#### Dataset Preparation

```Shell
cd $CAFFE_ROOT
./data/mnist/get_mnist.sh
./examples/mnist/create_mnist.sh
```

output: `./examples/mnist/mnist_[train|test]_lmdb`

#### Training

```Shell
./examples/mnist/train_lenet.sh
```

output: `./examples/mnist/lenet_iter_*.[caffemodel|solverstate]`

#### Test

```Shell
./build/tools/caffe test -model ./examples/mnist/lenet_train_test.prototxt -weights ./examples/mnist/lenet_iter_10000.caffemodel
```

## CaffeNet

> [Tutorial](http://caffe.berkeleyvision.org/gathered/examples/imagenet.html)

> [Classification](https://github.com/BVLC/caffe/blob/master/examples/00-classification.ipynb)

#### Run with Pre-trained Model

```Shell
cd $CAFFE_ROOT
./scripts/download_model_binary.py ./models/bvlc_reference_caffenet
./data/ilsvrc12/get_ilsvrc_aux.sh
# make pycaffe
python python/classify.py --model_def ./models/bvlc_reference_caffenet/deploy.prototxt --pretrained_model ./models/bvlc_reference_caffenet/bvlc_reference_caffenet.caffemodel --print_results ./examples/images/cat.jpg foo
```

#### Dataset Preparation

```Shell
# ./data/ilsvrc12/get_ilsvrc_aux.sh
./examples/imagenet/make_imagenet_mean.sh
```

output: `./data/ilsvrc12/imagenet_mean.binaryproto`

#### Training

```Shell
./build/tools/caffe train --solver=models/bvlc_reference_caffenet/solver.prototxt
```

#### Test

```Shell
./build/tools/caffe test -model ./models/bvlc_reference_caffenet/train_val.prototxt -weights ./models/bvlc_reference_caffenet/bvlc_reference_caffenet.caffemodel
```

## Own Data Set

> http://www.image-net.org

> http://host.robots.ox.ac.uk:8080/pascal/VOC/

> https://www.cityscapes-dataset.com

> https://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/object-recognition-and-scene-understanding/monocular-scene-understanding-from-moving-platforms/
