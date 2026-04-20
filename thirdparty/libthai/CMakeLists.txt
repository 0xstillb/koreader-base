# libthai — Thai language support (word breaking, character props, TIS-620 <-> UCS)
# Upstream: https://linux.thai.net/projects/libthai
# Consumed by crengine's Thai dict-break post-pass (see crengine/src/thaibreak.cpp).

list(APPEND CFG_CMD COMMAND env)
append_autotools_vars(CFG_CMD)
# libthai's configure needs to find libdatrie's pkg-config in the staging prefix.
list(APPEND CFG_CMD
    PKG_CONFIG_PATH=${STAGING_DIR}/lib/pkgconfig:$ENV{PKG_CONFIG_PATH}
    ${SOURCE_DIR}/configure --host=${CHOST} --prefix=${STAGING_DIR}
    --disable-$<IF:$<BOOL:${MONOLIBTIC}>,shared,static>
    --enable-$<IF:$<BOOL:${MONOLIBTIC}>,static,shared>
    --disable-doxygen-docs
    --enable-silent-rules
)

list(APPEND BUILD_CMD COMMAND make)

list(APPEND INSTALL_CMD COMMAND make install)

if(NOT MONOLIBTIC)
    set(LIB_SPEC thai VERSION 0)
    if(APPLE)
        append_shared_lib_fix_commands(INSTALL_CMD ${LIB_SPEC} ID)
    endif()
    append_shared_lib_install_commands(INSTALL_CMD ${LIB_SPEC})
endif()

external_project(
    DOWNLOAD URL 7eeaf1bd99ab93f96a43481b7a15c501
    https://linux.thai.net/pub/ThaiLinux/software/libthai/libthai-0.1.29.tar.xz
    CONFIGURE_COMMAND ${CFG_CMD}
    BUILD_COMMAND ${BUILD_CMD}
    INSTALL_COMMAND ${INSTALL_CMD}
)
