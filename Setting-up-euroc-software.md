## Get the code:

    git clone git@github.com:ethz-asl/euroc_simulator.git
    git clone git@github.com:ethz-asl/mav_comm.git


## Setting up your environment

Add this to your `~/.bashrc`:

    export GAZEBO_MODEL_PATH=~/catkin_ws/src/euroc_simulator/mav_gazebo/models/

## ROS hydro

get IMU plugin

    sudo apt-get install ros-hydro-hector-sensors-gazebo -y

download models:

    cd ~/.gazebo/models
    wget http://gazebosim.org/models/dumpster/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/asphalt_plane/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/house_1/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/house_2/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/house_3/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/fast_food/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/drc_practice_yellow_parking_block/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/drc_practice_ladder/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/mud_box/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/grey_wall/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 
    wget http://gazebosim.org/models/gas_station/model.tar.gz
    tar xvf model.tar.gz 
    rm model.tar.gz 

## ROS indigo

I had to install the following packages (please verify)

    sudo apt-get install ros-indigo-control-toolbox ros-indigo-octomap-ros ros-indigo-octomap-msgs ros-indigo-controller-manager ros-indigo-transmission-interface ros-indigo-joint-limits-interface