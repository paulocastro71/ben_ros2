cmake_minimum_required(VERSION 3.8)
project(ben_ros2)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
# uncomment the following section in order to fill in
# further dependencies manually.
# find_package(<dependency> REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(std_srvs REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(nav_msgs REQUIRED)
find_package(tf2 REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(tf2_geometry_msgs REQUIRED)
find_package(Eigen3 REQUIRED)
find_package(custom_msgs REQUIRED)
find_package(SDL2 REQUIRED)
find_package(rosidl_default_generators REQUIRED)

include_directories(
  include
 ${EIGEN3_INCLUDE_DIRS}
 )

if(BUILD_TESTING)
set(BUILD_TESTING false) 
  find_package(ament_lint_auto REQUIRED)
  # the following line skips the linter which checks for copyrights
  # comment the line when a copyright and license is added to all source files
  set(ament_cmake_copyright_FOUND TRUE)
  # the following line skips cpplint (only works in a git repo)
  # comment the line when this package is in a git repo and when
  # a copyright and license is added to all source files
  set(ament_cmake_cpplint_FOUND TRUE)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()

add_executable(positioning src/Positioning_Ben_Filter.cpp src/tf_broadcaster.cpp src/UTM.cpp src/kalman.cpp)
ament_target_dependencies(positioning rclcpp std_msgs geometry_msgs std_srvs sensor_msgs nav_msgs tf2 tf2_ros Eigen3)

add_executable(adaptive_cruise_control src/Adaptive_Cruise_Control.cpp)
ament_target_dependencies(adaptive_cruise_control rclcpp std_msgs geometry_msgs custom_msgs std_srvs sensor_msgs)

add_executable(find_leader src/Find_Leader.cpp)
ament_target_dependencies(find_leader rclcpp std_msgs geometry_msgs sensor_msgs tf2 tf2_ros tf2_geometry_msgs custom_msgs sensor_msgs)

add_executable(manual_control_joystick src/Manual_Control_Joystick.cpp)
ament_target_dependencies(manual_control_joystick rclcpp std_msgs geometry_msgs SDL2 std_srvs)

add_executable(nearby_vehicles src/Nearby_Vehicles.cpp src/UTM.cpp src/tf_broadcaster.cpp)
ament_target_dependencies(nearby_vehicles rclcpp std_msgs geometry_msgs sensor_msgs custom_msgs sensor_msgs nav_msgs tf2 tf2_ros)

add_executable(teleop_joystick src/teleop_joystick.cpp)
ament_target_dependencies(teleop_joystick rclcpp geometry_msgs std_msgs SDL2)


install(TARGETS
    positioning
    adaptive_cruise_control
    find_leader
    manual_control_joystick
    nearby_vehicles
    teleop_joystick
    DESTINATION lib/${PROJECT_NAME}
)
