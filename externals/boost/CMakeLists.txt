if (BUILD_BOOST)
    # Boost.Build (b2) passes cflags to both C and C++ compilers.
    # Remove the C standard flag (-std=...) to avoid a cc1plus error when compiling C++ files with -Werror.
    SanitizeExternalFlags(_boost_c_flags _boost_cxx_flags)

    # Map CMake compiler ID ('GNU' / 'Clang') to Boost.Build toolset ('gcc' / 'clang')
    string(TOLOWER "${CMAKE_CXX_COMPILER_ID}" _boost_toolset)
    string(REPLACE "gnu" "gcc" _boost_toolset "${_boost_toolset}")

    ExternalTarget(boost
        URL     https://github.com/boostorg/boost/releases/download/boost-1.88.0/boost-1.88.0-cmake.tar.gz
        URL_MD5 "fe33be48eeb6de4dc2fefe60a3834c1f"
        CONFIGURE_COMMAND
            ./bootstrap.sh --prefix=${EXTERNALS_PREFIX}/boost/install
                           --with-toolset=${_boost_toolset}
                           --with-libraries=date_time,filesystem,log,program_options,system,thread
        INSTALL_COMMAND
            #./b2 linkflags=\"${CMAKE_EXE_LINKER_FLAGS}\" cflags=\"${_boost_c_flags}\" cxxflags=\"${_boost_cxx_flags}\"
            ./b2 cflags=\"${_boost_c_flags}\" cxxflags=\"${_boost_cxx_flags}\"
                 architecture=x86
                 address-model=64
                 link=static
                 --debug-configuration -q
                 --prefix=${EXTERNALS_PREFIX}/boost/install
                 --layout=tagged -j8 threading=multi
                 runtime-link=static
                 define=BOOST_LOG_USE_NATIVE_SYSLOG
                 variant=release install
        INCLUDE_DIR
            ${EXTERNALS_PREFIX}/boost/install/include
        INSTALL_DIR
            ${EXTERNALS_PREFIX}/boost/install
        LIBRARIES
            libboost_atomic-mt-s-x64.a
            libboost_date_time-mt-s-x64.a
            libboost_filesystem-mt-s-x64.a
            libboost_log-mt-s-x64.a
            libboost_log_setup-mt-s-x64.a
            libboost_program_options-mt-s-x64.a
            libboost_system-mt-s-x64.a
            libboost_thread-mt-s-x64.a
    )
endif()
