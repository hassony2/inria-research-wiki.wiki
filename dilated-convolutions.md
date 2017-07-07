# Dilated convolutions

Called "à trous" convolutions in the [DeepLab](1606.00915) semantic segmentation paper, but mostly referred to as dilated convolutions.

The idea is to spread the input images and fill the added pixels with zeros, and then compute a convolution. 

[[https://github.com/vdumoulin/conv_arithmetic/blob/master/gif/dilation.gif|alt=dilatationconv]]

[[https://raw.githubusercontent.com/hassony2/inria/master/wiki-images/dilated-convolution.png|alt=dilate input]]

# À trous convolution

[[https://raw.githubusercontent.com/vdumoulin/conv_arithmetic/master/gif/padding_strides_transposed.gif|alt=strides]]