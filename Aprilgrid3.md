# TLDR;

Kalibr used a custom checked-in unmaintained version of the april tag detector. I decided to use the official april tag repository which has a clean API and is actively maintained.

# Introduction

At first glance you might think that checkerboard and aprilboard targets share little in common. The reality is the complete opposite. Of course important differences but at the end of the day the raw extractions from both target types are fed into [cv::cornerSubPix()](https://docs.opencv.org/4.x/dd/d1a/group__imgproc__feature.html#ga354e0d7c86d0d9da75de9b9701a9a87e) for refinement. 

<figure>
    <figcaption>Fig. 1 - Checkerboard and aprilgrid target detectors all detect corner points (green dots) that are then refined by the `cv::cornerSubPix()` functio .</figcaption>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/commit-cleanup/media/target_design_comparison.png"/>
</figure>

