cmake_minimum_required(VERSION 3.0.2)
project(ORB_SLAM3)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(catkin REQUIRED COMPONENTS
  roscpp
  tf
  sensor_msgs
  image_transport
  cv_bridge
)

find_package(Eigen3 REQUIRED)
find_package(OpenCV REQUIRED)
find_package(Pangolin REQUIRED)

# Catkin工作空间的Source目录
set(CATKIN_SOURCE_DIR ${CMAKE_SOURCE_DIR})

# ORB_SLAM3 原始项目根目录的绝对路径
set(ORB_SLAM3_ROOT_DIR ${CATKIN_SOURCE_DIR}/ORB_SLAM3)

# 添加所有需要的头文件搜索路径
include_directories(
  ${catkin_INCLUDE_DIRS}
  ${EIGEN3_INCLUDE_DIRS}
  ${OpenCV_INCLUDE_DIRS}
  ${Pangolin_INCLUDE_DIRS}
  ${ORB_SLAM3_ROOT_DIR}/include
  ${ORB_SLAM3_ROOT_DIR}/Thirdparty/DBoW2/
  ${ORB_SLAM3_ROOT_DIR}/Thirdparty/g2o/
  ${ORB_SLAM3_ROOT_DIR}/Thirdparty/Sophus/
)

catkin_package()

add_executable(Mono src/ros_mono.cc)
target_link_libraries(Mono 
  ${catkin_LIBRARIES} 
  ${ORB_SLAM3_ROOT_DIR}/lib/libORB_SLAM3.so
  ${Pangolin_LIBRARIES} 
  ${OpenCV_LIBRARIES}   
)

add_executable(Stereo src/ros_stereo.cc)
target_link_libraries(Stereo 
  ${catkin_LIBRARIES} 
  ${ORB_SLAM3_ROOT_DIR}/lib/libORB_SLAM3.so
  ${Pangolin_LIBRARIES} 
  ${OpenCV_LIBRARIES}   
)

add_executable(RGBD src/ros_rgbd.cc)
target_link_libraries(RGBD 
  ${catkin_LIBRARIES} 
  ${ORB_SLAM3_ROOT_DIR}/lib/libORB_SLAM3.so
  ${Pangolin_LIBRARIES} 
  ${OpenCV_LIBRARIES}   
)

add_executable(Mono_Inertial src/ros_mono_inertial.cc)
target_link_libraries(Mono_Inertial 
  ${catkin_LIBRARIES} 
  ${ORB_SLAM3_ROOT_DIR}/lib/libORB_SLAM3.so
  ${Pangolin_LIBRARIES} 
  ${OpenCV_LIBRARIES}   
)

add_executable(Stereo_Inertial src/ros_stereo_inertial.cc)
target_link_libraries(Stereo_Inertial 
  ${catkin_LIBRARIES} 
  ${ORB_SLAM3_ROOT_DIR}/lib/libORB_SLAM3.so
  ${Pangolin_LIBRARIES} 
  ${OpenCV_LIBRARIES}   
)