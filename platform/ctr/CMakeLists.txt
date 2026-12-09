# platform/ctr/CMakeLists.txt
#
# Standalone CMake project for the Nintendo 3DS target. Deliberately its
# OWN top-level project - it does NOT include, add_subdirectory(), or in
# any other way invoke dosbox-staging's own root CMakeLists.txt. That file
# assumes a hosted OS (WIN32/APPLE/LINUX) end to end and resolves its
# dependencies (SDL3, FluidSynth, mt32emu, PNG, OpenGL, iir...) through
# vcpkg - none of which exists for devkitARM/Horizon OS. Running the 3DS
# build through it, even after patching the CPU-detection block, leads to
# a long chain of REQUIRED find_package() failures (confirmed by reading
# ahead in that file - see MIGRATION.md, "Fase 2c" for the list found).
#
# Invoke this directly, pointed at this directory, not at the repo root:
#   cmake -S platform/ctr -B build-smoketest \
#         -DCMAKE_TOOLCHAIN_FILE=../../toolchain/devkitarm-3ds.cmake
#   cmake --build build-smoketest
#
# Current scope: ONLY the toolchain smoke test (hello/main.c - a trivial
# libctru console program with zero dosbox-staging dependencies). This is
# intentional and temporary: before trusting any result from compiling
# dosbox-staging's own source against this toolchain, we want independent
# proof that devkitARM + CMake + this CI pipeline can produce a .3dsx that
# actually boots on real hardware. Once that's confirmed on the New3DS XL,
# this file is where the real dosbox-staging source subset (cpu/, dos/,
# hardware/, ints/, misc/, shell/, fpu/ - minus anything needing
# SDL3/FluidSynth/mt32emu) gets added as a second target, alongside the
# platform/ctr glue already in this directory (ctr_memory.c, ctr_cache.c,
# and eventually the rest of the ctr_* platform layer from Fase 1).
#
# NOT yet done, deliberately out of scope for this file as it stands:
# picking that source subset. Guessing it without a compiler to check
# against is how we got into patching the wrong CMakeLists.txt in the
# first place - it should be done incrementally, file by file, against
# real build errors once this smoke test confirms the pipeline works.

cmake_minimum_required(VERSION 3.25)
project(dosbox3ds_toolchain_smoketest LANGUAGES C CXX)

if(NOT DEFINED ENV{DEVKITPRO})
  message(FATAL_ERROR "DEVKITPRO is not set. export DEVKITPRO=<path to>devkitpro")
endif()

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# ---------------------------------------------------------------------------
# First real dosbox-staging source batch (post-smoke-test milestone)
# ---------------------------------------------------------------------------
# Chosen by reading each file's actual #include chain by hand (not by
# category/folder name), specifically to stay clear of anything pulling in
# SDL3/FluidSynth/mt32emu/PNG - see MIGRATION.md, "Fase 3" for the full
# trace. Verified dependency closure for this batch: C++ stdlib, misc/
# {compiler,messages,types,logging,support,std_filesystem}.h, dosbox.h,
# dosbox_config.h (generated below), libs/loguru/{loguru.hpp,loguru.cpp}.
#
# KNOWN OPEN RISKS in this batch, deliberately not resolved by guessing -
# let the real devkitARM compiler/linker answer them on the next CI run:
#   - misc/support.h and loguru.cpp both pull in <thread>/<pthread.h>.
#     Whether devkitARM's bundled libstdc++/newlib fully support
#     std::thread/pthreads on the 3DS is genuinely uncertain from reading
#     alone.
#   - loguru.cpp includes <regex> - devkitARM's libstdc++ <regex> support
#     has historically been incomplete on some embedded toolchains.
#   - loguru.cpp's LOGURU_SYSLOG/<syslog.h> path is OFF by default
#     (untouched #if LOGURU_SYSLOG, we don't define it) - should be a
#     non-issue, flagged here so it's not a mystery if it somehow isn't.
set(DOSBOX_SRC "${CMAKE_CURRENT_SOURCE_DIR}/../../src")

include(CheckIncludeFile)
include(CheckSymbolExists)

# Real, toolchain-verified feature checks - mirrors the specific subset of
# checks the stock root CMakeLists.txt performs (see MIGRATION.md) that
# are relevant to this batch's actual header chain, run for real against
# devkitARM rather than guessed.
check_include_file("strings.h"   HAVE_STRINGS_H)
check_include_file("stdlib.h"    HAVE_STDLIB_H)
check_include_file("sys/types.h" HAVE_SYS_TYPES_H)
check_symbol_exists(strnlen       "string.h" HAVE_STRNLEN)
check_symbol_exists(clock_gettime "time.h"   HAVE_CLOCK_GETTIME)

