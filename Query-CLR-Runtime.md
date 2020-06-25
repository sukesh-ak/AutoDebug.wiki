### Query CLR Runtime using ClrMD API

DbgEngine class exposes a propery called DataTargetInstance which is of type DataTarget from ClrMD v2.  
You can use this property to access ClrMD API hierarchy. 

I have also added few functions which demonstrates how to use ClrMD v2 API.  
Check the source in [ClrDebugger.cs](https://github.com/sukesh-ak/AutoDebug/blob/master/AutoDebug/ClrDebugger.cs) file and have also included the sample output of each function there.

```c#
/// Create Debugger instance and call Execute any Windbg Command
using (DbgEngine dbg = new DbgEngine(DumpFileName))
{
    /// Sample ClrMD v2 snippets to mimic SOS Windbg extension commands
    /// Check the sample code in ClrDebugger.cs file
    dbg.ClrDacInfo();
    dbg.DumpHeap(StatsOnly : false);
    dbg.DumpModules();
}
```

Code for [ClrDacInfo function](https://github.com/sukesh-ak/AutoDebug/blob/a1f6bec1183603bb66a0dae5b70696e20c2df2a9/AutoDebug/ClrDebugger.cs#L12)  
Code for [Dumpheap function](https://github.com/sukesh-ak/AutoDebug/blob/a1f6bec1183603bb66a0dae5b70696e20c2df2a9/AutoDebug/ClrDebugger.cs#L58)  
Code for [DumpModules function](https://github.com/sukesh-ak/AutoDebug/blob/a1f6bec1183603bb66a0dae5b70696e20c2df2a9/AutoDebug/ClrDebugger.cs#L138)