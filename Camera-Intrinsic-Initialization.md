## TLDR;
Initializing the focal length is hard

## Problem background
We need to initialize all the parameters in the camera calibration optimization. If you read through the code base you will often see the concept of a "linear" initialization and then a "nonlinear" refinement of the initialized parameters. The idea being that the linear initialization step gets you close to the real value by taking advantage of some simplifying assumptions. Once we are close to the optimal solution we can remove the assumptions and use a nonlinear solver to refine the initialized parameters to the "correct" solution. 

<figure>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/linear_nonlinear_optimization.svg" alt="The linear-nonlinear initialize-refine process." />
    <figcaption>A linear method gets us a solution close to the optimal solution by making simplifying assumptions. A nonlinear method can then be used to refine this initial solution to get an optimal solution.</figcaption>
</figure>

<figure>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/double_sphere_default.png" alt="Alt." />
    <figcaption>Caption.</figcaption>
</figure>

<figure>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/radtan_default.png" alt="Alt." />
    <figcaption>Caption.</figcaption>
</figure>

<figure>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/add/mediawiki/media/radtan_robust.png" alt="Alt." />
    <figcaption>Caption.</figcaption>
</figure>

