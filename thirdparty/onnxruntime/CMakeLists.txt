# ONNX Runtime Mobile — prebuilt Android arm64 shared library.
#
# Upstream: https://github.com/microsoft/onnxruntime
# Used by crengine's Thai word-break post-pass (see crengine/src/thaibreak.cpp)
# to run a small CNN (Deepcut) that outperforms libthai's dictionary-only
# segmenter on proper names / loanwords / slang.
#
# We ship the Android arm64 prebuilt from Microsoft's Maven repo; this fork
# only targets android-arm64, so we do not build ORT from source (that's a
# 40+ min build and pulls protoc / flatbuffers / tons of deps).
#
# The .aar contains (flat, no single root dir):
#   headers/onnxruntime_c_api.h, onnxruntime_cxx_api.h, …
#   jni/arm64-v8a/libonnxruntime.so  (3.7 MB)
#   classes.jar, AndroidManifest.xml (discarded)
#
# Ship-time footprint: +3.7 MB in the APK (arm64-only).
#
# NOTE on the build flow: we *skip* the standard DOWNLOAD keyword of
# external_project() because its extract_archive shell helper assumes each
# archive has a single root directory (e.g. `libfoo-1.2.3/`). .aar is just
# a zip with files at the top level — headers/, jni/, … — which trips that
# assumption. Instead we download + extract manually in CONFIGURE.

if(NOT ANDROID)
    # This project only ships an Android arm64 prebuilt; skip on other platforms.
    return()
endif()

set(ORT_VERSION 1.17.3)
set(ORT_MD5 5c348ac30dfdd22a08e0902e106e2ca3)
set(ORT_URL https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime-mobile/${ORT_VERSION}/onnxruntime-mobile-${ORT_VERSION}.aar)
set(ORT_AAR ${DOWNLOAD_DIR}/onnxruntime-mobile-${ORT_VERSION}.aar)
set(ORT_EXTRACT ${BINARY_DIR}/extracted)

list(APPEND CFG_CMD
    # Download to DOWNLOAD_DIR (cached across builds, checksum-verified).
    COMMAND download_archive ${ORT_AAR} ${ORT_MD5} ${ORT_URL}
    # Fresh extract every time (cheap — a few MB of file I/O).
    COMMAND ${CMAKE_COMMAND} -E remove_directory ${ORT_EXTRACT}
    COMMAND ${CMAKE_COMMAND} -E make_directory ${ORT_EXTRACT}
    COMMAND ${CMAKE_COMMAND} -E chdir ${ORT_EXTRACT}
        ${CMAKE_COMMAND} -E tar xf ${ORT_AAR}
)

# No build — it's a prebuilt binary.
list(APPEND BUILD_CMD COMMAND ${CMAKE_COMMAND} -E true)

# Install: copy headers + .so into the shared staging prefix so crengine
# picks them up the same way it picks up libthai/libdatrie.
list(APPEND INSTALL_CMD
    COMMAND ${CMAKE_COMMAND} -E make_directory ${STAGING_DIR}/include/onnxruntime
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        ${ORT_EXTRACT}/headers
        ${STAGING_DIR}/include/onnxruntime
    COMMAND ${CMAKE_COMMAND} -E copy
        ${ORT_EXTRACT}/jni/arm64-v8a/libonnxruntime.so
        ${STAGING_DIR}/lib/libonnxruntime.so
)

# Always install the .so — even under MONOLIBTIC. Unlike other deps that
# get linked statically into libkoreader-monolibtic.so, the prebuilt ORT
# Mobile .aar only ships a .so (no .a), so the shared library must always
# be copied into ${OUTPUT_DIR}/libs/ so `make update` picks it up for the
# APK's jni/arm64-v8a/ folder (see make/android.mk:96).
set(LIB_SPEC onnxruntime VERSION 0)
if(APPLE)
    append_shared_lib_fix_commands(INSTALL_CMD ${LIB_SPEC} ID)
endif()
append_shared_lib_install_commands(INSTALL_CMD ${LIB_SPEC})

external_project(
    # Intentionally NO DOWNLOAD keyword — see comment above. We handle the
    # download in CONFIGURE_COMMAND via koenv.sh's download_archive helper.
    CONFIGURE_COMMAND ${CFG_CMD}
    BUILD_COMMAND ${BUILD_CMD}
    INSTALL_COMMAND ${INSTALL_CMD}
)
