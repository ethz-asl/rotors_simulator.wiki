# Generate your own Worlds

There are several ways to generate your own worlds:
* generate worlds by using [heightmaps](https://github.com/ethz-asl/rotors_simulator/wiki/Generate-large-terrains-for-worlds), or
* you can generate worlds from within Gazebo (using drag and drop of objects or using the building editor), or 
* write directly your own `.world` files.

For RotorS to work with ROS you should add the following line to your `.world` file.
```
**TODO(mfehr)**
```

You can generate octomaps from your worlds as described [here](https://github.com/ethz-asl/rotors_simulator/wiki/Generate-an-octomap-from-your-world). To add custom wind fields you also have to add a world plugin, as described [here](https://github.com/ethz-asl/rotors_simulator/wiki/Adding-a-custom-wind-field-to-your-world).