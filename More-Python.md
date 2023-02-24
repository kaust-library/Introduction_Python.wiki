# The Basics

Here we will cover the basic elements of Python in more details.

## The Search Path

Python search for modules in a list defined in the `sys.path`:

```Python
>>> import sys
>>> sys.path
['', 'C:\\Program Files\\WindowsApps\\PythonSoftwareFoundation.Python.3.10_3.10.2800.0_x64__qbz5n2kfra8p0\\python310.zip', 'C:\\Program Files\\WindowsApps\\PythonSoftwareFoundation.Python.3.10_3.10.2800.0_x64__qbz5n2kfra8p0\\DLLs', 'C:\\Program Files\\WindowsApps\\PythonSoftwareFoundation.Python.3.10_3.10.2800.0_x64__qbz5n2kfra8p0\\lib', 'C:\\Users\\Marcelo Garcia\\AppData\\Local\\Microsoft\\WindowsApps\\PythonSoftwareFoundation.Python.3.10_qbz5n2kfra8p0', 'C:\\Program Files\\WindowsApps\\PythonSoftwareFoundation.Python.3.10_3.10.2800.0_x64__qbz5n2kfra8p0', 'C:\\Program Files\\WindowsApps\\PythonSoftwareFoundation.Python.3.10_3.10.2800.0_x64__qbz5n2kfra8p0\\lib\\site-packages']
>>>
```

You can even modify the list by adding your modules

```Python
>>> sys.path.insert(0, os.path.join(os.path.expanduser('~'), 'Work', 'examples'))
>>> sys.path
['C:\\Users\\Marcelo Garcia\\Work\\examples', '', 
```




