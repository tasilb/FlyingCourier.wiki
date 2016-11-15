# Flying Courier project manual

## Development environment
Recommended: use the [available VirtualBox machine](https://drive.google.com/a/berkeley.edu/file/d/0Bw_0mBWVP4jkeldqc3F3eXdWRlk/view?usp=sharing) that should have everything configured (user: fc, password: fc)

Acceptable: use an equivalent Ubuntu 16.04 setup if you want and are able to configure it

## Using ROS
### Running code
To develop locally without access to the quadcopter computer (likely most of the time), you can start nodes within your VM with `rosrun` and `roslaunch` and make do with the topics you're able to access. Eventually we will have bag files to replay the quadcopter's movements without the hardware.

If you are trying to run your code on the quadcopter, connect to the same network as the quadcopter and run `export ROS_MASTER_URI=http://fc-quad:11311`. For running locally, use `export ROS_MASTER_URI=http://localhost:11311`. Consider adding these to your `.bashrc`. `ROS_MASTER_URI`, which you can check the value of with `echo $ROS_MASTER_URI`, specifies the network location of the computer running `roscore`, which is the central computer that coordinates the nodes and topics you start. For example, if `ROS_MASTER_URI` is `http://fc-quad:11311` and I run `rqt_graph`, it will display a graph of nodes started on the quadcopter. This way you can run `rviz` on your local machine and still be able to visualize topics on the quadcopter.

### Package directory structure (`flyco`)
#### `src` directory
`src` contains all the underlying code for our ROS package. Please organize your code within Python packages in this directory.

#### `nodes` directory
`nodes` contains the code that interfaces our package to ROS and allows us to run it from the command line with things such as `rosrun` or `roslaunch`. There should not be any significant computation or logic in this directory--that should go into `src`.

#### `launch` directory
`launch` contains `.launch` files that allow you to start a sequence of nodes with specified arguments and parameters, much like a script with `roslaunch`. 

#### `yml` directory
`yml` contains `.yml` files we use to configure nodes. Most likely this will not need to be changed.

## Workflow
1. Push your code to a separate branch.
2. Submit a pull request.
3. David will review the pull request and one of two things will happen:
    1. David accepts your changes and merges them to the main branch (`kinetic-devel`). Congratulations!
    2. David asks you to make some changes. Push the requested changes to the same branch as before--the pull request will be updated automatically and David will review it again.

## Useful links
- [ROS wiki entry on `roslaunch`](http://wiki.ros.org/roslaunch)
- [MAVLink protocol primer](http://api.ning.com/files/i*tFWQTF2R*7Mmw7hksAU-u9IABKNDO9apguOiSOCfvi2znk1tXhur0Bt00jTOldFvob-Sczg3*lDcgChG26QaHZpzEcISM5/MAVLINK_FOR_DUMMIESPart1_v.1.1.pdf)
- [nice graphic on MAVROS topics](https://404warehouse.net/2015/12/20/autopilot-offboard-control-using-mavros-package-on-ros/)