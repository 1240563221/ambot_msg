cmake_minimum_required(VERSION 3.8)
project(ambot_msg)


# 分别设置C和C++编译选项
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)


# 查找ament依赖项
find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(sensor_msgs REQUIRED)

# 声明消息文件
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/CommandBase.msg"
  "msg/ImuBase.msg"
  "msg/ImuQuaterion.msg"
  "msg/ForceBase.msg"
  # 取消注释您需要的其他消息文件
  # "msg/AmbotState.msg"
  # "msg/imu_base_msg.msg"
  # "msg/ImuState.msg"
  DEPENDENCIES geometry_msgs sensor_msgs
)

# 删除以下节点相关代码（因为这是消息包）
# add_executable(ambot_node src/ambot_node.cpp)
# ament_target_dependencies(ambot_node rclcpp geometry_msgs)

# # 安装配置（简化）
# install(
#   DIRECTORY include/
#   DESTINATION include/
# )

# 导出包信息
ament_package()