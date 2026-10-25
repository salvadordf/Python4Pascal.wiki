### The Python objects lifetime
Python keeps track of all the objects used by the code and deletes them periodically with the garbage collector when they are no longer used.

All object types in Python are extensions of an internal Python type called PyObject.

Speaking in Delphi terms, PyObjects are a record which contain a reference count field. The garbage collector will delete a PyObject if the reference count reaches zero.

Using Python objects with the low level API functions can be tricky because you need to know exactly when to increase or decrease the reference count of all objects in order to avoid memory leaks.

Python4Pascal uses the **IPyObject** interface to simplify using the Python objects.

All interfaces are automatically destroyed when they go out of scope and IPyObject will decrease the reference count at that moment.

All the constructor functions return an IPyObject instance and most of the functions use IPyObject parameters. The Python4Pascal functions will increase or decrease the reference count automatically.

There are however some occasions when you need to handle PyObjects directly. For example, in callback methods.

It's recommended to read the Python documentation about [reference counting](https://docs.python.org/3.15/c-api/intro.html#reference-count-details).