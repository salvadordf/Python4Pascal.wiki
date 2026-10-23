### Adding Python4Pascal to the search path in Delphi
If you use Delphi, the first thing you need to do in your application is adding the source directory of Python4Pascal to the search path in the the project properties window.

In recent Delphi versions you have to click on the _Project_ menu option and select _Options_. Then select the _Building->Delphi Compiler_ option in the left panel, select "_All configurations_" in the _Target_ box, add the full path to the Python4Pascal's sources in the "_Search path_" option and then click the _Save_ button.

### Adding the Python4Pascal requirement in Lazarus
In the case of Lazarus, click on the _Project_ menu and select _Project Inspector_. Click on the _Add_ button, select _New requirement_ and select Python4Pascal.

### Loading the Python library
Your application needs to load the Python libraries before running your first Python script.

Python4Pascal uses a global variable called _GlobalP4PEngine_ to load and initialize Python easily. You'll need to add _uP4P.Engine_ to the uses section of your form.

As you can see in the [SimplePythonCodeRunner](https://github.com/salvadordf/Python4Pascal/tree/main/demos/Delphi_VCL/SimplePythonCodeRunner) demo, all you need to do is create GlobalP4PEngine like this:
`GlobalP4PEngine := TP4PEngine.Create;`

If you want to show the output messages from Python then use the _GlobalP4PEngine.OnOutputMessage_ event too. The SimplePythonCodeRunner demo shows the output messages in a TMemo with the TMainForm.GlobalP4PEngine_OnOutputMessage procedure.

After creating the engine you need to load and initialize the Python libraries with these two functions:
* GlobalP4PEngine.Load
* GlobalP4PEngine.Initialize

The SimplePythonCodeRunner demo [calls those functions](https://github.com/salvadordf/Python4Pascal/blob/781b67548d6f3b66ce8491fb704881d43f4933f8/demos/Delphi_VCL/SimplePythonCodeRunner/uMainForm.pas#L103) and shows the result message in the TMemo.

Calling GlobalP4PEngine.Load without parameters means that Python4Pascal will try to load the Python library installed in the operating system.

### Running your first Python script
The easiest way to run your Python scripts is using the _TPyRun.SimpleString_ function.
Add _uP4P.PyRun_ to the uses section of your form before using _TPyRun.SimpleString_. 

See how the [SimplePythonCodeRunner demo](https://github.com/salvadordf/Python4Pascal/blob/781b67548d6f3b66ce8491fb704881d43f4933f8/demos/Delphi_VCL/SimplePythonCodeRunner/uMainForm.pas#L127) calls that function with the contents of a TMemo.

### Destroy the engine
It's also necessary to destroy the engine before closing your application. Use the _DestroyGlobalP4PEngine_ procedure when your [application closes](https://github.com/salvadordf/Python4Pascal/blob/781b67548d6f3b66ce8491fb704881d43f4933f8/demos/Delphi_VCL/SimplePythonCodeRunner/uMainForm.pas#L60).


