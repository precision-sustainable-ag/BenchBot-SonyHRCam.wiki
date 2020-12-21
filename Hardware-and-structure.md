### Design description

The prototype consists of four main components, the structure per se, a laptop, a camera and a telescopic attachment that we use to mount the camera.

#### The structure
The main structure (Figure 1) was acquired from Vention (https://vention.io/), a Canadian company which offers low cost and high quality components to develop customable automated equipment. 
The structure consists manly of an aluminum frame, a ball screw actuator, a stepper motor, a controller, proximity sensors and a rotary encoder. All the fasteners and bolts needed for the assembly are provided by the company as well.
The controller (Figure 2) has an integrated Linux single-board computer and IP connectivity and can be managed through an easy to use user interface or through the open source SDK (Would you say API, library, SDK?) which allows the user to customize the automation and integrate it with other APIs if needed.
In our case we integrated the controller's API with the camera's API to automate the image acquisition process (the script can be found in this repository in the **software** folder as *running_code.py*).

#### The camera
For the purpose of this research we used the Intel RealSense D435i (la nuestra es la i, no?) camera (tech specs datasheet: https://www.intelrealsense.com/wp-content/uploads/2020/06/Intel-RealSense-D400-Series-Datasheet-June-2020.pdf). This camera is equipped with an rgb sensor, and infrared projector, left and right imagers and a vision processor board (Figure 3). 

![](Images/intel_d435i.png)

![](Images/intel_d435i.png)

<p>

<img src="Images/intel_d435i.png" height="10">

</p>

The Intel RealSense vision processor D4 uses the left and right imagers and IR sensor data to calculate the depth value for each pixel and generate a depth frame. 
The camera can be controlled from the Intel RealSense Viewer which comes with several tools and allows the user to visualize the camera output in real time, record rgb and depth videos, turn on and off any of the sensors, change resolutions, etc. 
The other option is to use the Intel RealSense SDK 2.0. This open source library gives the user more control over the camera functionalities and allows the integration with other APIs. 

#### The telescopic attachment