## TLDR;
Initializing the focal length is hard

## Problem background
We need to initialize all the parameters in the camera calibration optimization. If you read through the code base you will often see the concept of a "linear" initialization and then a "nonlinear" refinement of the initialized parameters. The idea being that the linear initialization step gets you close to the real value by taking advantage of some simplifying assumptions. Once we are close to the optimal solution we can remove the assumptions and use a nonlinear solver to refine the initialized parameters to the "correct" solution. 

<figure>
    <figcaption>Fig. 1 - A linear method gets us a solution close to the optimal solution by making simplifying assumptions. A nonlinear method can then be used to refine this initial solution to get an optimal solution.</figcaption>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/linear_nonlinear_optimization.svg" alt="The linear-nonlinear initialize-refine process." />
</figure>

## Intrinsic Initialization
Initializing the camera intrinsic actually just boils down to estimating the focal length. All other parts of the intrinsic calibration is just set to a heuristic known value (ex. cx=width/2). In the following description instead of referring to the focal length directly we will actually refer to "gamma" which is what we call the output of the intrinsic initialization algorithms. We do not call it focal length directly because the gamma value can be scaled before actually being assigned to the intrinsic focal length. For example the double sphere model's intrinsic initialization scales the gamma value by halving it. 

We use two gamma initialization algorithms,
1. Parabola line
1. Vanishing point

For details on each please look at the source code. There we link to some source material and have programmed the implementations in an interpretable manner (at least I think so :cowboy_hat_face:).

But the basic process is that we take some geometric constraints from the known target and correspondent pixels to estimate gamma. We can estimate roughly one gamma for each row/col pair in a target. Considering that we have hundreds of extracted targets with dozens of row/col pairs the number of gammas can be quite large and we will need a way to pick the "right" one. The one which lets us start the nonlinear refinement in the "right" local optimum. 

The intrinsic initialization is especially important because not only does it initialize the intrinsic parameters themselves, it is also the intrinsic calibration which will be used by the pnp/dlt algorithm to initialize the poses. Therefore getting it right is critical.

### Robust intrinsic initialization
How do we pick the "correct" gamma from the hundreds or thousands of gammas output by our target based initialization methods (i.e. parabola line or vanishing point)? 

It seems like it would be a good idea to take each gamma generated from a frame, initialize the intrinsics for the selected camera model and calculate the reprojection error for that frame. After doing that for all frames and for all gammas we select the gamma that had the lowest reprojection error. Good idea and you are on the right track. If all the gammas are close to the true value of gamma (and therefore the focal length) this can work. 

Looking at figure #2 we see this for an example dataset (the checked in TUM test data) for the double sphere camera model that uses the parabola line gamma initialization method. If you look closely you see that all the lowest cost solutions on a single frame reprojection error residual basis are clustered around the correct value of about 325 pixels. You will just need to take my word for it that it is the correct value, but trust me I did my homework. 

<figure>
    <figcaption>Fig. 2 - The gamma initialization strategy for the double sphere camera model. The gammas are correctly initialized around the true gamma value without many outliers resulting in a successful intrinsic initializaition.</figcaption>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/double_sphere_default.png" />
</figure>

Looking at figure #3 we see the same dataset but processed with the pinhole radtan4 camera model which uses vanishing point gamma initialization method. Here we see a big and pretty classic computer vision problem. That is the fact that for a single frame focal length and depth are indistinguishable. The result is that the lowest residual reprojection errors (see red circles) are actually all large gamma outliers very far away from the target (see the z-axis plot - top right). 

These gammas are not actually the correct values and will not allow for a successful full system calibration optimization. So what do we do? We could be naive and just say let's average them, or take the median, or just screw the entire automatic initialization process and use the image height/width or user input. Luckily however we have a principled way to defeat the focal length-depth problem... 

<figure>
    <figcaption>Fig. 3 - The gamma initialization strategy for the pinhole radtan4 camera model. The gammas are incorrectly initialized around the true gamma value (due to focal length-depth ambiguity) with many outliers resulting in a failed intrinsic initialization.</figcaption>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/radtan_default.png" alt="Alt." />
</figure>

The principled way to deal with the problem outlined above is to use multiple frames. This constrains the problem to prevent the optimization simply "running away into the distance" to lower the reprojection error. The effect of using ten randomly sampled and optimized frames using the intrinsic initialization from a single frame's gamma is shown in figure #4 using the same pinhole radtan4 model shown in figure #3. Here the ten lowest error gammas (red circles) are concentrated around the correct value of gamma for this dataset at 320 pixels.

<figure>
    <figcaption>Fig. 4 - The robust gamma initialization strategy for the pinhole radtan4 camera model. Multiple frames are used to select the optimal gamma resulting in a successful intrinsic initialization.</figcaption>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/radtan_robust.png" alt="Alt." />
</figure>

