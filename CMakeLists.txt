add_library(modbus_rgb INTERFACE)

target_sources(modbus_rgb INTERFACE
 ${CMAKE_CURRENT_LIST_DIR}/modbus_RGB.c
)

target_include_directories(modbus_rgb INTERFACE ${CMAKE_CURRENT_LIST_DIR})
