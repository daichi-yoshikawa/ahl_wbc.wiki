# Build a robot model

To enjoy robotic simulation, we need 3D model of a robot.<br>
I always go with [blender](https://www.blender.org/), which is a free software for 3D modeling,<br>
to build a new robot model or modify existing ones.

Blender can be installed with "sudo apt-get install blender".
With blender, you have to ...
 1. Build a robot. Do not model all links in one blender file. One file for one link.
 2. Set material to make your robot look cool.
 3. Save the model with extension ".blender".
 4. Export with extension ".dae". This file is used for viewer.
 5. Reduce vertices of the model temporarily and export it with extension ".stl". <br>This file is used for collision detection.
