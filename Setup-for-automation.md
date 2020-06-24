### What is Windbg?
Windbg or Debugging Tools for Windows is a multipurpose debugger for the Microsoft Windows operating system, distributed by Microsoft. Debugging is the process of finding and resolving errors in a system ; in computing it also includes exploring the internal operation of software as a help to development.

### What are the core components of Windbg?
Windbg package contains a lot of functionality but at its core are few DLL's listed below
* dbgeng.dll (core debugger interfaces)
* dbghelp.dll (extended commands)
* symsrv.dll (symbols loading)
* srcsrv.dll (source loading)

### How do the above files get utilized?
When you write an application using dbgeng, by default the above dll's are loaded from Windows system folder. But these files are not updated often and that becomes a challenge if you are planning to write an application dbgeng as debugger engine.

### How to get updated debugger components?
The updated component dll's mentioned above are available through frequently (relatively speaking) updated in Debugging for Windows Tools packages. In order to use the updated components, **copy the above 4 dll's to your local application/executable folder**.

> Keep in mind, debugger components are NOT architecture agnostic. So make sure the files match the process (or system) architecture you are debugging.

### Can I re-distribute these components as part of my application?
Here is the legal [documentation](https://docs.microsoft.com/en-us/legal/windows-sdk/redist) for it