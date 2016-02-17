
=== File names ===
* File should have same name as the object inside, always starting with uppercase.
** Only one class per file
** Only one struct per file
*** However, logically connected structs may be placed in the same file.
* C++ header files should be appended with '''.hpp'''
* C++ source files hould be appended with '''.cpp'''
* C header files should be appended with '''.h'''
* C header files should be appended with '''.c'''

=== Namespaces ===
* Never specify '''using namespace xxx;''' within a header file.
* Specification for using specific namespaces should be done within each scope (function).
* In extreme cases namespaces can be specified per .cpp file.
* If a file is located within the Engine it should define its code to exist within the following namespace
 namespace <EngineName> 
 {
    // Code here
 }

* Furthermore, if it is a subsystem of the engine it should define its code to exist withing the following namespace.
 namespace <EngineName> 
 {
    namespace <EngineSubsystemName> 
    {
       // Code here
    }
 }

* Lastly, the game should have its own namespace
 namespace <GameName>
 {
    // Code here
 }

=== Resource repository ===
 <repositoryRoot>
    Mesh
       <internalOrder>
    Texture
       <internalOrder>
    Sound
       <internalOrder>
    CMake
       Modules
    External
       Include
       dll
          x86
             debug
             release
          x64
             debug
             release
       lib
          x86
             debug
             release
          x64
             debug
             release