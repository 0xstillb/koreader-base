# libdatrie — double-array trie, sole dependency of libthai (Thai fork)
# Upstream: https://linux.thai.net/projects/datrie
# We build it static; libthai links it in.
#
# Android cross-compile notes:
#   * libdatrie's configure.ac requires iconv for the command-line `trietool`.
#     Bionic gained iconv only at API 28; we target API 21 as KOReader's
#     baseline. We don't need trietool at runtime because KOReader ships a
#     prebuilt thbrk.tri under data/thai/, so we sidestep the dependency:
#       1. Set ac_cv_func_iconv_open=yes before configure, bypassing the
#          AC_CHECK_FUNC probe that would abort the build.
#       2. Patch `tools` out of the top-level Makefile SUBDIRS so the
#          iconv-using trietool never tries to link.
#     libdatrie.a itself has zero iconv calls, so removing tools/ is safe.

# Drop `tools` from SUBDIRS in Makefile.am AND Makefile.in (belt+braces: the
# configure-regenerated Makefile reads from .in, but some automake flows touch
# .am first if config.status detects modifications).
list(APPEND PATCH_CMD
    COMMAND ${ISED} "s|^SUBDIRS = datrie tools man doc tests$|SUBDIRS = datrie man doc tests|"
        ${SOURCE_DIR}/Makefile.am
    COMMAND ${ISED} "s|^SUBDIRS = datrie tools man doc tests$|SUBDIRS = datrie man doc tests|"
        ${SOURCE_DIR}/Makefile.in
)

list(APPEND CFG_CMD COMMAND env)
append_autotools_vars(CFG_CMD)
# Cache-override for the iconv feature probe — see note above.
list(APPEND CFG_CMD
    ac_cv_func_iconv_open=yes
    ${SOURCE_DIR}/configure --host=${CHOST} --prefix=${STAGING_DIR}
    --disable-$<IF:$<BOOL:${MONOLIBTIC}>,shared,static>
    --enable-$<IF:$<BOOL:${MONOLIBTIC}>,static,shared>
    --disable-doxygen-docs
    --enable-silent-rules
)

# libdatrie's Makefile.am uses SUBDIRS, which triggers recursive $(MAKE). With
# make 4.3 + stock ninja 1.10, MAKEFLAGS=-j<N> inherits from the top-level make
# into ninja into this subprocess, and the sub-make aborts with
# `read jobs pipe: Bad file descriptor`. Wipe jobserver-related env vars so
# libdatrie's make starts its own fresh jobserver.
list(APPEND BUILD_CMD COMMAND env MAKEFLAGS= MFLAGS= MAKELEVEL= make -j${PARALLEL_JOBS})

list(APPEND INSTALL_CMD COMMAND env MAKEFLAGS= MFLAGS= MAKELEVEL= make install)

if(NOT MONOLIBTIC)
    set(LIB_SPEC datrie VERSION 1)
    if(APPLE)
        append_shared_lib_fix_commands(INSTALL_CMD ${LIB_SPEC} ID)
    endif()
    append_shared_lib_install_commands(INSTALL_CMD ${LIB_SPEC})
endif()

external_project(
    DOWNLOAD URL e26b5aa008b5f3588ab38d2dce9e9325
    https://linux.thai.net/pub/ThaiLinux/software/libthai/libdatrie-0.2.13.tar.xz
    PATCH_COMMAND ${PATCH_CMD}
    CONFIGURE_COMMAND ${CFG_CMD}
    BUILD_COMMAND ${BUILD_CMD}
    INSTALL_COMMAND ${INSTALL_CMD}
)
