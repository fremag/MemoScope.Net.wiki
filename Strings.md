Strings can be use a lot of memory.
They are unmutable so multiple instances of a string values is a waste of memory.

MemoScope can analyze all strings in the dump file.
It will check for duplicated values so you can see if it's worth it to use [String.Intern](https://msdn.microsoft.com/fr-fr/library/system.string.intern(v=vs.110).aspx) method.

[[/img/MemoScope_Strings.gif]]


