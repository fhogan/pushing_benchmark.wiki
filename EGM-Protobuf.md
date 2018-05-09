# Download Google Protobuf from github

`cd ~/software`

`git clone https://github.com/google/protobuf.git`

`cd protobuf`

`./autogen.sh`

`./configure`

`make`

`make check`

`sudo make install`

`sudo ldconfig # refresh shared library cache.`

`cd /home/mcube/pnpush/ros_ws/abb-ros/ABBInterpreter/EGM`

`protoc --cpp_out=. egm.proto`

`g++ egm-sensor-linux.cpp egm.pb.cc PracticalSocket/PracticalSocket.cpp `pkg-config --cflags --libs protobuf` -o egm-sensor-linux`

# Compile Google Protobuf for repo

`cd /home/mcube/pushing_benchmark/catkin_ws/src/push_control/src/egm`

`protoc --cpp_out=. egm.proto`

`g++ egm-sensor-linux.cpp egm.pb.cc PracticalSocket/PracticalSocket.cpp 'pkg-config --cflags --libs protobuf' -o egm-sensor-linux`

