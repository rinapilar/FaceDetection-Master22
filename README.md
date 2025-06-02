#####
###
@@@@# FaceDetect
1111
2222
3333
4444
5555


ttttThis is a module for face detection with convolutional neural networks (CNNs). It uses a small CNN as a binary classifier to distinguish between faces and non-faces. A simple sliding window (with multiple windows of varying size) is used to locaize the faces in the image.

**Requirements**
    
    1. TensorFlow
    2. OpenCV for Python

________**Network topology**

The network consists of 3 convolution layers

    Input: 32x32 black and white image
    1. Layer 1: 5x5 convolutions
                4 feature maps
    2. Layer 2: 3x3 convolutions
                16 feature maps
    3. Layer 3: 3x3 feature maps
                32 feature maps
    Layer 3 outputs 32 4x4 feature maps
    4. Layer 4: Fully connected layer
                600 units
    5. Layer 5: Softmax layer
                2 units

