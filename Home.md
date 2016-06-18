# ahl_wbc wiki
When you control a robot with many joints, it's hard to compute a desired angle/torque set of joints.
That's why I developed this package.
ahl_wbc computes a desired angle/torque set, given a desired position/orientation of a robot's fingertip.

## What is Whole Body Control ?
Here, hole body control means a control framework proposed by Prof. Oussama Khatib.
The framework is also known as "task space control", "operational space control", or "operational space formulation".

If you use this framework,
* you can easily control robots with many joints (See video clips below!)
* you can add force control with the same framework
* you don't need inverse kinematics

Reference : [The operational space framework](http://cs.stanford.edu/group/manips/publications/pdfs/Khatib_1993_JSME.pdf)
