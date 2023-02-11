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
   git fetch origin pull/89/head/noetic_devel_opencv4
   git checkout noetic_devel_opencv4

3. Follow the rest of Astrobee installation steps as usual.


## Extra notes:
