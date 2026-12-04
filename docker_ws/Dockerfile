FROM ros:humble
RUN apt update -y && apt install -y ros-humble-rqt-graph wget

COPY ros_bashrc /tmp/ros_bashrc
RUN cat /tmp/ros_bashrc >> /root/.bashrc && rm /tmp/ros_bashrc
