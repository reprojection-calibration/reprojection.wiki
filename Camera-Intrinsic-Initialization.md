## TLDR;
Initializing the focal length is hard

## Problem background
We need to initialize all the parameters in the camera calibration optimization. If you read through the code base you will often see the concept of a "linear" initialization and then a "nonlinear" refinement of the initialized parameters. The idea being that the linear initialization step gets you close to the real value by taking advantage of some simplifying assumptions. Once we are close to the optimal solution we can remove the assumptions and use a nonlinear solver to refine the initialized parameters to the "correct" solution. 

<figure>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/linear_nonlinear_optimization.svg" alt="The linear-nonlinear initialize-refine process." />
    <figcaption>Fig. 1 - A linear method gets us a solution close to the optimal solution by making simplifying assumptions. A nonlinear method can then be used to refine this initial solution to get an optimal solution.</figcaption>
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

It seems like it would be a good idea to take each gamma generated from a frame, initialize the intrinsics for the selected camera model and calculate the reprojection error for that frame. After doing that for all frames and for all gammas we select the gamma that had the lowest reprojection error. Good idea and you are on the right track.

If all the gammas are close to the true value of gamma (and therefore the focal length) this can work. Looking at figure #2 we see this for an example dataset (the checked in TUM test data) for the double sphere camera model that uses the parabola line gamma initialization method. 

<figure>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/double_sphere_default.png" alt="Alt." />
    <figcaption>Fig. 2 - Caption.</figcaption>
</figure>

<figure>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/radtan_default.png" alt="Alt." />
    <figcaption>Caption.</figcaption>
</figure>

<figure>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/radtan_robust.png" alt="Alt." />
    <figcaption>Caption.</figcaption>
</figure>

