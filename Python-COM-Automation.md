# Component Object Model
The [Component Object Model (COM)](https://msdn.microsoft.com/en-us/library/windows/desktop/ms694363(v=vs.85).aspx) provides a language neutral API to interact with software installed on the computer. The Python win32com library can be used to access COM functionality. COM functionality for many programs such as Microsoft Excel or Word is installed by default. An example of this is found on the [Quick Start to Client Side COM and Python](http://docs.activestate.com/activepython/3.3/pywin32/html/com/win32com/HTML/QuickStartClientCom.html) guide. <br>
```python
import win32com.client
w=win32com.client.Dispatch("Word.Application")
w.Visible=1
print(w)
```

This example uses creates a win32com client object using the `Dispatch()` function, and sets the *Visible* property to *1*, launching Word. For programs like Word and Excel, there is a large amount of documentation available on how to access COM objects, as well as what functions are available. Many programs aren't as well documented, and in these cases it is often useful to generate Static Dispatch objects. 

## Static Dispatch (or Type Safe) objects
[Static Dispatch objects](http://docs.activestate.com/activepython/3.3/pywin32/html/com/win32com/HTML/QuickStartClientCom.html) involve generating a .py file that contains support for a specific object. With python, this is done by running win32com's *makepy.py* file. In a default Anaconda installation, *makepy.py* is located in 
```
C:\ProgramData\Anaconda3\Lib\site-packages\win32com\client
```
## Using *makepy* to Automate With Python
Using a terminal, *makepy.py* can be run with the following command: 

```bash
python makepy.py -i
```
This command brings up a list of every installed program which has a COM server. Select the one you want and hit OK to generate the python Class for that application's COM object. : <br>
![makepy.py window](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/makepy.PNG)<br>
The *-i* flag tells the script to output all the information necessary to access the generated file. Among this information should be the file path to the genfile, as well as the commands necessary to include this support in your Python code. Navigating to this genfile, you'll find comments in the code which read something like
```python
# This CoClass is known by the name 'Outlook.Application.14'
class Application(CoClassBaseClass): # A CoClass
	CLSID = IID('{0006F03A-0000-0000-C000-000000000046}')
```
The CoClass name 'Outlook.Application.14' is the string you'll pass to `Dispatch()` to create your COM object, and is mapped to the hex CLSID string in the registry. Some applications will require an `init()` function to actually launch the application following COM object creation. An example of this is shown using Agilent's dielectric measurement software: 
```python
import win32com.client
win32com.client.gencache.EnsureModule('{A7E69DDA-25C0-4373-ADD4-9400E56ECB3A}', 0, 1, 0)
probe_COM = win32com.client.Dispatch('AUTOMATION8507X.Automation85070')
probe_COM.Init()
```
The syntax for the EnsureModule command is taken from the output of `makepy.py -i`. The string parameter is once again one of the Coclasses from the Genfile, and `Init()` launches the actual application. Genfiles often contain more than one CoClass, but one of them should work to launch the application as well as to give you access to all the API functions for automating that application. If none of the CoClass CLSID's work, check to make sure that the type of python install you are running (32-bit/64-bit) matches the type of application you are running. If not, changing to the matching Python installation should allow you to launch the application via a COM object. 