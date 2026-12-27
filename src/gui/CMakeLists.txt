include(../../dep/build_tools/cmake/cpp_standart_setup.cmake)

add_definitions(-DUSE_YARA)
add_definitions(-DUSE_DIE)
add_definitions(-DUSE_XSIMD)

# Include xscanwidgets first so its xscanengine dependency is marked defined
# before die_script.cmake runs — prevents duplicate sources.
include(${CMAKE_CURRENT_LIST_DIR}/../../dep/XScanEngine/xscanwidgets.cmake)
include(${CMAKE_CURRENT_LIST_DIR}/../../dep/XStyles/xstyles.cmake)

if(UNIX AND NOT APPLE)
    include(GNUInstallDirs)
endif()

set(FILE_SORT_GUI_SOURCES
    ${XSCANWIDGETS_SOURCES}
    ${XSTYLES_SOURCES}
    main_gui.cpp
    guimainwindow.cpp
    guimainwindow.h
    guimainwindow.ui
    "${CMAKE_CURRENT_LIST_DIR}/../../res/resources_gui.qrc"
)

if(WIN32 AND EXISTS "${X_WINDOWS_RESOURCE_ICON_RC}")
    list(APPEND FILE_SORT_GUI_SOURCES "${X_WINDOWS_RESOURCE_ICON_RC}")
endif()

if(APPLE AND EXISTS "${X_MACOS_ICON}")
    set_source_files_properties("${X_MACOS_ICON}" PROPERTIES
        MACOSX_PACKAGE_LOCATION "Resources"
    )
    list(APPEND FILE_SORT_GUI_SOURCES "${X_MACOS_ICON}")
endif()

add_executable(FileSort WIN32
    ${FILE_SORT_GUI_SOURCES}
)

option(FILESORT_SMOKE_TEST "Compile the opt-in FileSort regression driver" OFF)
if(FILESORT_SMOKE_TEST)
    target_sources(FileSort PRIVATE "${CMAKE_CURRENT_LIST_DIR}/../../tests/smoke.cpp")
    set_property(SOURCE main_gui.cpp APPEND PROPERTY COMPILE_DEFINITIONS FILESORT_SMOKE_TEST)
    add_custom_target(FileSort_smoke
        COMMAND "${CMAKE_COMMAND}" "-DEXECUTABLE=$<TARGET_FILE:FileSort>" -P "${CMAKE_CURRENT_LIST_DIR}/../../tests/run_smoke.cmake"
        DEPENDS FileSort
        VERBATIM
    )
endif()

set_target_properties(FileSort PROPERTIES
    WIN32_EXECUTABLE TRUE
    MACOSX_BUNDLE    TRUE
    MACOSX_BUNDLE_GUI_IDENTIFIER "${MACOSX_BUNDLE_GUI_IDENTIFIER}"
    OUTPUT_NAME "FileSort"
)

target_include_directories(FileSort PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})

target_link_libraries(FileSort PRIVATE
    Qt${FILE_SORT_QT_MAJOR}::Widgets
    Qt${FILE_SORT_QT_MAJOR}::Concurrent
    Qt${FILE_SORT_QT_MAJOR}::Sql
    capstone
    yara
    xsimd
)

if(FILE_SORT_QT_MAJOR EQUAL 5)
    target_link_libraries(FileSort PRIVATE Qt5::Script)
elseif(FILE_SORT_QT_MAJOR GREATER_EQUAL 6)
    target_link_libraries(FileSort PRIVATE Qt${FILE_SORT_QT_MAJOR}::Qml)
endif()

if(WIN32)
    target_link_libraries(FileSort PRIVATE Wintrust Crypt32)
endif()

if(TARGET FileSort_translations)
    add_dependencies(FileSort FileSort_translations)
endif()

if(UNIX AND NOT APPLE)
    set(FILE_SORT_RUNTIME_DESTINATION "${CMAKE_INSTALL_BINDIR}")
    set(FILE_SORT_DOC_DESTINATION     "${CMAKE_INSTALL_DOCDIR}/FileSort")
    set(FILE_SORT_DESKTOP_FILE        "${CMAKE_CURRENT_BINARY_DIR}/FileSort.desktop")

    configure_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/../../res/linux/FileSort.desktop.in"
        "${FILE_SORT_DESKTOP_FILE}"
        @ONLY
    )
else()
    set(FILE_SORT_RUNTIME_DESTINATION ".")
    set(FILE_SORT_DOC_DESTINATION     ".")
endif()

install(TARGETS FileSort
    RUNTIME DESTINATION ${FILE_SORT_RUNTIME_DESTINATION}
    BUNDLE  DESTINATION .
)

if(UNIX AND NOT APPLE)
    install(FILES
        "${CMAKE_CURRENT_SOURCE_DIR}/../../LICENSE"
        "${CMAKE_CURRENT_SOURCE_DIR}/../../README.md"
        DESTINATION ${FILE_SORT_DOC_DESTINATION}
        OPTIONAL
    )

    install(FILES "${FILE_SORT_DESKTOP_FILE}"
        DESTINATION "${CMAKE_INSTALL_DATAROOTDIR}/applications")

    install(DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/../../res/linux/hicolor/"
        DESTINATION "${CMAKE_INSTALL_DATAROOTDIR}/icons/hicolor")
else()
    install(FILES
        "${CMAKE_CURRENT_SOURCE_DIR}/../../LICENSE"
        DESTINATION .
        RENAME LICENSE.txt
        OPTIONAL
    )

    install(FILES
        "${CMAKE_CURRENT_SOURCE_DIR}/../../README.md"
        "${CMAKE_CURRENT_SOURCE_DIR}/../../res/license.txt"
        "${CMAKE_CURRENT_SOURCE_DIR}/../../res/readme.txt"
        "${X_WINDOWS_ICON}"
        DESTINATION .
        OPTIONAL
    )

    install(CODE [[file(WRITE "$ENV{DESTDIR}${CMAKE_INSTALL_PREFIX}/portable" "")]])
endif()

if(APPLE)
    include(${CMAKE_CURRENT_LIST_DIR}/../../dep/build_tools/cmake/macdeployqt.cmake)
endif()

if(WIN32)
    include(${CMAKE_CURRENT_LIST_DIR}/../../dep/build_tools/cmake/deploy_qt_windows.cmake)
    include(${CMAKE_CURRENT_LIST_DIR}/../../dep/build_tools/cmake/deploy_msvc.cmake)
endif()
