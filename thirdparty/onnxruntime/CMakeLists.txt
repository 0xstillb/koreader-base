# The Android AAR supplies headers and a prebuilt library for each ABI.
# Keep the library separate so crengine can fall back to libthai if it fails to load.
set(ORT_VERSION 1.20.0)
set(ORT_MD5 fe59c2108311ad215ee0a7e5d32d3d23)
set(ORT_PACKAGE onnxruntime-android-${ORT_VERSION}.aar)
set(ORT_URL https://repo.maven.apache.org/maven2/com/microsoft/onnxruntime/onnxruntime-android/${ORT_VERSION}/${ORT_PACKAGE})
set(ORT_AAR ${DOWNLOAD_DIR}/${ORT_PACKAGE})
set(ORT_EXTRACT ${BINARY_DIR}/extracted)

# AARs do not have the enclosing directory expected by external_project's extraction.
list(APPEND CFG_CMD
    COMMAND download_archive ${ORT_AAR} ${ORT_MD5} ${ORT_URL}
    COMMAND ${CMAKE_COMMAND} -E rm -rf ${ORT_EXTRACT}
    COMMAND ${CMAKE_COMMAND} -E make_directory ${ORT_EXTRACT}
    COMMAND ${CMAKE_COMMAND} -E chdir ${ORT_EXTRACT}
        ${CMAKE_COMMAND} -E tar xf ${ORT_AAR}
)

list(APPEND INSTALL_CMD
    COMMAND ${CMAKE_COMMAND} -E make_directory ${STAGING_DIR}/include/onnxruntime ${STAGING_DIR}/lib
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        ${ORT_EXTRACT}/headers ${STAGING_DIR}/include/onnxruntime
    COMMAND ${CMAKE_COMMAND} -E copy
        ${ORT_EXTRACT}/jni/${THAI_DEEPCUT_ABI}/libonnxruntime.so
        ${STAGING_DIR}/lib/libonnxruntime.so
    COMMAND ${CMAKE_COMMAND} -E make_directory ${OUTPUT_DIR}/data
    COMMAND ${CMAKE_COMMAND} -E copy
        ${CMAKE_CURRENT_SOURCE_DIR}/LICENSE ${OUTPUT_DIR}/data/onnxruntime-mit.txt
    COMMAND ${CMAKE_COMMAND} -E copy
        ${CMAKE_CURRENT_SOURCE_DIR}/ThirdPartyNotices.txt ${OUTPUT_DIR}/data/onnxruntime-notices.txt
)
append_shared_lib_install_commands(INSTALL_CMD onnxruntime)

external_project(
    CONFIGURE_COMMAND ${CFG_CMD}
    BUILD_COMMAND ${CMAKE_COMMAND} -E true
    INSTALL_COMMAND ${INSTALL_CMD}
)
