There is an easier way to automate the list of native windbg commands executed using a Command list file.

**Command list file**
> Create a text file in the application local folder > commandlist.txt

_Sample file content below, one command per line_

	.time
	.sympath
	~
	~*kb 100
	.dumpdebug
