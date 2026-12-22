cmake_minimum_required(VERSION 3.0.2)
project(robo_diagnostics)

find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  sensor_msgs
  diagnostic_msgs
)

catkin_package(
  CATKIN_DEPENDS
    roscpp
    rospy
    std_msgs
    sensor_msgs
    diagnostic_msgs
)

include_directories(
  ${catkin_INCLUDE_DIRS}
)

install(DIRECTORY
  launch
  config
  DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}
)

#catkin_install_python(PROGRAMS
#  scripts/fleet_simulator.py
#  scripts/health_monitor.py
#  DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
#)

# will be added when C++ metrics bridge implemented

#add_executable(metrics_bridge
#  src/metrics_bridge.cpp
#)

#target_link_libraries(metrics_bridge
#  ${catkin_LIBRARIES}
#)
  
#install(TARGETS metrics_bridge
#  RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
#)  
  
  


