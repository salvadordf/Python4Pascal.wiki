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

### How can I create a Python module?

Python4Pascal includes the _TCustomPyModule_ class in the uP4P.CustomPyModule unit to simplify the creation of custom Python modules.

Recent Python versions have changed the way modules are initialized and for that reason we should include the old way and the new way in our custom modules until the Python project fully deprecates the old way.

The TCustomPyModule.UseLegacyAPI property controls how the module is initialized. 

We'll have to use a custom _TPyModuleDef_ class for the old module initialization, and a custom _TPyModuleSlotManager_ class for the new module initialization.

The [SimplePythonModule](https://github.com/salvadordf/Python4Pascal/tree/main/demos/Delphi_VCL/SimplePythonModule) shows how to use all these classes in a simple module.

SimplePythonModule has a TTestModule class that inherits from TCustomPyModule and it overrides the CreateModuleDef and CreateSlotManager procedures to create a TPyTestModuleDef instance and a TPyTestSlotManager instance. 

TPyTestModuleDef inherits from _TPyModuleDef_ and overrides the AddAllMethods procedure to add our custom module methods.

TPyTestSlotManager inherits from _TPyModuleSlotManager_ and overrides the AddAllMethods procedure to add our custom module methods.

All the AddAllMethods procedures call the AddMethod function to create a custom method with a method name, the docstring, a callback function and the flags that will indicate how the call should be constructed.

The SimplePythonModule demo creates several module methods that use the [METH_VARARGS](https://github.com/salvadordf/Python4Pascal/blob/c38df102906f0efe75d13ee5630ca834d422ac88/source/uP4P.Constants.pas#L1334) flag. That means that the callback expects two PPyObject values. The first one is the _self_ object and the second parameter is called _args_ and it's a tuple object representing all arguments. 

The callbacks can be implemented in any way you want but the demo calls GlobalP4PEngine.SearchModule to search for the module and then calls the module function that corresponds to that callback.

For example, the demo creates a method called _is_even_ with the _mytest_is_even_ callback that will call TTestModule.NumberIsEven.

Notice that the callbacks and the module functions like NumberIsEven have to deal with low level arguments and return values. We can wrap the arguments with TPyObject.Wrap and use TPyTuple.GetItem to get the argument value.

The return value must be a PPyObject and in the case of NumberIsEven we use TPyBool.ReturnTrue or TPyBool.ReturnFalse to return a valid Py_True or Py_False value. It can also use TPyNone.ReturnNone to return a valid Py_None value if the callback received incorrect arguments.

If you use custom modules in the main application thread you can destroy them right before the DestroyGlobalP4PEngine call but if you use custom modules in Delphi/Lazarus threads you'll have to use the TP4PThread.OnFinalizeModules and TP4PThread.OnDestroyModules events to call TCustomHeapType.Finalize and TCustomHeapType.Free respectively. See the [SimplePythonThreadWithModule](https://github.com/salvadordf/Python4Pascal/tree/main/demos/Delphi_VCL/SimplePythonThreadWithModule) demo for all the details.

See the code comments in TCustomPyModule, TPyMethodDef and TPyModuleSlotManager for more details.

### How can I use Python classes from Delphi or Lazarus code?

You can use Python classes with variants and using wrappers.

The [PythonVariants](https://github.com/salvadordf/Python4Pascal/tree/main/demos/Delphi_VCL/PythonVariants) demo shows how easy is to create a Python class instance and use it directly from Delphi. The _TMainForm.Run2BtnClick_ procedure creates an instance of the _MyClass_ class and uses the properties and methods as if MyClass was a normal Delphi class.

If you prefer to have full control of the data type conversions or you prefer to avoid using variants then use custom wrapper as you can see in the [PythonClassWrapper](https://github.com/salvadordf/Python4Pascal/tree/main/demos/Delphi_VCL/PythonClassWrapper) demo.

PythonClassWrapper has a _TMyClass_ class that uses the Python4Pascal functions to wrap the Python class called _MyClass_. All TMyClass function results and arguments use Delphi/Lazarus types.

Some old Delphi versions have known memory leaks while using variants and at the time of this writing Lazarus has issues using custom variants. In those cases it's recomended to use a Python class wrapper.

### How to send information between Python code and Delphi/Lazarus code?

There are several ways to send and receive information from/to Python:
1. The quickest way is just running custom Python code and add your data in the string variable with the Python code. To get the results just use the GlobalP4PEngine.OnOutputMessage event to parse the output messages with the result data.
2. A much better way is to use a custom module, variants or wrapper classes. The functions in that module can be used by the Python code to send data in the function parameters to Delphi/Lazarus. The variants or the wrapper classes can be used by the Delphi/Lazarus code to call Python functions and get the results directly.

### How can I create a Python extension module using Delphi/Lazarus?

It's possible to create an [extension module](https://docs.python.org/3.15/c-api/extension-modules.html#defining-extension-modules) with Python4Pascal in Delphi or Lazarus.

Extension modules are in fact a normal library (dll/so/dylib) that exports a especial function used by Python to initialize a custom module. In Windows the module extensions change the file name extension to "_pyd_" instead of "_dll_".

Recent Python versions have changed the name of the exported function. Older Python versions initialize [extensions](https://docs.python.org/3.14/c-api/extension-modules.html) with _PyInit_extensionname_. Python 3.15 initializes [extensions](https://docs.python.org/3.15/c-api/extension-modules.html) with _PyModExport_extensionname_.

The [SimplePythonExtension](https://github.com/salvadordf/Python4Pascal/tree/main/demos/Delphi_VCL/SimplePythonExtension) demo shows how to create a simple extension module.

Notice that the exported functions create GlobalP4PEngine and then call GlobalP4PEngine.LoadInExtensionModule before creating the module. 

It's also necessary to call _TCustomPyModule.Finalize_ before the _DestroyGlobalP4PEngine_ call. The module must be destroyed after that.

### How can I run Python without installing it in the operating system?

Python4Pascal can also use the embeddable Python package available in [python.org](https://www.python.org/downloads/).

In the case of Windows follow these steps:
1. Download and decompress the embeddable Python package.
2. Open the directory where you decompressed the package and decompress the python*.zip file in a directory called "_Lib_". 
3. Use the full path to the biggest _python*.dll_ file as the parameter in GlobalP4PEngine.Load.

In the case of Android follow these steps:
1. Download and decompress the embeddable Python package.
2. Open the _prefix/lib_ directory and compress all the **contents** of that directory in a file called _python.zip_.
3. python.zip must be deployed to the _"assets\internal\"_ directory.
4. In FMX, the _System.StartUpCopy_ unit will copy python.zip to the documents directory at startup.
5. Decompress the python.zip file in the documents directory at runtime to a "_python_" subdirectory.
6. Concatenate the full paths to _"python/python*.*"_ and _"python/python*.*/site-packages"_ with the default path separator and set the new value to GlobalP4PEngine.ModuleSearchPaths.
7. Use the full path to the _"libpython*.*.so"_ file as the parameter in GlobalP4PEngine.Load.

See the FMX version of the [SimplePythonCodeRun](https://github.com/salvadordf/Python4Pascal/blob/8cf56897a5428bf1c099963449b5392f4f70b333/demos/Delphi_FMX/SimplePythonCodeRun/uMainForm.pas#L72) demo for all the details.

### How can I run Python in Windows 7?

You'll need to use an early Python 3.8 version. Python 3.8.15 is the most recent version shown as working on Windows 7 but you'll have to build it yourself or [download Python 3.8.10](https://www.python.org/downloads/release/python-3810/).