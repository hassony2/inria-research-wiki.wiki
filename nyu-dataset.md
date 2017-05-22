## NYU dataset 2014

##### [\[nyu-dataset\]](nyu-dataset) Real-Time Continuous Pose Recovery of Human Hands Using Convolutional Networks [\[PDF\]](http://cims.nyu.edu/~tompson/others/TOG_2014_paper_PREPRINT.pdf)    [\[project page\]](http://cims.nyu.edu/~tompson/NYU_Hand_Pose_Dataset.htm)    [\[dataset\]](http://cims.nyu.edu/~tompson/NYU_Hand_Pose_Dataset.htm#download)    [\[notes\]](nyu-dataset)

_Jonathan Tompson, Murphy Stein, Yann Lecun, Ken Perlin_

_read 22/05/2017_

# Dataset

42 DOF

Ground truth labels :

- start with approximate pose, render depth from 3D boned mesh model
- compare with real depth
- particle swarm optimization with partial randomization to find best fit to objective function
- when converged, further optimize with Nelder Mead optimization
- three sensors to fit the LBS (Linear Blended Skin) model