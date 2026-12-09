cmake_minimum_required(VERSION 3.23)

# toolchain, triplet and platform flags only when built standalone; as a
# subdirectory the host project owns them
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
    set(_DEARSQL_TOP_LEVEL ON)
else()
    set(_DEARSQL_TOP_LEVEL OFF)
endif()

if(_DEARSQL_TOP_LEVEL)
    if(NOT DEFINED CMAKE_TOOLCHAIN_FILE)
        if(DEFINED ENV{VCPKG_ROOT})
            set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
                CACHE STRING "vcpkg toolchain")
        elseif(EXISTS "$ENV{HOME}/vcpkg/scripts/buildsystems/vcpkg.cmake")
            set(CMAKE_TOOLCHAIN_FILE "$ENV{HOME}/vcpkg/scripts/buildsystems/vcpkg.cmake"
                CACHE STRING "vcpkg toolchain")
        endif()
    endif()

    if(NOT DEFINED VCPKG_TARGET_TRIPLET)
        if(APPLE)
            execute_process(COMMAND uname -m OUTPUT_VARIABLE ARCH OUTPUT_STRIP_TRAILING_WHITESPACE)
            if(ARCH STREQUAL "arm64")
                set(VCPKG_TARGET_TRIPLET "arm64-osx" CACHE STRING "vcpkg triplet" FORCE)
            else()
                set(VCPKG_TARGET_TRIPLET "x64-osx" CACHE STRING "vcpkg triplet" FORCE)
            endif()
        elseif(UNIX)
            execute_process(COMMAND uname -m OUTPUT_VARIABLE ARCH OUTPUT_STRIP_TRAILING_WHITESPACE)
            if(ARCH STREQUAL "x86_64")
                set(VCPKG_TARGET_TRIPLET "x64-linux" CACHE STRING "vcpkg triplet" FORCE)
            else()
                set(VCPKG_TARGET_TRIPLET "arm64-linux" CACHE STRING "vcpkg triplet" FORCE)
            endif()
        elseif(WIN32)
            set(VCPKG_TARGET_TRIPLET "x64-windows-static" CACHE STRING "vcpkg triplet" FORCE)
        endif()
    endif()

    if(APPLE)
        set(CMAKE_OSX_DEPLOYMENT_TARGET "14.0" CACHE STRING "Minimum macOS version" FORCE)
    endif()
endif()

option(DEARSQL_LIB_BUILD_TESTS "Build libdearsql tests" ${_DEARSQL_TOP_LEVEL})

project(libdearsql CXX C)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(_DEARSQL_TOP_LEVEL)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(APPLE)
        add_compile_options(-fexperimental-library)
        add_link_options(-fexperimental-library)
    endif()
    if(WIN32)
        set(CMAKE_MSVC_RUNTIME_LIBRARY
            "MultiThreaded$<$<CONFIG:Debug>:Debug>" CACHE STRING "" FORCE)
    endif()
endif()

# ---------- Find dependencies ----------
# sqlite, openssl, httplib and json are required; every server driver is optional:
# a backend whose client library is missing is left out (DEARSQL_HAS_<X> unset) and
# makeConnection() returns null for it. iOS has none of the vendored ones.
find_package(unofficial-sqlite3 CONFIG REQUIRED)
find_package(OpenSSL REQUIRED)
find_package(httplib CONFIG REQUIRED)
if(NOT TARGET nlohmann_json::nlohmann_json)
    find_package(nlohmann_json CONFIG REQUIRED)
endif()
find_package(PostgreSQL QUIET)
find_package(unofficial-libmariadb CONFIG QUIET)
find_package(hiredis CONFIG QUIET)
find_package(hiredis_ssl CONFIG QUIET)
find_package(mongoc CONFIG QUIET) # mongo-c-driver, pulls in bson
include(cmake/PgQuery.cmake)
find_package(DuckDB CONFIG QUIET)

# oracle ships no instant client for ios or freebsd
if(CMAKE_SYSTEM_NAME STREQUAL "iOS" OR CMAKE_SYSTEM_NAME STREQUAL "FreeBSD")
    set(_DEARSQL_VENDORED_DEFAULT OFF)
else()
    set(_DEARSQL_VENDORED_DEFAULT ON)
endif()
option(DEARSQL_WITH_VENDORED_DRIVERS "Build ODPI-C and the Cassandra driver"
       ${_DEARSQL_VENDORED_DEFAULT})
option(DEARSQL_WITH_FREETDS "Build FreeTDS db-lib for SQL Server (ios too)" ON)

# vendored drivers: freetds_sybdb (or system libsybdb on linux), odpi, cassandra_static
if(DEARSQL_WITH_FREETDS)
    include(cmake/FreeTDS.cmake)
endif()
if(DEARSQL_WITH_VENDORED_DRIVERS)
    include(cmake/OracleOCI.cmake)
    include(cmake/CassandraDriver.cmake)
endif()

