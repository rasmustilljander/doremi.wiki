* doremi

** A CMakeLists.txt

** B Doremi/Client/CMakeLists.txt

** C Doremi/CMakeLists.txt

** D Doremi/Core/CMakeLists.txt

** E Doremi/Server/CMakeLists.txt

** F DoremiEngine/Audio/CMakeLists.txt

** G DoremiEngine/CMakeLists.txt

** H DoremiEngine/Core/CMakeLists.txt

** I DoremiEngine/Graphic/CMakeLists.txt

** J DoremiEngine/Memory/CMakeLists.txt

** K DoremiEngine/Network/CMakeLists.txt

** L DoremiEngine/Physics/CMakeLists.txt

** M DoremiEngine/Script/CMakeLists.txt

** N Utility/CMakeLists.txt	

** O Utility/DynamicLoader/CMakeLists.txt

* doremi_resource/CMake/

** P Modules/

** Q create_source_group.cmake

** R FindDirectX11.cmake

== A 
The main file of all the cmake files in the project. It sets settings as debug/release and 32/64 bit. It also tells CMake where to look for other CMake files, and it builds meta data regardining external dependencies.

== B 
Main file for Client project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, executable (exe).

== C
File to find other CMake files, could move functionality such as finding external libraries to here.

== D
Main file for Core project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared static library (.lib).

== E
Main file for Server project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, executable (exe).

== F
Main file for the engine module audio project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared dynamic library (.dll).

== G
File to find other CMake files, could move functionality such as finding external libraries to here.

== H
Main file for the engine module core project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared dynamic library (.dll).

== I
Main file for the engine module graphic project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared dynamic library (.dll).

== J
Main file for the engine module memory project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared dynamic library (.dll).

== K
Main file for the engine module network project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared dynamic library (.dll).

== L
Main file for the engine module physics project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared dynamic library (.dll).

== M
Main file for the engine module script project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared dynamic library (.dll).

== N
File to find other CMake files, could move functionality such as finding external libraries to here.

== O
The main file for the DynamicLoader project, the file specifies include directories and names for external dependencies. It also specifies build type, in this case, shared static library (.lib).

== P
The folder which should contain all CMake scripts for finding external dependencies and as well as extra CMake scripts.

== Q
A CMake script for building source groups in visual studio (filters) based on folder structure.

== R
CMake information for finding DirectX11 files.