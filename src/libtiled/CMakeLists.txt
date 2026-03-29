
qt_add_library ( libtiled 
    SHARED
        compression.cpp
        compression.h
        customtilesize.cpp
        customtilesize.h
        gidmapper.cpp
        gidmapper.h
        imagelayer.cpp
        imagelayer.h
        isometricrenderer.cpp
        isometricrenderer.h
        layer.cpp
        layer.h
        map.cpp
        map.h
        maplevel.cpp
        maplevel.h
        mapobject.cpp
        mapobject.h
        mapreader.cpp
        mapreader.h
        maprenderer.cpp
        maprenderer.h
        mapwriter.cpp
        mapwriter.h
        objectgroup.cpp
        objectgroup.h
        object.h
        orthogonalrenderer.cpp
        orthogonalrenderer.h
        properties.cpp
        propertiesgrid.cpp
        propertiesgrid.h
        properties.h
        staggeredrenderer.cpp
        staggeredrenderer.h
        texture_atlas.c
        texture_atlas.h
        tile.cpp
        tiled_global.h
        tile.h
        tilelayer.cpp
        tilelayer.h
        tileset.cpp
        tileset.h
        zlevelrenderer.cpp
        zlevelrenderer.h
        ztilelayergroup.cpp
        ztilelayergroup.h
)

target_link_libraries ( libtiled  Qt6::Core Qt6::Widgets qtlockedfile )
target_include_directories(libtiled PUBLIC ${CMAKE_CURRENT_SOURCE_DIR} )
target_compile_definitions(libtiled PRIVATE TILED_LIBRARY)


target_compile_definitions( libtiled PRIVATE
    QT_NO_CAST_FROM_ASCII
    QT_NO_CAST_TO_ASCII
    ZOMBOID
)

INSTALL(TARGETS libtiled RUNTIME DESTINATION "." LIBRARY DESTINATION ".")

