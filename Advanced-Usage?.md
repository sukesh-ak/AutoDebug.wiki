Let us try some advanced use case scenarios

### Usage
```c#
// Create Debugger instance and call Execute for any Windbg Command
using (DbgEngine dbg = new DbgEngine(DumpFileName))
{
	Console.WriteLine(dbg.Execute(".time"));
	Console.WriteLine(dbg.Execute(".sympath"));
	Console.WriteLine(dbg.Execute(@".extpath+ [c:\path-to-windbg-extensions]"));
	Console.WriteLine(dbg.Execute(".load [extension-name]"));
	Console.WriteLine(dbg.Execute("![extension-command]"));
}
```

> Practical usage of the AutoDebug to make sure output is stored in a file

C:\AutoDebug>**autodebug [memory-dump-file-name] > result.txt**