cmake_minimum_required(VERSION 3.10)

add_subdirectory(panel-desktop)

# The folder-content plugin needs the dock folder-content API
# (dock/foldercontent.h, Dde::ShellDock). dde-shell 6.3.0 provides it but
# still reports the placeholder CMake version 1.99.0, so probe the target.
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/folder-content/CMakeLists.txt")
    if(NOT TARGET Dde::ShellDock)
        find_package(DDEShellDock QUIET)
    endif()
    if(TARGET Dde::ShellDock)
        add_subdirectory(folder-content)
    else()
        message(STATUS "Dde::ShellDock not found, skipping folder-content plugin")
    endif()
endif()
