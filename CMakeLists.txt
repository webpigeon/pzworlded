cmake_minimum_required( VERSION 3.10 )

project( pzworlded )

find_package( Qt6 REQUIRED COMPONENTS Core Widgets OpenGLWidgets Core5Compat )

qt_standard_project_setup()

add_subdirectory( src )

# Data files
set ( WORLDED_DATA
	data/config/Blends.txt
	data/config/Rules.txt
	data/config/WorldDefaults.txt
)


file( COPY ${WORLDED_DATA} DESTINATION ${CMAKE_BINARY_DIR}/Debug )
file( COPY ${WORLDED_DATA} DESTINATION ${CMAKE_BINARY_DIR}/Release )
install(FILES ${WORLDED_DATA} DESTINATION .)
