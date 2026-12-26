cmake_minimum_required(VERSION 3.21)

# C for DPF's pugl and NanoVG sources.
# macOS: 26 or later, Apple Silicon only. Set before project();
# ignored on other platforms. Both are cache variables, so -D overrides them.
set(CMAKE_OSX_DEPLOYMENT_TARGET 26.0 CACHE STRING "macOS 26 or later")
set(CMAKE_OSX_ARCHITECTURES arm64 CACHE STRING "Apple Silicon only")
project(NoteGran VERSION 0.9.5 LANGUAGES C CXX)
if(APPLE)
    enable_language(OBJCXX)   # DPF's DistrhoUI_macOS.mm and uw-ui's BackingScale_mac.mm
endif()

# The core will be linked into the .clap, a shared module (phase 2), so it must be
# position-independent.
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# --- uw-core (git submodule): only uw::ump, no CLAP host, JACK or ALSA ---------------------
# NOTEGRAN_UW_CORE_DIR points at another uw-core clone (e.g. ../uw-core) to build
# against a change that isn't pushed and pinned yet.
set(NOTEGRAN_UW_CORE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/external/uw-core" CACHE PATH "uw-core source")
# The version the editor's header shows: project(VERSION) with `git describe` added
# (uw-core's cmake/UwVersion.cmake), so a dev build differs from a release built on its tag.
# NOTEGRAN_VERSION_STRING stays the plain number, for the CLAP descriptor.
include("${NOTEGRAN_UW_CORE_DIR}/cmake/UwVersion.cmake")
uw_version_string(NOTEGRAN_VERSION_DISPLAY "${PROJECT_VERSION}")
message(STATUS "${PROJECT_NAME} version (shown): ${NOTEGRAN_VERSION_DISPLAY}")
# Only the editor's file gets it, so a commit (which configures again) rebuilds that file alone.
set_property(SOURCE src/UI/NoteGranUI.cpp APPEND PROPERTY COMPILE_DEFINITIONS NOTEGRAN_VERSION_DISPLAY="${NOTEGRAN_VERSION_DISPLAY}")
set(UW_CORE_UMP_ONLY ON CACHE BOOL "" FORCE)
set(UW_CORE_TESTS OFF CACHE BOOL "" FORCE)
add_subdirectory(${NOTEGRAN_UW_CORE_DIR} uw-core)

# --- uw-ui (git submodule): the editor's widgets, header-only --------------------------------
# NOTEGRAN_UW_UI_DIR points at another uw-ui clone, as NOTEGRAN_UW_CORE_DIR does. Its README has
# the knobs' settings (UW_UI_KNOBS and so on); this uses the defaults.
set(NOTEGRAN_UW_UI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/external/uw-ui" CACHE PATH "uw-ui source")
add_subdirectory("${NOTEGRAN_UW_UI_DIR}" "${CMAKE_BINARY_DIR}/uw-ui" EXCLUDE_FROM_ALL)

# --- core: the shared note logic over uw::ump, no CLAP ----------------------------------------
add_library(notegran_core STATIC src/core/Assigner.cpp src/core/Clock.cpp src/core/NoteSet.cpp src/core/OwnedNotes.cpp src/core/Pitch.cpp
    src/core/Random.cpp src/core/Shape.cpp src/core/Cloud.cpp src/core/Scales.cpp src/core/EdoFacts.cpp src/core/Chords.cpp src/core/Grid.cpp src/core/Burst.cpp src/core/Buffer.cpp)
target_include_directories(notegran_core PUBLIC src)
target_link_libraries(notegran_core PUBLIC uw::ump)
set_target_properties(notegran_core PROPERTIES CXX_VISIBILITY_PRESET hidden VISIBILITY_INLINES_HIDDEN ON)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang|AppleClang")
    target_compile_options(notegran_core PRIVATE -Wall -Wextra -Wconversion)
endif()

# --- DPF, only for the editors (src/UI) -------------------------------------------------------
# UIExporter + NanoVG + pugl, as StruckSynth uses it: the CLAP entry point stays ours. dgl-opengl
# is what dpf_add_plugin() would make; SHARED_RESOURCES embeds DGL's DejaVu Sans.
add_subdirectory(external/dpf)
dpf__add_dgl_opengl(TRUE FALSE FALSE)
target_compile_options(dgl-opengl PRIVATE -w)   # vendored: its warnings aren't ours
# NoteGran's own namespace, as every DPF user's (UmpireDAW's docs/decisions.md, "DPF fork"): on
# macOS pugl names its Objective-C classes after it, and every DPF plugin built with the default
# ("DGL") registers the same ones, so two in one host would collide. Harmless on Linux.
target_compile_definitions(dgl-opengl PUBLIC DGL_NAMESPACE=NoteGranDGL)

# resources/* compiled in as bytes with DPF's res2c.py: the logo, read with NanoVG at run time, and
# help.md, which each editor's Help button shows in a window of its own (uw-core's HelpWindow),
# opened at that effect's section.
#
# help-<effect>.html (for the web; not embedded) are generated from help.md (beside them) by tools/help_pages.py, which runs
# pandoc with the Unlikelyware products' shared template, and committed; after editing help.md,
# run from here:
#   tools/help_pages.py ../../Dev-Audio/Shared/Help/help-template.html
# (the template, in Dev-Audio beside Dev-MIDI, inlines its help.css; that is the default path).
find_package(Python3 REQUIRED COMPONENTS Interpreter)
set(NOTEGRAN_RESOURCES_HPP "${CMAKE_BINARY_DIR}/generated/EmbeddedResources.hpp")
set(NOTEGRAN_RESOURCES_CPP "${CMAKE_BINARY_DIR}/generated/EmbeddedResources.cpp")
file(GLOB NOTEGRAN_RESOURCE_FILES CONFIGURE_DEPENDS "${CMAKE_SOURCE_DIR}/resources/*.png"
    "${CMAKE_SOURCE_DIR}/resources/help.md")
add_custom_command(
    OUTPUT "${NOTEGRAN_RESOURCES_HPP}" "${NOTEGRAN_RESOURCES_CPP}"
    COMMAND ${CMAKE_COMMAND} -E rm -rf "${CMAKE_BINARY_DIR}/generated/resources"
    COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_BINARY_DIR}/generated/resources"
    COMMAND ${CMAKE_COMMAND} -E copy ${NOTEGRAN_RESOURCE_FILES} "${CMAKE_BINARY_DIR}/generated/resources"
    COMMAND ${Python3_EXECUTABLE} "${DPF_ROOT_DIR}/utils/res2c.py"
            EmbeddedResources "${CMAKE_BINARY_DIR}/generated/resources" "${CMAKE_BINARY_DIR}/generated"
    DEPENDS ${NOTEGRAN_RESOURCE_FILES} "${DPF_ROOT_DIR}/utils/res2c.py"
    COMMENT "Embedding resources/* as compiled-in data")

# --- the .clap ---------------------------------------------------------------------------------
# Hidden visibility, so clap_entry (CLAP_EXPORT in plugin.cpp) is the only exported symbol and two
# plugins with different uw-core pins can't bind to each other's copies.
function(notegran_add_plugin_sources TARGET_NAME)
    target_sources(${TARGET_NAME} PRIVATE src/plugin.cpp src/UI/NoteGranUI.cpp "${NOTEGRAN_RESOURCES_CPP}"
        "${DPF_ROOT_DIR}/distrho/src/DistrhoUI.cpp" "${DPF_ROOT_DIR}/distrho/src/DistrhoUtils.cpp")
    target_include_directories(${TARGET_NAME} PRIVATE external/clap/include src src/UI
        "${CMAKE_BINARY_DIR}/generated" "${DPF_ROOT_DIR}/distrho")
    if(APPLE)   # clapwrapper/auv2.h: the AUv2 factory info in src/plugin.cpp
        target_include_directories(${TARGET_NAME} PRIVATE external/clap-wrapper/include)
    endif()
    target_link_libraries(${TARGET_NAME} PRIVATE notegran_core uw::ui dgl-opengl)
    target_compile_definitions(${TARGET_NAME} PRIVATE NOTEGRAN_VERSION_STRING="${PROJECT_VERSION}"
        DISTRHO_PLUGIN_TARGET_CLAP DISTRHO_IS_STANDALONE=0)
    dpf__add_plugin_specific_ui_sources(${TARGET_NAME} FALSE)   # macOS: DistrhoUI_macOS.mm
    set_target_properties(${TARGET_NAME} PROPERTIES CXX_VISIBILITY_PRESET hidden VISIBILITY_INLINES_HIDDEN ON)
    if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang|AppleClang")
        # -Wall -Wextra per source rather than per target: clap-wrapper builds its own sources with
        # -Wpedantic -Werror, and DGL's headers aren't pedantic, so the editor's sources and DPF's
        # turn pedantic off again (as in EDOSpread12 and Retune). DPF's own sources reach pugl.hpp
        # through private headers; mute only gcc's <cstdbool> #warning.
        set_source_files_properties(src/plugin.cpp TARGET_DIRECTORY ${TARGET_NAME}
            PROPERTIES COMPILE_OPTIONS "-Wall;-Wextra")
        set_source_files_properties(src/UI/NoteGranUI.cpp TARGET_DIRECTORY ${TARGET_NAME}
            PROPERTIES COMPILE_OPTIONS "-Wall;-Wextra;-Wno-pedantic;$<$<CXX_COMPILER_ID:GNU>:-Wno-cpp>")
        set_source_files_properties("${DPF_ROOT_DIR}/distrho/src/DistrhoUI.cpp"
            "${DPF_ROOT_DIR}/distrho/src/DistrhoUtils.cpp" "${DPF_ROOT_DIR}/distrho/DistrhoUI_macOS.mm"
            TARGET_DIRECTORY ${TARGET_NAME}
            PROPERTIES COMPILE_OPTIONS "-Wno-pedantic;$<$<CXX_COMPILER_ID:GNU>:-Wno-cpp>")
    endif()
endfunction()

add_library(NoteGran MODULE)
notegran_add_plugin_sources(NoteGran)
# DGL's libraries keep default visibility, so the linker is told too: clap_entry is the .clap's only
# export (another plugin's DPF or uw-core in the same host can't bind to ours). Not for the AUv2,
# whose wrapper exports its own entry point.
if(APPLE)
    target_link_options(NoteGran PRIVATE "LINKER:-exported_symbol,_clap_entry")
elseif(UNIX)
    file(WRITE "${CMAKE_BINARY_DIR}/generated/exports.map" "{ global: clap_entry; local: *; };\n")
    target_link_options(NoteGran PRIVATE "LINKER:--version-script=${CMAKE_BINARY_DIR}/generated/exports.map")
endif()

if(APPLE)
    set_target_properties(NoteGran PROPERTIES
        BUNDLE TRUE
        BUNDLE_EXTENSION "clap"
        MACOSX_BUNDLE_INFO_PLIST "${CMAKE_SOURCE_DIR}/cmake/clap-Info.plist.in"
        MACOSX_BUNDLE_GUI_IDENTIFIER "com.unlikelyware.notegran"
        MACOSX_BUNDLE_BUNDLE_NAME "NoteGran"
        MACOSX_BUNDLE_BUNDLE_VERSION "${PROJECT_VERSION}"
        MACOSX_BUNDLE_SHORT_VERSION_STRING "${PROJECT_VERSION}")
    set(NOTEGRAN_CLAP_DIR "$ENV{HOME}/Library/Audio/Plug-Ins/CLAP")
    set(NOTEGRAN_CLAP_ARTIFACT "$<TARGET_BUNDLE_DIR:NoteGran>")
else()
    set_target_properties(NoteGran PROPERTIES PREFIX "" SUFFIX ".clap")
    set(NOTEGRAN_CLAP_DIR "$ENV{HOME}/.clap")
    set(NOTEGRAN_CLAP_ARTIFACT "$<TARGET_FILE:NoteGran>")
endif()

# A separate target, as in the synths, so an ordinary build never writes outside the build tree.
add_custom_target(install-clap
    COMMAND ${CMAKE_COMMAND} -E make_directory "${NOTEGRAN_CLAP_DIR}"
    COMMAND ${CMAKE_COMMAND} -E rm -rf "${NOTEGRAN_CLAP_DIR}/NoteGran.clap"
    COMMAND ${CMAKE_COMMAND} -E create_symlink "${NOTEGRAN_CLAP_ARTIFACT}" "${NOTEGRAN_CLAP_DIR}/NoteGran.clap"
    DEPENDS NoteGran
    VERBATIM
    COMMENT "Symlinking NoteGran.clap into ${NOTEGRAN_CLAP_DIR}")

# --- AUv2 via clap-wrapper (macOS) -------------------------------------------------------------
# The same plugin, wrapped as a MIDI effect ("aumi", Logic's MIDI FX slot). clap-wrapper is
# erickampman/clap-wrapper's unlikelyware branch (as in EDOSpread12 and Retune): v0.16.0 plus an AUv2
# that keeps a MIDI 2.0 plugin's output whole, so Pitch 7.9 reaches the next plugin in Logic.
option(NOTEGRAN_BUILD_AUV2 "Build NoteGran.component (AUv2 MIDI effect) via clap-wrapper (macOS)" ${APPLE})
if(NOTEGRAN_BUILD_AUV2 AND NOT APPLE)
    message(FATAL_ERROR "NOTEGRAN_BUILD_AUV2 is macOS-only. Reconfigure with -DNOTEGRAN_BUILD_AUV2=OFF.")
endif()
if(NOTEGRAN_BUILD_AUV2)
    enable_language(OBJC)   # the wrapper's Objective-C sources
    set(CLAP_SDK_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/external/clap" CACHE PATH "" FORCE)
    # clap-wrapper fetches Apple's AudioUnitSDK itself unless AUDIOUNIT_SDK_ROOT names a copy.
    if(NOT AUDIOUNIT_SDK_ROOT)
        set(CLAP_WRAPPER_DOWNLOAD_DEPENDENCIES ON)
    endif()
    add_subdirectory(external/clap-wrapper EXCLUDE_FROM_ALL)

    add_library(NoteGran_auv2 MODULE)
    notegran_add_plugin_sources(NoteGran_auv2)
    # One component with five Audio Units, one per plugin in the .clap: clap-wrapper's build helper
    # loads the built NoteGran.clap and reads each one's type ("aumi") and subtype (NGCl, NGCh, NGGr,
    # NGBs, NGBf) from its AUv2 factory info (src/plugin.cpp, kAuv2Subtypes), under Unlikelyware's
    # "nLKL". The helper takes the component's name from the .clap target's LIBRARY_OUTPUT_NAME.
    set_target_properties(NoteGran PROPERTIES LIBRARY_OUTPUT_NAME "NoteGran")
    target_add_auv2_wrapper(
        TARGET NoteGran_auv2
        CLAP_TARGET_FOR_CONFIG NoteGran
        BUNDLE_IDENTIFIER "com.unlikelyware.notegran.auv2"
        BUNDLE_VERSION "${PROJECT_VERSION}"
        MANUFACTURER_NAME "Unlikelyware"
        MANUFACTURER_CODE "nLKL")

    # Copied, not symlinked, as in EDOSpread12, Retune and the synths.
    set(NOTEGRAN_AUV2_DIR "$ENV{HOME}/Library/Audio/Plug-Ins/Components")
    add_custom_target(install-auv2
        COMMAND ${CMAKE_COMMAND} -E make_directory "${NOTEGRAN_AUV2_DIR}"
        COMMAND ${CMAKE_COMMAND} -E rm -rf "${NOTEGRAN_AUV2_DIR}/NoteGran.component"
        COMMAND ${CMAKE_COMMAND} -E copy_directory
                "$<TARGET_BUNDLE_DIR:NoteGran_auv2>" "${NOTEGRAN_AUV2_DIR}/NoteGran.component"
        DEPENDS NoteGran_auv2
        VERBATIM
        COMMENT "Copying NoteGran.component into ${NOTEGRAN_AUV2_DIR}")
endif()

# --- tests -------------------------------------------------------------------------------------
include(CTest)
if(BUILD_TESTING)
    add_executable(notegran-core-tests test/CoreTests.cpp)
    target_link_libraries(notegran-core-tests PRIVATE notegran_core)
    if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang|AppleClang")
        target_compile_options(notegran-core-tests PRIVATE -Wall -Wextra)
    endif()
    add_test(NAME notegran-core COMMAND notegran-core-tests)

    # Drives the built .clap over the CLAP C API: no DAW, no GUI.
    add_executable(notegran-clap-tests test/ClapTests.cpp)
    target_include_directories(notegran-clap-tests PRIVATE external/clap/include)
    target_link_libraries(notegran-clap-tests PRIVATE uw::ump ${CMAKE_DL_LIBS})
    add_dependencies(notegran-clap-tests NoteGran)
    add_test(NAME notegran-clap COMMAND notegran-clap-tests "${NOTEGRAN_CLAP_ARTIFACT}")
endif()
