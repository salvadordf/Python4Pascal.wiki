### Where are all the low level Python functions?

Python4Pascal has class functions that use all the low level Python function internally.

You can easily find them replacing the underscore with a dot and adding a "T" at the start to the function name. 

For example, the function [PyDict_GetItem](https://docs.python.org/3/c-api/dict.html#c.PyDict_GetItem) is used by the [TPyDict.GetItem](https://github.com/salvadordf/Python4Pascal/blob/c38df102906f0efe75d13ee5630ca834d422ac88/source/uP4P.PyDict.pas#L59) function. All the low level functions that start with "_PyDict__" are used by the _TPyDict_ class.

All Python4Pascal unit names start with "_uP4P._" and the rest of the name is the name of the class without the "T". For example, the TPyDict class is available in the _uP4P.PyDict.pas_ unit.

If you decide to use low level functions you can find them in the uP4P.LibFunctions unit.

### How does Python4Pascal handle the Python objects lifecycle?

Python keeps track of all the objects used by the code and deletes them periodically with the garbage collector when they are no longer used.

All object types in Python are extensions of an internal Python type called PyObject.

Speaking in Delphi/Lazarus terms, PyObjects are a record which contain a reference count field. The garbage collector will delete a PyObject if the reference count reaches zero.

Using Python objects with the low level API functions can be tricky because you need to know exactly when to increase or decrease the reference count of all objects in order to avoid memory leaks.

Python4Pascal uses the **IPyObject** interface to simplify using the Python objects.

All interfaces are automatically destroyed when they go out of scope and IPyObject will decrease the reference count at that moment.

All the constructor functions return an IPyObject instance and most of the functions use IPyObject parameters. The Python4Pascal functions will increase or decrease the reference count automatically.

There are however some occasions when you need to handle PyObjects directly. For example, in callback methods.

It's recommended to read the Python documentation about [reference counting](https://docs.python.org/3.15/c-api/intro.html#reference-count-details).

### How does Python4Pascal handle the immortal Python objects?

A few Python types are never destroyed and they require some especial handling. Some examples of [immortal objects](https://docs.python.org/3.15/glossary.html#term-immortal) are the [None objects](https://docs.python.org/3.15/c-api/none.html#the-none-object) and the [Boolean objects](https://docs.python.org/3.15/c-api/bool.html#boolean-objects).

Due to internal changes in recent versions of Python it's recommended to use the TPyNone and TPyBool functions to get instances of these objects. 

As you can see, some of the functions in those classes return a IPyObject instance and some return a PPyObject pointer. The functions returning IPyObject instances can be used in Python4Pascal functions. In case of callback methods you may have to use the functions that return a PPyObject pointer as a callback result.

### How are strings handled by Python4Pascal?

Python4Pascal uses the native string type for each IDE and converts the strings to the string format used by the Python API automatically. 

### How can I run Python code in a Delphi/Lazarus thread?

Python4Pascal includes the _TP4PThread_ class in the uP4P.Thread unit to simplify running Python code in a Delphi thread. 

The [SimplePythonThread](https://github.com/salvadordf/Python4Pascal/tree/main/demos/Delphi_VCL/SimplePythonThread) demo shows how to use the TP4PThread class.

Follow these steps:
* Call _GlobalP4PEngine.SaveThreadState_ in the main thread to detach the attached thread state and allow other threads to run Python code.
* Create a TP4PThread instance and use the TP4PThread.OnExecutePython event to execute the Python code. The SimplePythonThread demo do basically the same. It overrides TP4PThread.doOnExecutePython to get the same results.
* Call _GlobalP4PEngine.RestoreThreadState_ when the thread is terminated to set the attached thread state. This allows you to run Python in the main thread again. SimplePythonThread uses the TP4PThread.OnTerminate event to call GlobalP4PEngine.RestoreThreadState.

Notice that it's possible to use different values for the TP4PThread.ThreadInit property in order to change the thread initialization method.  Read this article to know all the low details about [running Python in threads](https://docs.python.org/3/c-api/threads.html).