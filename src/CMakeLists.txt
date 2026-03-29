cmake_minimum_required( VERSION 3.10 )
set ( CMAKE_BUILD_TYPE Release )

add_subdirectory( lua )
add_subdirectory( qtlockedfile )

set( QUAZIP_QT_MAJOR_VERSION 6)
add_subdirectory( quazip-1.1 )

add_subdirectory( libtiled )
add_subdirectory( editor )

