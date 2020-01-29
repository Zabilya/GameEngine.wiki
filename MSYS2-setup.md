## Installing MSYS2 and MinGW64 ##
1. Download and run MSYS2 x86_64 installation (preferably: leave default installation folder) - https://www.msys2.org/
2. Run mingw64.exe in C:\msys64 (MinGW terminal) and execute following commands to update everything and install MinGW64 C/C++ toolchain and build tools:
	2.1. pacman -Syu
	2.2. pacman -Su
	2.3. pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake mingw-w64-x86_64-gdb mingw-w64-x86_64-make

## Installing project dependencies packages with pacman (GLM and STB_IMAGE ARE HEADER ONLY) ##
1. pacman -S mingw-w64-x86_64-glfw
2. pacman -S mingw-w64-x86_64-glew
3. pacman -S mingw-w64-x86_64-glm
4. pacman -S mingw-w64-x86_64-assimp
5. gitclone https://github.com/nothings/stb.git into include directory in your project
	5.1 to include: #define STB_IMAGE_IMPLEMENTATION
			#include <stb/stb_image.h>


## Creating new project and setting up CLion ##
1. Edit toolchain settings - add MinGW and set its folder to C:\MSYS2\mingw64
	1.1. If something isn't set automatically search for it in C:\MSYS2\mingw64\bin
2. Editing CMakeLists.txt in new project. Example:
	cmake_minimum_required(VERSION 3.15)
	project(msys2_test)

	set(CMAKE_CXX_STANDARD 17)
	set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})

	find_package(glm REQUIRED)
	find_library(glfw3 glew32 opengl32 assimp
       	 	NO_DEFAULT_PATH)

	include_directories("include")

	add_executable(msys2_test main.cpp)
	target_link_libraries(msys2_test
        	glfw3 glew32 opengl32 assimp)

====================================
## Test code ##
#include <GL/glew.h>
#include <GLFW/glfw3.h>
#include <iostream>
#include <thread>
#include <chrono>

void lib_test() {
    glm::vec3 cubePosition = glm::vec3( 0.0f,  0.0f,  -2.0f);
    glm::cos(123);
    int a, b, c;
    stbi_load("asd", &a, &b, &c, 0);
    Assimp::Importer importer;
    importer.FreeScene();
}


int main() {
    lib_test();

    if (glfwInit() == 1) {
        printf("Hello, GLFW!\n");
    } else {
        printf("GLFW FAILED TO START :(\n");
        exit(1);
    }

    GLFWwindow* window = glfwCreateWindow(640, 480, "My Title", NULL, NULL);
    if (window != NULL) {
	glfwMakeContextCurrent(window);
        printf("WINDOW OPENED SUCCESSFULLY!\n");
    } else {
        printf("FAILED TO OPEN WINDOW :(");
        exit(1);
    }

    glfwMakeContextCurrent(window);
    if (glewInit() == GLEW_OK) {
        printf("Hello, GLEW!\n");
    } else {
        printf("GLEW FAILED TO START :(\n");
        exit(1);
    }

    std::this_thread::sleep_for(std::chrono::seconds(3));
    printf("EVERYTHING WORKS!\n");
    return 0;
}

===========================================================================================