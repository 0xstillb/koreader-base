# libthai — Thai language support (word breaking, character props, TIS-620 <-> UCS)
# Upstream: https://linux.thai.net/projects/libthai
# Consumed by crengine's Thai dict-break post-pass (see crengine/src/thaibreak.cpp).
#
# --disable-dict: libthai's configure normally runs `trietool` at build time to
# regenerate its Thai dict (thbrk.tri). We disabled trietool in our libdatrie
# fork (Bionic < API 28 has no iconv) and we ship the prebuilt thbrk.tri from
# the Ubuntu libthai-data package under koreader/data/thai/, so libthai's own
# dict-gen step is skipped. The libthai.a code path still works — it loads the
# dict at runtime from THDICT_PATH.

list(APPEND CFG_CMD COMMAND env)
append_autotools_vars(CFG_CMD)
# libthai's configure needs to find libdatrie's pkg-config in the staging prefix.
list(APPEND CFG_CMD
    PKG_CONFIG_PATH=${STAGING_DIR}/lib/pkgconfig:$ENV{PKG_CONFIG_PATH}
    ${SOURCE_DIR}/configure --host=${CHOST} --prefix=${STAGING_DIR}
    --disable-$<IF:$<BOOL:${MONOLIBTIC}>,shared,static>
    --enable-$<IF:$<BOOL:${MONOLIBTIC}>,static,shared>
    --disable-doxygen-docs
    --disable-dict
    --enable-silent-rules
)

# libthai's Makefile.am uses SUBDIRS (thbrk/, thcoll/, thinp/, ...), which
# triggers recursive $(MAKE). With make 4.3 + stock ninja 1.10, an inherited
# MAKEFLAGS=-j<N> jobserver reference has no backing pipe → sub-make aborts
# with `read jobs pipe: Bad file descriptor`. Wipe jobserver env vars.
list(APPEND BUILD_CMD COMMAND env MAKEFLAGS= MFLAGS= MAKELEVEL= make -j${PARALLEL_JOBS})

list(APPEND INSTALL_CMD COMMAND env MAKEFLAGS= MFLAGS= MAKELEVEL= make install)

if(NOT MONOLIBTIC)
    set(LIB_SPEC thai VERSION 0)
    if(APPLE)
        append_shared_lib_fix_commands(INSTALL_CMD ${LIB_SPEC} ID)
    endif()
    append_shared_lib_install_commands(INSTALL_CMD ${LIB_SPEC})
endif()

external_project(
    DOWNLOAD URL c1fe8255d2bdfc5ea4f68dd9aff8b7f1
    https://linux.thai.net/pub/ThaiLinux/software/libthai/libthai-0.1.29.tar.xz
    CONFIGURE_COMMAND ${CFG_CMD}
    BUILD_COMMAND ${BUILD_CMD}
    INSTALL_COMMAND ${INSTALL_CMD}
)
