A **call stack** is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions — what function is currently being run and what functions are called from within that function, etc

START
* When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function.
ADD
* Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
OFF
* When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in the last code listing.
STACK OVERFLOW
* If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.

Stack overflow: A stack overflow is an undesirable condition in which a particular computer program tries to use more memory space than the call stack has available

The call stack is primarily used for function invocation

At the most basic level, a call stack is a data structure that uses the Last In, First Out (LIFO) principle to temporarily store and manage function invocation (call).

**LIFO:** When we say that the call stack, operates by the data structure principle of _Last In, First Out_, it means that the last function that gets pushed into the stack is the first to be pop out, when the function returns.