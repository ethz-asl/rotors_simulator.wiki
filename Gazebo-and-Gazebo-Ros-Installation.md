# Gazebo
The instructions for the installation of Gazebo can be found here:

http://gazebosim.org/wiki/2.0/install


# Gazebo-Ros
For now, the Gazebo-Ros support for Gazebo version >2.0 is only supported if you compile the gazebo-ros packages.

You can either compile `ros-desktop-full` see
http://wiki.ros.org/hydro/Installation/Source

or then only the `gazebo-ros-pkgs` as described here:

http://gazebosim.org/wiki/Install/Gazebo_and_ROS


# Check if installation succeeded

In the first terminal start the roscore:

    roscore

Second terminal launch both gazebo server and client with:

    rosrun gazebo_ros gazebo

You should see the graphical interface pop-up after a while.

In a third terminal you can check if gazebo is publishing any ROS related topics:

    rostopic list

You should see something like this:

    user@machine: rostopic list
    /clock
    /gazebo/link_states
    /gazebo/model_states
    /gazebo/parameter_descriptions
    /gazebo/parameter_updates
    /gazebo/set_link_state
    /gazebo/set_model_state
    /rosout
    /rosout_agg