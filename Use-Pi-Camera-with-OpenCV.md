**ONLY WORKS ON RASPBERRY PI OS**

A few configurations need to be done before interacting with Pi Camera using opencv-python solely.
Edit file `/boot/config.txt`, make sure following lines are correctly set
```txt
# This enables the extended features such as the camera.
start_x=1

# This needs to be at least 128M for the camera processing, if it's bigger you can just leave it as is.
gpu_mem=128

# You need to comment/remove the existing camera_auto_detect line since this causes issues with OpenCV/V4L2 capture.
#camera_auto_detect=1
```