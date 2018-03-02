# realsense 
[realsense ros 网站](http://wiki.ros.org/RealSense)　　

1. librealsense编译安装：　cmake编译安装，并`sudo make install` (可使用example中的程序检测，编译后在`../build/example`目录下)　　　　　　　

２. 直接安装：`sudo apt-get install 'ros-*-realsense-camera'`　　

_注意：最好要求内核为4.12以上_　　　
　　　
**获得点云图像topic使用`roslaunch realsense_camera sr300_nodelet_rgbd.launch`**　　　

**不是使用`sr300_nodelet_default.launch`**