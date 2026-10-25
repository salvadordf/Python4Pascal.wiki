### Where are all the low level Python functions?

Python4Pascal has class functions that use all the low level Python function internally.

You can easily find them replacing the underscore with a dot and adding a "T" at the start to the function name. 

For example, the function _PyDict_GetItem_ is used by the _TPyDict.GetItem_ function. All the low level functions that start with "_PyDict__" are used by the _TPyDict_ class.

All Python4Pascal unit names start with "_uP4P._" and the rest of the name is the name of the class without the "T". For example, the TPyDict class is available in the _uP4P.PyDict.pas_ unit.

### How does Python4Pascal handle the Python objects lifecycle?

Python keeps track of all the objects used by the code and deletes them periodically with the garbage collector when they are no longer used.

All object types in Python are extensions of an internal Python type called PyObject.

Speaking in Delphi terms, PyObjects are a record which contain a reference count field. The garbage collector will delete a PyObject if the reference count reaches zero.

Using Python objects with the low level API functions can be tricky because you need to know exactly when to increase or decrease the reference count of all objects in order to avoid memory leaks.

Python4Pascal uses the **IPyObject** interface to simplify using the Python objects.

All interfaces are automatically destroyed when they go out of scope and IPyObject will decrease the reference count at that moment.

All the constructor functions return an IPyObject instance and most of the functions use IPyObject parameters. The Python4Pascal functions will increase or decrease the reference count automatically.

There are however some occasions when you need to handle PyObjects directly. For example, in callback methods.

It's recommended to read the Python documentation about [reference counting](https://docs.python.org/3.15/c-api/intro.html#reference-count-details).