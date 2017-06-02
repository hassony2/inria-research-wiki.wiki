Body Papers
===========

# 2017

## CVPR

##### [\[arxiv 1701.02468\]](https://arxiv.org/abs/1701.02468) Unite the People: Closing the Loop Between 3D and 2D Human Representations arXiv:1701.02468v2 [\[PDF\]](https://arxiv.org/pdf/1701.02468.pdf) [\[project page\]](http://files.is.tuebingen.mpg.de/classner/up/)   \[code to be published\]

_Christoph Lassner, Javier Romero, Martin Kiefel, Federica Bogo, Michael J. Black, 
Peter V. Gehler_

# Objective

Scalable method to produce 3D body model fits for 2D images

Improve body pose and shape optimization

# Synthesis

Optimization takes into account term that makes body silohouettes match in 2D and 3D. (optimizes distance between estimated silhouette from 3d model and original image)

## Pipeline

Mechanical turk segmentation annotation (foreground and 6 body parts).

Use SMPLify matching with additional term that takes into account silhouette matching

Minimizes sum of absolute distance from point on one of the silhouettes to closest point on the other silhouette. The final distance is biderectionnal with the distance from projected model to silhouette using L1 distance (because of noise) while the other computes L2 distance. (Additional term to previous SMPLify terms)

Use human annotators to jusge quality of the optimization's proposition (binary accept or reject)

==> Creates dataset **UPI-3D** of 5.569 training images and 1.203 testing images

Segmentation dataset is obtained by projecting 3D segmentation made on 3D model to original images

Training is performed using a ResNet101 network with loss pixel-wise cross entropy

## Direct 3D pose and shape prediction

Based on 92 landmarks, estimates directly 3D pose (from 2D to 3D)

2 separately trained random forests : one that predicts rotation vectors for the joints and the other the depth 

# Definitions

silhouette : all pixels belonging to body projection

## 2016


##### [\[arxiv 1605.05180\]](https://arxiv.org/abs/1605.05180) Structured Prediction of 3D Human Pose with Deep Neural Networks [\[PDF\]](https://arxiv.org/pdf/1605.05180.pdf) 

_Bugra Tekin, Isinsu Katircioglu, Mathieu Salzmann, Vincent Lepetit, Pascal Fua_

# Synthesis 

Train an overcomplete encoder-decoder network and then use other CNN to predict the encoded vector, then decode.

The prediction + decoding structure is finetuned for pose estimation.

## Autoencoder

Trained on a denoising task

# Results

State of the art on Human3.6m