# Architecture/design decisions (not platform probes - these are choices
# already made and documented in MIGRATION.md/GLUE_CHECKLIST.md, not
# things a check_* call could answer):
set(C_TARGET_CPU_ARM32  1)
set(C_TARGET_CPU_ARM    0)
set(C_TARGET_CPU_X86    0)
set(C_UNALIGNED_MEMORY  0)
set(C_PER_PAGE_W_OR_X   0)
set(C_DYNAMIC_X86       0)
set(C_DYNREC            1)
set(C_FPU_X86           0)
# Everything below is simply not available/applicable on this platform;
# set OFF rather than probed, since no devkitARM equivalent exists to
# probe for.
set(C_OPENGL            0)
set(C_DEBUGGER          0)
set(C_HEAVY_DEBUGGER    0)
set(C_MT32EMU           0)
set(C_MANYMOUSE         0)
set(SUPPORT_XINPUT2     0)
set(C_ALSA              0)
set(C_ZLIB_NG           0)
set(HAVE_FD_ZERO)
set(HAVE_BUILTIN_AVAILABLE)
set(HAVE_BUILTIN_CLEAR_CACHE)  # deliberately not set even though devkitARM's
                                # GCC supports the builtin - see dyn_cache.h
                                # patch, __3DS__ branch is checked first and
                                # must stay the one actually used
set(HAVE_MPROTECT)             # no real mprotect() on 3DS, see ctr_memory.c
set(HAVE_MMAP)                 # no real mmap() on 3DS, see dyn_cache.h patch
set(HAVE_MAP_JIT)
set(HAVE_PTHREAD_WRITE_PROTECT_NP)
set(HAVE_SYS_ICACHE_INVALIDATE)
set(HAVE_PTHREAD_SETNAME_NP)
set(HAVE_SETPRIORITY)
set(HAVE_STRUCT_DIRENT_D_TYPE)
set(HAVE_LIBGEN_H)
set(HAVE_NETINET_IN_H)
set(HAVE_SYS_SOCKET_H)
set(HAVE_SYS_XATTR_H)

configure_file(
  "${DOSBOX_SRC}/dosbox_config.h.in.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/include/dosbox_config.h"
)

add_library(dosbox3ds_core_partial STATIC
  "${DOSBOX_SRC}/utils/string_utils.cpp"
  "${DOSBOX_SRC}/utils/rgb888.cpp"
  "${DOSBOX_SRC}/utils/unicode_encodings.cpp"
  "${DOSBOX_SRC}/utils/env_utils.cpp"
  "${DOSBOX_SRC}/libs/loguru/loguru.cpp"
  # --- second batch ---
  # misc/messages_adjust.cpp: checked both its own #include list AND
  # private/messages_adjust.h's (just <string>) - genuinely isolated.
  # image_decoder.cpp was considered and EXCLUDED this round: its own
  # #include list looks light, but image_decoder.h itself pulls in
  # hardware/video/vga.h, which pulls config/config.h, config/setup.h,
  # hardware/port.h - a different, not-yet-vetted subsystem. Don't add it
  # later without checking that chain again, and don't assume a file is
  # safe from its .cpp's includes alone - check every header it includes
  # too (this is exactly the lesson from the loguru/logging.h include-path
  # issue a few steps back).
  "${DOSBOX_SRC}/misc/messages_adjust.cpp"
)
target_include_directories(dosbox3ds_core_partial PUBLIC
  "${CMAKE_CURRENT_BINARY_DIR}/include"
  "${DOSBOX_SRC}"
  "${DOSBOX_SRC}/libs"
  # misc/logging.h does `#include "loguru/loguru.hpp"` - it wants the
  # PARENT of loguru/ on the search path, not the loguru/ directory
  # itself. First attempt at this line was `${DOSBOX_SRC}/libs/loguru`,
  # which is wrong for exactly this reason - confirmed by the real build
  # error ("loguru/loguru.hpp: No such file or directory"), not caught by
  # the earlier by-hand include-chain reading, which looked at what
  # loguru.cpp itself includes, not how OTHER files reference it.
)
target_compile_definitions(dosbox3ds_core_partial PRIVATE __3DS__)

add_executable(hello hello/main.c)
target_link_libraries(hello PRIVATE ctru m)

find_program(SMDHTOOL smdhtool PATHS "$ENV{DEVKITPRO}/tools/bin")
find_program(TDSXTOOL 3dsxtool PATHS "$ENV{DEVKITPRO}/tools/bin")
if(NOT SMDHTOOL)
  message(FATAL_ERROR "smdhtool not found - is $DEVKITPRO/tools/bin on PATH?")
endif()
if(NOT TDSXTOOL)
  message(FATAL_ERROR "3dsxtool not found - is $DEVKITPRO/tools/bin on PATH?")
endif()

# libctru ships a generic placeholder icon at this path - using it here
# rather than shipping our own PNG, since the icon's content doesn't
# matter at all for what this smoke test is checking.
set(CTR_DEFAULT_ICON "$ENV{DEVKITPRO}/libctru/default_icon.png")

add_custom_command(TARGET hello POST_BUILD
  COMMAND "${SMDHTOOL}" --create
          "DOSBox-3DS toolchain test"
          "Fase 0 pipeline smoke test, not the emulator"
          "dosbox-3ds migration"
          "${CTR_DEFAULT_ICON}"
          "$<TARGET_FILE_DIR:hello>/hello.smdh"
  COMMAND "${TDSXTOOL}"
          "$<TARGET_FILE:hello>"
          "$<TARGET_FILE_DIR:hello>/hello.3dsx"
          "--smdh=$<TARGET_FILE_DIR:hello>/hello.smdh"
  BYPRODUCTS
    "${CMAKE_CURRENT_BINARY_DIR}/hello.smdh"
    "${CMAKE_CURRENT_BINARY_DIR}/hello.3dsx"
  COMMENT "Packaging hello.3dsx"
)
