# libdatrie — double-array trie, sole dependency of libthai (Thai fork)
# Upstream: https://linux.thai.net/projects/datrie
# We build it static; libthai links it in.

list(APPEND CFG_CMD COMMAND env)
append_autotools_vars(CFG_CMD)
list(APPEND CFG_CMD
    ${SOURCE_DIR}/configure --host=${CHOST} --prefix=${STAGING_DIR}
    --disable-$<IF:$<BOOL:${MONOLIBTIC}>,shared,static>
    --enable-$<IF:$<BOOL:${MONOLIBTIC}>,static,shared>
    --disable-doxygen-docs
    --enable-silent-rules
)

list(APPEND BUILD_CMD COMMAND make)

list(APPEND INSTALL_CMD COMMAND make install)

if(NOT MONOLIBTIC)
    set(LIB_SPEC datrie VERSION 1)
    if(APPLE)
        append_shared_lib_fix_commands(INSTALL_CMD ${LIB_SPEC} ID)
    endif()
    append_shared_lib_install_commands(INSTALL_CMD ${LIB_SPEC})
endif()

external_project(
    DOWNLOAD URL 17f0cd3abfbc4dd3bf52b0a97a2d8e7f
    https://linux.thai.net/pub/ThaiLinux/software/libthai/libdatrie-0.2.13.tar.xz
    CONFIGURE_COMMAND ${CFG_CMD}
    BUILD_COMMAND ${BUILD_CMD}
    INSTALL_COMMAND ${INSTALL_CMD}
)
