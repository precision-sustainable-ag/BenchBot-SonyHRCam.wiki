### Design description

The prototype consists of four main components, the structure per se, a laptop, a camera and a telescopic attachment that we use to mount the camera.

#### The structure
The main structure (Figure 1) was acquired from Vention (https://vention.io/), a Canadian company which offers low cost and high quality components to develop customable automated equipment. 
The structure consists manly of an aluminum frame, a ball screw actuator, a stepper motor, a controller, proximity sensors and a rotary encoder. All the fasteners and bolts needed for the assembly are provided by the company as well.
The controller (Figure 2) has an integrated Linux single-board computer and IP connectivity and can be managed through an easy to use user interface or through the open source SDK (Would you say API, library, SDK?) which allows the user to customize the automation and integrate it with other APIs if needed.
In our case we integrated the controller's API with the camera's API to automate the image acquisition process (the script can be found in this repository in the **software** folder as *running_code.py*).

![](https://lh4.googleusercontent.com/JZ53LfRkAU1_aVDWCOarq-r1bM9DKnWBmDWIJbCfs7PFn2ZB6KUxG2feGATFxga5OfLDOGVdPteXpgOynkX-JBJ-PU0r33f3yr-z7jwUwRFrtam8LI4DsEEYWFxuVUbzH1gWSJMy)

![](https://lh4.googleusercontent.com/RVCFwbj2_s7OGirMTMOMG2b8EWb5M9PlDNIKfn7Jp1NuNTBwlvlcRs-GC7MivzObQDDFD564f5Q5PdjUvxcimARJOtnuBsaPXGWz3Q1wN3j0QgZ1RsPoC3OvP0LWgA)

![](https://lh3.googleusercontent.com/8jJAcJXyjxXKO9xnlexA6BAQtWPNoqYF365rfe1BY3A3lTKZme3bIjkYDXfQ-diRKFd37oux9q9YqZCzRepcV2jO4sYB1S_U9FlzO22I-g9DWDhvzt2PJfftX5F0Ug)<![endif]>


#### The computer vision system
We have used different camera versions: D435i (Intel RGB-D Infrared projector), OAK-D Camera (Luxonis RGB-D). BenchBot could manage a different kind of cameras until 5Kg of weight, with lighting system and extra sensor to create a proper control of the system.

![](https://lh5.googleusercontent.com/1mV-Ajpk_CvD6z_Q_8AFFicmzHHg_tS8wfgPJQzE_pblgCotp8R6rnUmcQ2FrkCENCP5nSyVyR6U4kpM6x16ouSa52zW4N9DQTq7lJRUj9eA9532IPqJ0XTuZZpINFO-e3THJO8)

