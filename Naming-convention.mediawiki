= Variables =
* Always define variables as const if possible.
* Avoid pointers as much as it is practical.
** When pointers are neccessary, instead try to use '''shared_ptr'''
http://en.cppreference.com/w/cpp/memory/shared_ptr

* Avoid global variables as much as possible.
* Member variable prefix m_
 m_myVariableName
* Parameter variable p_
 p_myVariableName
* Parameter out variable prefix o_
 o_myVariableName
* Global variables prefix g_
 g_myVariableName