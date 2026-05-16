# TLDR;

Kalibr used a custom checked-in unmaintained version of the april tag detector. I decided to use the official april tag repository which has a clean API and is actively maintained.

# Introduction

At first glance you might think that checkerboard and aprilboard targets share little in common. The reality is the complete opposite. Of course important differences but at the end of the day the raw extractions from both target types are fed into [cv::cornerSubPix()](https://docs.opencv.org/4.x/dd/d1a/group__imgproc__feature.html#ga354e0d7c86d0d9da75de9b9701a9a87e) for refinement. 

The idea is well summarized in the introduction of the article [Detection of ChArUco Boards](https://docs.opencv.org/4.x/df/d4a/tutorial_charuco_detection.html). Although ChArUco boards are not yet supported by Reprojection (16.5.26) the principle is the same. 

<figure>
    <figcaption>Fig. 1 - Checkerboard and aprilgrid target detectors all detect corner points (green dots) that are then refined by the cv::cornerSubPix() function.</figcaption>
    <img src="https://github.com/reprojection-calibration/reprojection/blob/commit-cleanup/media/target_design_comparison.png"/>
</figure>

# The original Aprilgrid 

One of the many standards which Kalibr established was the use of the Aprilgrid. While it is not quantitatively different from a ChArUco board it gained prominence because it Kalibr supported it by default. The fact that the maintainers of Kalibr never had to update the Aprilgrid extraction in the last 12 years clearly demonstrates that it was an amazing piece of code. 

For the purposes of this project however, where I focused a lot on maintainability and "good" engineering practices, I did not just want to copy and paste the detection code when I knew there was a official  maintained [official implementation](https://github.com/AprilRobotics/apriltag) of april tag detection. 

However the most critical part was actually the fact that the AprilTag3 implementation supports a wider variety of layouts which enabled me to implement a Kalibr like board design without having to do any custom detector implementation.

# The Aprilgrid3

This [GitHub issue](https://github.com/AprilRobotics/apriltag/issues/141) and answer from Max Krogius that gave me the inspiration to design the Aprilgrid3:

> ...What the more modern detector looks for is a contiguous white region that neighbors/encloses/is enclosed by, a contiguous black region. Those extra squares are splitting the white border into multiple disconnected elements, so the tag detection will fail at a pretty fundamental level.

> AprilTag 3 has a solution for this problem, which I haven't seen anyone use yet. We now allow tag families which have the black border on the outside, and the white border on the inside...

In short, the version of AprilTag used when Kalibr was written required a continuous black->white border transition (as viewed from tag center). That meant that the Kalibr crew had to do some magic and build their own implementation. The new version of AprilTag, AprilTag3 still requires a continuous black-white border transition, but does not require that it be (1) on the outside or (2) black->white or what->black. 

# Related GitHub issues

Here is a compilation of all the relevant GitHub issues I could find. If someone wants to write a history of the Aprilboard one day, or just understand it better, you should start here. If there is anyone who has more context or understanding of the history and who deserves credit for what please open an issue!

Note that [basalt](https://gitlab.com/VladyslavUsenko/basalt) also supports the Aprilgrid as designed by Kalibr but I could not find any relevant issues on their GitLab.

## From Apriltag

* [detect tags with encroaching black squares](https://github.com/AprilRobotics/apriltag/issues/141)
* [Poor tag detecion when tags are rotated.](https://github.com/AprilRobotics/apriltag/issues/370)
* [Can't set black_border ?](https://github.com/AprilRobotics/apriltag/issues/45)
* [No quad detection after seemingly good cluster detection](https://github.com/AprilRobotics/apriltag/issues/190)

## From Kalibr

* [how to set the border 1 bit for apriltag 3 detection](https://github.com/ethz-asl/kalibr/issues/639)
* [How does Kalibr detect apriltags on fisheye images?](https://github.com/ethz-asl/kalibr/issues/258)






