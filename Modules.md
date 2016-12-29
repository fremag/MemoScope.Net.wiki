MemoScope can display modules loaded by the dumped process.
These modules use some unmanaged memory but not on the heap so you can't see it in the main view.

[[/img/MemoScope_Modules.gif]]

Don't forget that some modules can be generated dynamically at runtime and are not present on the disk or in the path of your executable's process.

For instance, there is a bug in XmlSerializer explained in its [MSDN](https://msdn.microsoft.com/fr-fr/library/system.xml.serialization.xmlserializer(v=vs.110).aspx) pages (see "Dynamically Generated Assemblies" paragraph).

Another [article](https://blogs.msdn.microsoft.com/tess/2006/02/15/net-memory-leak-xmlserializing-your-way-to-a-memory-leak/) gives more details about this memory leak.

[[MemoDummy]] has a script ([XmlModuleGenerator](https://github.com/fremag/MemoScope.Net/blob/master/MemoDummy/XmlModuleGenerator.cs#L29L38)) to create dozens of dynamically generated modules.