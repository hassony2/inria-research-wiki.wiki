# Camera matrix model

Projective camera model:

<a href="https://www.codecogs.com/eqnedit.php?latex=KEH_3&space;=&space;H_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?KEH_3&space;=&space;H_2" title="KEH_3 = H_2" /></a>

Where K is the intrinsic camera matrix (of size 3x3), E is the extrinsic camera matrix ([Rot|trans] of size 3x4)

# Data augmentation

## First attempt

We apply A, an affine transform to the 2D image, hence 

<a href="https://www.codecogs.com/eqnedit.php?latex=H_2`&space;=&space;AH_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?H_2`&space;=&space;AH_2" title="H_2` = AH_2" /></a>