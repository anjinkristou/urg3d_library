cmake_minimum_required(VERSION 3.12)
project(Urg3d
    VERSION 2.0.1
    DESCRIPTION "URG3D library"
    LANGUAGES CXX
    )

add_library(Urg3d SHARED
    src/Urg3dConnection.cpp
    src/Urg3dRingBuffer.cpp
    src/Urg3dSensor.cpp
    src/Urg3dTcpclient.cpp
)

add_library(Urg3dStatic STATIC
    src/Urg3dConnection.cpp
    src/Urg3dRingBuffer.cpp
    src/Urg3dSensor.cpp
    src/Urg3dTcpclient.cpp
)

set_target_properties(Urg3d PROPERTIES WINDOWS_EXPORT_ALL_SYMBOLS ON)
set_target_properties(Urg3d Urg3dStatic PROPERTIES
    CXX_STANDARD 11
    CXX_STANDARD_REQUIRED ON
)

set(PUBLIC_HEADERS
    include/Urg3dConnection.h
    include/Urg3dDetectOS.h
    include/Urg3dErrno.h
    include/Urg3dRingBuffer.h
    include/Urg3dSensor.h
    include/Urg3dTcpclient.h
    include/Urg3dTicks.h
    include/Urg3d_t.h
)

if(MSVC)
    set_target_properties(Urg3dStatic PROPERTIES OUTPUT_NAME Urg3dStatic)
else()
    set_target_properties(Urg3dStatic PROPERTIES OUTPUT_NAME Urg3d)
endif()
set_target_properties(Urg3dStatic PROPERTIES VERSION ${PROJECT_VERSION})
set_target_properties(Urg3dStatic PROPERTIES SOVERSION 2)
target_include_directories(Urg3dStatic PRIVATE include)
target_include_directories(Urg3dStatic PRIVATE src)

set_target_properties(Urg3d PROPERTIES VERSION ${PROJECT_VERSION})
set_target_properties(Urg3d PROPERTIES SOVERSION 2)
set_target_properties(Urg3d PROPERTIES PUBLIC_HEADER "${PUBLIC_HEADERS}")
target_include_directories(Urg3d PRIVATE include)
target_include_directories(Urg3d PRIVATE src)

if(WIN32)
	target_link_libraries(Urg3d PRIVATE ws2_32 setupapi)
	target_link_libraries(Urg3dStatic PRIVATE ws2_32 setupapi)
endif(WIN32)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

set(ConfigPackageLocation "${CMAKE_INSTALL_LIBDIR}/cmake/Urg3d")
write_basic_package_version_file(
    "${CMAKE_BINARY_DIR}/cmake/Urg3dConfigVersion.cmake"
    VERSION "${PROJECT_VERSION}"
    COMPATIBILITY SameMajorVersion
)
configure_package_config_file(
    cmake/Urg3dConfig.cmake.in
    "${CMAKE_BINARY_DIR}/cmake/Urg3dConfig.cmake"
    INSTALL_DESTINATION ${ConfigPackageLocation}
    PATH_VARS CMAKE_INSTALL_LIBDIR CMAKE_INSTALL_INCLUDEDIR
    NO_CHECK_REQUIRED_COMPONENTS_MACRO
)

configure_file(
    cmake/Urg3d.pc.in
    cmake/Urg3d.pc @ONLY
)

install(
    TARGETS
    Urg3d Urg3dStatic
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(
    FILES
        ${CMAKE_BINARY_DIR}/cmake/Urg3d.pc
    DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/pkgconfig
)
install(
    FILES
        ${CMAKE_BINARY_DIR}/cmake/Urg3dConfigVersion.cmake
        ${CMAKE_BINARY_DIR}/cmake/Urg3dConfig.cmake
    DESTINATION ${ConfigPackageLocation}
    COMPONENT devel
)