# ---------- Library ----------
add_library(libdearsql STATIC
    src/types.cpp
    src/completion.cpp
    src/delete_impact.cpp
    src/explain.cpp
    src/findings.cpp
    src/profile.cpp
    src/schema_diff.cpp
    src/syntax.cpp
    src/database.cpp
    src/connection_info.cpp
    src/sql_builder.cpp
    src/factory.cpp
    src/sqlite_connection.cpp
    # no driver needed: a host can offer the oracle client download on its own
    src/oracle_installer.cpp
)
add_library(dearsql::dearsql ALIAS libdearsql)
# target named libdearsql so a host can keep an executable called dearsql
set_target_properties(libdearsql PROPERTIES OUTPUT_NAME dearsql)
# windows.h min/max macros break std::min/std::max
if(WIN32)
    target_compile_definitions(libdearsql PRIVATE NOMINMAX)
endif()

target_include_directories(libdearsql
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
)
target_compile_features(libdearsql PUBLIC cxx_std_20)

# driver targets are PUBLIC so a host that still talks to the native client
# libraries directly (DearSQL's dump tools) gets headers + link for free
target_link_libraries(libdearsql
    PUBLIC
        unofficial::sqlite3::sqlite3
        OpenSSL::SSL
        OpenSSL::Crypto
    PRIVATE
        httplib::httplib
        nlohmann_json::nlohmann_json
        pg_query
)

# one backend: its source, its driver, and DEARSQL_HAS_<name> for hosts and the factory
function(dearsql_backend name)
    cmake_parse_arguments(B "" "" "SOURCES;LIBS" ${ARGN})
    target_sources(libdearsql PRIVATE ${B_SOURCES})
    target_link_libraries(libdearsql PUBLIC ${B_LIBS})
    target_compile_definitions(libdearsql PUBLIC DEARSQL_HAS_${name})
endfunction()

if(PostgreSQL_FOUND)
    dearsql_backend(POSTGRES SOURCES src/postgres_connection.cpp LIBS PostgreSQL::PostgreSQL)
endif()
if(TARGET unofficial::libmariadb)
    dearsql_backend(MYSQL SOURCES src/mysql_connection.cpp LIBS unofficial::libmariadb)
endif()
if(TARGET hiredis::hiredis)
    dearsql_backend(REDIS SOURCES src/redis_connection.cpp LIBS hiredis::hiredis)
    if(TARGET hiredis::hiredis_ssl)
        target_link_libraries(libdearsql PUBLIC hiredis::hiredis_ssl)
    endif()
endif()
if(mongoc_FOUND)
    dearsql_backend(MONGODB SOURCES src/mongodb_connection.cpp LIBS mongoc::mongoc)
endif()
if(DEARSQL_WITH_FREETDS)
    dearsql_backend(MSSQL SOURCES src/mssql_connection.cpp)
endif()
if(DEARSQL_WITH_VENDORED_DRIVERS)
    dearsql_backend(ORACLE SOURCES src/oracle_connection.cpp LIBS odpi)
    dearsql_backend(CASSANDRA SOURCES src/cassandra_connection.cpp LIBS cassandra_static)
endif()

# excel workbooks: sqlite tables loaded through OpenXLSX (its config does not load its deps)
find_package(miniz CONFIG QUIET)
find_package(pugixml CONFIG QUIET)
if(miniz_FOUND AND pugixml_FOUND)
    if(WIN32)
        find_package(boost_nowide CONFIG QUIET) # openxlsx links Boost::nowide on windows
    endif()
    find_package(OpenXLSX CONFIG QUIET)
endif()
if(OpenXLSX_FOUND)
    target_sources(libdearsql PRIVATE src/xlsx_workbook.cpp)
    target_link_libraries(libdearsql PRIVATE OpenXLSX::OpenXLSX)
    target_compile_definitions(libdearsql PUBLIC DEARSQL_HAS_XLSX)
endif()

if(DuckDB_FOUND)
    target_sources(libdearsql PRIVATE src/duckdb_connection.cpp)
    target_link_libraries(libdearsql PUBLIC $<IF:$<TARGET_EXISTS:duckdb>,duckdb,duckdb_static>)
    target_compile_definitions(libdearsql PUBLIC DEARSQL_HAS_DUCKDB)
endif()

# SYSTEM + AFTER so FreeTDS headers never shadow vcpkg MySQL/OpenSSL ones
if(SYBDB_INCLUDE_DIR)
    target_include_directories(libdearsql SYSTEM AFTER PUBLIC ${SYBDB_INCLUDE_DIR})
endif()
if(SYBDB_LIBRARY)
    target_link_libraries(libdearsql PUBLIC ${SYBDB_LIBRARY} ${SYBDB_DEPS})
endif()

# ---------- Tests ----------
if(DEARSQL_LIB_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()

# ---------- Install ----------
include(GNUInstallDirs)
install(TARGETS libdearsql
    EXPORT dearsqlTargets
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
install(DIRECTORY include/dearsql DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
