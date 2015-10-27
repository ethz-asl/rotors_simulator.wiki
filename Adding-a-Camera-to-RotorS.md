# Adding a Camera to RotorS

## Camera Coordinate Frames
_link -> Camera body frame defined w.r.t parent  
_optical_link -> Camera optical frame rpy="${-pi/2} 0 ${-pi/2}" w.r.t _link.

## Camera Macro

Calibration files usually use the transformation between IMU and the _optical_link. Use a static tf publisher to get to know this transformation.