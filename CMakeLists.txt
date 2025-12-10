cmake_minimum_required(VERSION 3.16)

project(MesquiteWrap
    VERSION 2.3.0
    LANGUAGES C CXX)

include(ExternalProject)

# 选项：让使用者决定是否要共享库
option(MESQUITE_WRAP_SHARED "Build Mesquite as shared library" OFF)

# Mesquite 源码所在目录
set(MESQUITE_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/mesquite-src)

# Mesquite 在 build 目录里的“伪安装前缀”
set(MESQUITE_PREFIX
    ${CMAKE_CURRENT_BINARY_DIR}/mesquite-prefix
    CACHE PATH "Mesquite staged install prefix")

# 选择构建 static / shared
if(MESQUITE_WRAP_SHARED)
    set(MESQUITE_ENABLE_SHARED  "--enable-shared --disable-static")
else()
    set(MESQUITE_ENABLE_SHARED  "--disable-shared --enable-static")
endif()

# ExternalProject: 调上游的 configure / make / make install
ExternalProject_Add(mesquite_external
    SOURCE_DIR          ${MESQUITE_SRC_DIR}
    BUILD_IN_SOURCE     1        # 在源码目录里直接构建，autotools 最简单的方式
    CONFIGURE_COMMAND   ${CMAKE_COMMAND} -E env
                          CC=${CMAKE_C_COMPILER}
                          CXX=${CMAKE_CXX_COMPILER}
                          CFLAGS=${CMAKE_C_FLAGS}
                          CXXFLAGS=${CMAKE_CXX_FLAGS}
                        ./configure
                          --prefix=${MESQUITE_PREFIX}
                          ${MESQUITE_ENABLE_SHARED}
    BUILD_COMMAND       ${CMAKE_MAKE_PROGRAM} -j
    INSTALL_COMMAND     ${CMAKE_MAKE_PROGRAM} install
)

# 推测安装后的 include / lib 目录
set(MESQUITE_INCLUDE_DIR ${MESQUITE_PREFIX}/include)
set(MESQUITE_LIBRARY_DIR ${MESQUITE_PREFIX}/lib)

# 推测库文件名称（static 优先，兼顾 shared）
if(WIN32)
    # MinGW 通常会生成 libmesquite.a (static) 或 libmesquite.dll.a (import lib)
    if(MESQUITE_WRAP_SHARED)
        set(MESQUITE_LIB_NAME libmesquite.dll.a)
    else()
        set(MESQUITE_LIB_NAME libmesquite.a)
    endif()
else()
    if(MESQUITE_WRAP_SHARED)
        set(MESQUITE_LIB_NAME
            libmesquite${CMAKE_SHARED_LIBRARY_SUFFIX})
    else()
        set(MESQUITE_LIB_NAME libmesquite.a)
    endif()
endif()

# 导入目标：Mesquite::Mesquite
add_library(Mesquite::Mesquite UNKNOWN IMPORTED)

# 确保先构建 ExternalProject
add_dependencies(Mesquite::Mesquite mesquite_external)

set_target_properties(Mesquite::Mesquite PROPERTIES
    IMPORTED_LOCATION             ${MESQUITE_LIBRARY_DIR}/${MESQUITE_LIB_NAME}
    INTERFACE_INCLUDE_DIRECTORIES ${MESQUITE_INCLUDE_DIR}
)

include(CMakePackageConfigHelpers)

set(MESQUITE_INSTALL_CMAKE_DIR
    "${CMAKE_INSTALL_LIBDIR}/cmake/Mesquite"
    CACHE PATH "MesquiteConfig.cmake install dir")

# 导出 IMPORTED 目标
install(EXPORT MesquiteTargets
    NAMESPACE Mesquite::
    FILE MesquiteTargets.cmake
    DESTINATION ${MESQUITE_INSTALL_CMAKE_DIR})

# 配置 MesquiteConfig.cmake.in
configure_package_config_file(
    cmake/MesquiteConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/MesquiteConfig.cmake
    INSTALL_DESTINATION ${MESQUITE_INSTALL_CMAKE_DIR}
)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/MesquiteConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/MesquiteConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/MesquiteConfigVersion.cmake
    DESTINATION ${MESQUITE_INSTALL_CMAKE_DIR})

