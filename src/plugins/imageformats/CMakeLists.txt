# Copyright (C) 2022 The Qt Company Ltd.
# SPDX-License-Identifier: BSD-3-Clause

qt_feature_module_begin(
    NO_MODULE
    PUBLIC_FILE "qtimageformats-config.h"
    PRIVATE_FILE "qtimageformats-config_p.h"
)
include(../../imageformats/configure.cmake)
qt_feature_module_end(NO_MODULE)

if(QT_FEATURE_imageformat_tga)
    add_subdirectory(tga)
endif()
if(QT_FEATURE_imageformat_wbmp)
    add_subdirectory(wbmp)
endif()
if(QT_FEATURE_tiff)
    add_subdirectory(tiff)
endif()
if(QT_FEATURE_webp)
    add_subdirectory(webp)
endif()
if(QT_FEATURE_imageformat_macheif)
    add_subdirectory(macheif)
endif()
if(QT_FEATURE_imageformat_icns)
    add_subdirectory(icns)
endif()
if(QT_FEATURE_mng)
    add_subdirectory(mng)
endif()
if(QT_FEATURE_jasper)
    add_subdirectory(jp2)
endif()
if(QT_FEATURE_imageformat_macjp2)
    add_subdirectory(macjp2)
endif()
