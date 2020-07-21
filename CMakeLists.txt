project(compensator-daemon)

cmake_minimum_required(VERSION 2.8.9)

include(GNUInstallDirs)
include(FindPkgConfig)

if(MACHINE_IS_EXTERNAL_AP)
    add_definitions(-DFEATURE_EXTERNAL_AP)
endif()

include_directories(BEFORE ${CMAKE_CURRENT_SOURCE_DIR})

add_executable(compensator compensator.cpp pid_lock.cpp compensator_main.cpp)

target_compile_options(compensator PRIVATE -std=c++11 -Wall -Werror)
target_link_libraries(compensator telux_cv2x stdc++ pthread)

install(TARGETS compensator
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

install(FILES compensator.conf
        DESTINATION ${CMAKE_INSTALL_PREFIX}/../etc)
if(WITH_SYSTEMD)
    install(FILES compensator.service
                  DESTINATION ${CMAKE_INSTALL_PREFIX}/../lib/systemd/system)
    install(FILES compensator-clm.service
                  DESTINATION ${CMAKE_INSTALL_PREFIX}/../lib/systemd/system)
else()
    install(FILES start_compensator_le
            DESTINATION ${CMAKE_INSTALL_PREFIX}/../etc/init.d
            PERMISSIONS ${EXEC_PERM})
endif()

