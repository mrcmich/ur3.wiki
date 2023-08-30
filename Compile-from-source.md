# Setting up ROS workspace
Move to the src folder of your catkin workspace and clone this repository:  

    git clone https://github.com/mrcmich/ur3 ros_ur3

# Installing dependencies
Move up to the root folder of your catkin workspace and then install all dependencies:

     rosinstall src /opt/ros/noetic src/ros_ur3/dependencies.rosinstall
     sudo apt-get update
     rosdep fix-permissions
     rosdep update
     rosdep install --from-paths src --ignore-src --rosdistro=noetic -y

# Building workspace
Build the workspace by executing command catkin_make.

# Additional python dependencies
Optionally, install [cambel](https://github.com/cambel)'s ur_ikfast library:

    git clone https://github.com/cambel/ur_ikfast.git
    cd ur_ikfast
    pip install -e .
