# Steps

The installation steps are the same as with the regular Astrobee, with these differences:

## Pre-Requirements:

1. Install OpenCV 4.2 in your system. Your system (20.04) already has OpenCV 4.2, however, you need the *opencv-contrib* non-free modules (specifically xfeatures2d), as the astrobee's vision_common and interest_point packages use that library.  

2. Clean up your system from old installations of Alvar and OpenCV3.3.1.


## Installation:

1. Download the branch **opencv4** from this astrobee fork:
   ```
   git clone https://github.com/ana-GT/astrobee.git $ASTROBEE_WS/src
   pushd $ASTROBEE_WS/src
   git checkout opencv4
   git submodule update --init --depth 1 description/media
   popd
   ```
2. Install the ar_track_alvar package (pull request 89):
   ```
   pushd $ASTROBEE_WS/src
   git clone https://github.com/ros-perception/ar_track_alvar
   cd ar_track_alvar
   git fetch origin pull/89/head:noetic_devel_opencv4
   git checkout noetic_devel_opencv4

3. Follow the rest of Astrobee installation steps as usual.


## Extra notes:

Some of the thirdparty packages depend on OpenCV.Most of them are compatible with OpenCV4, with the exception of DLib. I forked the repository (https://github.com/ana-GT/DLib) and added a few changes to make it compatible with OpenCV 4.x (branch v1.1-free-opencv4). This fork is now being used instead of the original one. Ideally, it would be better if the fork is in Marina's or Brian's github accounts, to keep things uniform. 
 