# Setting up ROS workspace
Move to the root folder of your catkin workspace and clone this repository:  
    
    cd src
    git clone https://github.com/mrcmich/ur3 ros_ur3

# Installing dependencies

     cd ..
     rosinstall src /opt/ros/noetic src/ros_ur3/dependencies.rosinstall
     sudo apt-get update
     rosdep fix-permissions
     rosdep update
     rosdep install --from-paths src --ignore-src --rosdistro=noetic -y

# Building workspace
Build the workspace:

    catkin_make

# Additional python dependencies
Optionally, install [cambel](https://github.com/cambel)'s ur_ikfast library:

    cd src
    git clone https://github.com/cambel/ur_ikfast.git
    cd ur_ikfast
    pip install -e .
