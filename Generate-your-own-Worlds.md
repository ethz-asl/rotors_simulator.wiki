## How to generate your own worlds

There are several ways to generate your own worlds:
* generate worlds by using [heightmaps](https://github.com/ethz-asl/rotors_simulator/wiki/Generate-large-terrains-for-worlds), or
* you can generate worlds from within Gazebo (using drag and drop of objects or using the building editor), or 
* write directly your own `.world` files.

For RotorS to work with ROS in your own world you should add the following line to your `.world` file:
```XML
<plugin name="ros_interface_plugin" filename="librotors_gazebo_ros_interface_plugin.so"/>
```
It should be placed somewhere within the `<world>` tags:
```XML
<?xml version="1.0" ?>
<sdf version="1.5">
  <world name="default">
    <plugin name="ros_interface_plugin" filename="librotors_gazebo_ros_interface_plugin.so"/>
    ...
  ...
  </world>
</sdf>
```
You can generate octomaps from your worlds as described [here](https://github.com/ethz-asl/rotors_simulator/wiki/Generate-an-octomap-from-your-world). To add custom wind fields you also have to add a world plugin, as described [here](https://github.com/ethz-asl/rotors_simulator/wiki/Adding-a-custom-wind-field-to-your-world).