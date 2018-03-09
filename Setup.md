![GPU](https://github.com/rahulaga/image-processing/blob/master/wiki-content/board-gpu.jpg)

First step is to get Python and OpenCV. I have a Nvidia GPU and had to install CUDA Toolkit 8.0 (failed with 9.0).

**Ubuntu 16.04 TLS**
Using `nomodeset` during install from live cd. When loading from disc press any key -> F6 -> F6 select nomodeset.

**CUDA and cuDNN**
Follow [Nvidia guides](http://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html). Verify driver version:

```
$ nvidia-smi 
Sun Nov  1 15:43:45 2017       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 384.90                 Driver Version: 384.90                    |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GeForce GTX 108...  Off  | 00000000:01:00.0  On |                  N/A |
|  0%   48C    P8    16W / 250W |    504MiB / 11165MiB |     30%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0       951      G   /usr/lib/xorg/Xorg                           222MiB |
|    0      1296      G   compiz                                       140MiB |
|    0      2463      G   ...-token=A9D7B008D83BB11B6AD2A52BC3BCDDEA    91MiB |
|    0      8402      G   ...passed-by-fd --v8-snapshot-passed-by-fd    47MiB |
+-----------------------------------------------------------------------------+
```

Verify CUDA
```
$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2016 NVIDIA Corporation
Built on Tue_Jan_10_13:22:03_CST_2017
Cuda compilation tools, release 8.0, V8.0.61
```
Verify cuDNN - follow the mnist sample run in the installation guide.
```
$ ./mnistCUDNN 
cudnnGetVersion() : 7003 , CUDNN_VERSION from cudnn.h : 7003 (7.0.3)
Host compiler version : GCC 5.4.0
There are 1 CUDA capable devices on your machine :
device 0 : sms 28  Capabilities 6.1, SmClock 1670.5 Mhz, MemSize (Mb) 11165, MemClock 5505.0 Mhz, Ecc=0, boardGroupID=0
Using device 0

Testing single precision
Loading image data/one_28x28.pgm
Performing forward propagation ...
Testing cudnnGetConvolutionForwardAlgorithm ...
Fastest algorithm is Algo 1
Testing cudnnFindConvolutionForwardAlgorithm ...
^^^^ CUDNN_STATUS_SUCCESS for Algo 0: 0.137216 time requiring 0 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 1: 0.183296 time requiring 3464 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 2: 0.235296 time requiring 57600 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 5: 0.262144 time requiring 203008 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 4: 0.315392 time requiring 207360 memory
Resulting weights from Softmax:
0.0000000 0.9999399 0.0000000 0.0000000 0.0000561 0.0000000 0.0000012 0.0000017 0.0000010 0.0000000 
Loading image data/three_28x28.pgm
Performing forward propagation ...
Resulting weights from Softmax:
0.0000000 0.0000000 0.0000000 0.9999288 0.0000000 0.0000711 0.0000000 0.0000000 0.0000000 0.0000000 
Loading image data/five_28x28.pgm
Performing forward propagation ...
Resulting weights from Softmax:
0.0000000 0.0000008 0.0000000 0.0000002 0.0000000 0.9999820 0.0000154 0.0000000 0.0000012 0.0000006 

Result of classification: 1 3 5

Test passed!

Testing half precision (math in single precision)
Loading image data/one_28x28.pgm
Performing forward propagation ...
Testing cudnnGetConvolutionForwardAlgorithm ...
Fastest algorithm is Algo 1
Testing cudnnFindConvolutionForwardAlgorithm ...
^^^^ CUDNN_STATUS_SUCCESS for Algo 0: 0.063488 time requiring 0 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 1: 0.082944 time requiring 3464 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 2: 0.129024 time requiring 28800 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 7: 0.166912 time requiring 2057744 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 4: 0.230336 time requiring 207360 memory
Resulting weights from Softmax:
0.0000001 1.0000000 0.0000001 0.0000000 0.0000563 0.0000001 0.0000012 0.0000017 0.0000010 0.0000001 
Loading image data/three_28x28.pgm
Performing forward propagation ...
Resulting weights from Softmax:
0.0000000 0.0000000 0.0000000 1.0000000 0.0000000 0.0000714 0.0000000 0.0000000 0.0000000 0.0000000 
Loading image data/five_28x28.pgm
Performing forward propagation ...
Resulting weights from Softmax:
0.0000000 0.0000008 0.0000000 0.0000002 0.0000000 1.0000000 0.0000154 0.0000000 0.0000012 0.0000006 

Result of classification: 1 3 5

Test passed!
```
**Docker**
Install [Docker CE](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
Install [Nvidia-Docker](https://github.com/NVIDIA/nvidia-docker)

**Compile OpenCV and Python** - follow the [excellent guide from Adrian](https://www.pyimagesearch.com/2016/10/24/ubuntu-16-04-how-to-install-opencv/). I used OpenCV 3.3.0 and Python 3.
 
**Visual Studio for Python**
* https://code.visualstudio.com/docs/languages/python
* Extension: Python - Don Jayamane
* Pick the Theme Open the Color Theme picker with File > Preferences > Color Theme.
* Open a folder which creates your workspace
* Change to use your virtual env (cv) that you would have created following the above guide.
  * In the Command Pallette (F1) type: Python: Select Workspace Interpreter. In a quick pick list select cv  which will update the settings.json file automatically.
