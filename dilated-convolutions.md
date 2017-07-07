# Dilated convolutions

Called "à trous" convolutions in the [DeepLab](1606.00915) semantic segmentation paper, but mostly referred to as dilated convolutions.

The idea is to spread the input images and fill the added pixels with zeros, and then compute a convolution. 

[[https://github.com/hassony2/inria/blob/master/wiki-images/padding_strides_transposed.gif|alt=dilated]]