=== Include and forward declarations ===
* Includes should always use forward slash, never backwards slash.
* Avoid #include statements in header files, instead use forward declarations and instead include in corresponding.cpp file.
* Include using lesser than or greather brackets instead of ""
 #include <GameEngine/Physics/Include/PhysicsManager.hpp>
http://stackoverflow.com/questions/21593/what-is-the-difference-between-include-filename-and-include-filename

* Include order
** Include other projectspecific includes first
** Then include third party includes
** Include standard libraries last
 // Project specific
 #include <GameEngine/Physics/Include/PhysicsManager.hpp>
 // Third party
 #include <Bullet/SomeManager.hpp>
 // Standard libraries
 #include <string>
 
* Including within a project
** Use relative includes which starts from project root
 #include <Component/SpecificComponent.hpp>

* Including from another project
** Use relative paths which starts from repository root
 #include <Do-Re-Mi-Engine/Core/Include/SharedContext.hpp>

* Including within a project but expose file to other projects, should only be interfaces etc.
** Use relative paths which starts from repository root
 #include <Do-Re-Mi-Engine/Core/Include/SharedContext.hpp>


=== Header guard ===
* Prefer #pragma once
** It is easer to switch if we have the same standard at the beginning.


=== Casts ===
* Avoid C-style casts, instead prefer '''static_cast''' or '''dynamic_cast'''
http://stackoverflow.com/questions/28002/regular-cast-vs-static-cast-vs-dynamic-cast


=== Preprocessing ===
* Avoid macros and custom defines as much as possible, both from our project and external libraries. It adds a complexity which can be really hard to resolve when expanding and/or changing libraries.

* Things such as typedef to increase readability might be OK. This might need some discussing. (NOT SURE ABOUT THIS ONE)

* Avoid SAFE_DELETE macros, if some kind of safe delete is required, use templates.
http://stackoverflow.com/questions/540920/which-version-of-safe-delete-is-better

=== Integer types ===
* Prefer size_t over unsigned int
* Use the following rules when choosing integer
 size_t over unsigned int
 otherwise signed int
* If some special integer type is required, use the ones specified in the following include
 #include <cstdint>
http://www.cplusplus.com/reference/cstdint/


=== Strings ===
* As much as practical, prefer std::string over char*
* Optimizations can be made if string operations is identified as bottlenecks.


=== Lambda expressions ===
* Skip lambda in this project
http://stackoverflow.com/questions/7627098/what-is-a-lambda-expression-in-c11


== Class ==
* Class member variables
 float m_velocityVectorX;

* Use initializer list in constructor for default values.
* Always use virtual destructor
* Always use override keyword when overriding
* Declare order
** Public declaration 
** Protected declaration
** Private declaration
* Simple get/set functions  should be declared and defined in .header file
* Simple get/set functions can be oneliners
* Simple get functions should be declared '''const'''
 class MyClass : public AnotherClass
 { 
    public: 
    MyClass() : value1(0.0f), value2(1.0f) // Default constructor
    {
       // Use initialize list in constructors
       // The definitions of the default constructor should reside within the
       //   .cpp file, however, I could not do that easily here.
    }
    virtual ~MyClass();
 
    void OverrideThisMethod() override;
    virtual void OverrideYetMethodAndLetSubClassOverride() override;
 
    GetValue1() const { return m_value1; }
    SetValue1(const float& p_value) { m_value1 = p_value; }
 
    private:
    float m_value1;
    float m_value2;
 };


== Struct ==
* Avoid pointers in structs
* Skip inititalize, prefer constructor with arguments
* Skip virtual destructor

 struct MyStruct
 {
    MyStruct() // Default constructor if needed
    MyStruct(const bool& p_value1, const float& p_value2 ) : value1(p_value1), value1(p_value2) {}
    ~MyStruct() {} // Non-virtual destructors
    bool value1 = false;
    float value2;
 }

== Enum ==
* Prefer enum class over enum
 enum class Weekday 
 { 
    MONDAY, 
    TUESDAY, 
    WEDNESDAY, 
    ..., 
    SUNDAY 
 };

* When enums is supposed to be use in combination with bitoperation we instead choose plain enums.
** However, when a enum is used, create a namespace with the name and append the enum with "real".
** The name of the file is then the same as the namespace, thus the usage of a regular enum becomes close to a enum class.
 namespace WeekdayEnum
 {
    enum class WeekdayEnumReal
    { 
       MONDAY = 1, 
       TUESDAY = 2, 
       WEDNESDAY = 4, 
       THURSDAY = 8, 
       FRIDAY = 16, 
       SATURDAY = 32, 
       SUNDAY = 64 
    };
 }

== Conditional statements ==
* Always use brackets even though there is only one execution
* Always start curly brackets on the line below a statement
 if(<condition>)
 {
     myFunction();
 }
 else
 {
     myOtherFunction();
 }

* Always have else clause to conditions
** Empty else clauses should contain a comment and can be oneliners.
 if(<condition>)
 {
    // Code
 }
 else{ /* This else should never happend, I have not forgotten it. */ }


== Try / catch ==
* Try/catch methodologies can be overused, however, they are very often underused. Attempt to use try/catch when it fits. Example below (Not the perfect example)
* The second method structure can replace the first one and the code will actually be faster as it does not create any branches within the method. It, however, requires the developer to design it correctly from the beginning by putting "throw" statement inside the method thats being called.

 void <methodName>() 
 {
    MyObject* myObject = FetchMyObjectPointerFromDB();
    if(myObject != nullptr) 
    {
       PerformActionOnMyObject(myObject);
    }
 }

 void <methodName>() 
 {
    try  
    {
       MyObject* myObject = FetchMyObjectPointerFromDB();
       PerformActionOnMyObject(myObject);
    }
    catch(<someException> e)
    {
       // Code here
    }    
 }

== For loop ==
* If possible, specify length of loop before engaging loop.
* Use ++i instead of i++
 void IterateMyVector(const std::vector<float>& myVector) 
 {
    const size_t length = myVector.size();
    for(size_t i = 0; i < length; ++i)
    {
        // Code here
    }
 }