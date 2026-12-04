FROM ros:lyrical
RUN apt update -y && apt install -y ros-lyrical-rqt-graph wget

COPY ros_bashrc /tmp/ros_bashrc
RUN cat /tmp/ros_bashrc >> /root/.bashrc && rm /tmp/ros_bashrc
