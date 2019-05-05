This world consists of single floor with two apartments, hall ans storage rooms.
Inside there are two two-wheeled robots 
There is a plugin written, which displays message "Welcome in Michal's World!" after launching thiw world in GAZEBO. Plugin source code is in welcome_message.cpp.
Note that you should add a path to plugin to GAZEBO PATH:
export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:/home/workspace/project_1/build

To build a project perform these steps:
* `cd /home/workspace/myrobot`
* `mkdir build`
* `cd build/`
* `cmake ../`
* `make `
* `export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:/home/workspace/myrobot/build`

![](https://user-images.githubusercontent.com/16178693/57194395-d006a100-6f46-11e9-904b-0f38a8636863.jpg)

![](https://user-images.githubusercontent.com/16178693/57194416-fe847c00-6f46-11e9-92a5-a8d3a578ec98.jpg)

![](https://user-images.githubusercontent.com/16178693/57194424-1bb94a80-6f47-11e9-806d-f7a21508dca2.jpg)