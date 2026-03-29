cmake_minimum_required( VERSION 3.10 )

project( pzworlded )

find_package( Qt6 REQUIRED COMPONENTS Core Widgets OpenGLWidgets Core5Compat )

qt_standard_project_setup()

add_subdirectory( src )
