## Predefined variables
CyberCAT sets up some predefined variables that can be used in your script. Note that these are case sensitive:
- lib
	- [HostTypeCollection](https://microsoft.github.io/ClearScript/Reference/html/T_Microsoft_ClearScript_HostTypeCollection.htm) of [CyberCAT.Core](https://github.com/WolvenKit/CyberCAT/tree/main/CyberCAT.Core) assembly
- nodes 
	- The "Nodes" Property consisting of a list of [NodeEntries](https://github.com/WolvenKit/CyberCAT/blob/main/CyberCAT.Core/Classes/NodeEntry.cs) of the currently loaded [SaveFile](https://github.com/WolvenKit/CyberCAT/blob/main/CyberCAT.Core/Classes/SaveFile.cs)
- host
	- an instance of [HostFunctions](https://microsoft.github.io/ClearScript/Reference/html/T_Microsoft_ClearScript_HostFunctions.htm)
## Accessible types
The accessible types of the scripts are limited so that QuickActions have a limited scope of what they can do.
The following types are accesible:
- All types of [CyberCAT.Core](https://github.com/WolvenKit/CyberCAT/tree/main/CyberCAT.Core)
	- Note that some properties need to be cast to their correct type see [casting](https://github.com/WolvenKit/CyberCAT/wiki/Casting-in-QuickActions)
- Enumerable
	- Gives Access to some Enumerable Extensions
	- is limited as only some extensions can be called without error from JS
		- "FirstOrDefault" can be called 
		- "Sum" on the other hand will result in errors  
- EnumerableExtensions
	- Gives access to Enumerable.where to use like in c# linq expressions
	- More extensions could be added on request