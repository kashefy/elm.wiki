# Using CMake

Define ELM_DIR variable that points to the ELM CMake configuration file located in the directory where ELM was built (e.g. -DELM_DIR=~/build/elm/elm-config.cmake).

Add the following lines to the CMakelists.txt of your own new project:

    find_package(ELM REQUIRED PATHS ${ELM_DIR})
    if(ELM_FOUND)
        include_directories(${ELM_INCLUDE_DIRS})
        target_link_libraries(your_project ${ELM_LIBS})        
    else(ELM_FOUND)
        message(SEND_ERROR "Failed to find ELM. Double check that \"ELM_DIR\" to the root build directory of ELM libraries.")
    endif(ELM_FOUND)

Please refer to the elm-config.cmake file for additional info on parameters required and variabled defined.