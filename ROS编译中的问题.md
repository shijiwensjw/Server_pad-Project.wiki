## 1 没加依赖
> Error：undefined reference to `image_geometry::PinholeCameraModel::rawRoi() const' 

[解决链接](https://answers.ros.org/question/39783/opencv-pinholecameramodel-undefined-reference/) <br>
没有定义某种，或者是程序中忘记定义了，或者是ROS中忘记在CMakeList.txt或package.xml中忘记了加依赖。<br>
比如此问题加入`find_package(image_geometry）`解决<br>