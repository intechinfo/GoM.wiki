# Dispatcher

Namespace : **GoM.Core.FSAnalyzer**

Dispatcher is represented by interface `IProjectFolderController`

Implementation : `ProjectFolderController`

These is only one function : `IReadOnlyCollection<IProject> Analyze(IFileProvider rootPath)`

**Feature of Analyze** : 

1. Check if folder .git exist
2. Then we `Sniff()` (cf. [Handlers](https://github.com/intechinfo/GoM/wiki/Handlers-and-dispatcher#handlers)) each folder to find the appropriate Handler to dispatch
3. The Handler will `Read()` (cf. [Handlers](https://github.com/intechinfo/GoM/wiki/Handlers-and-dispatcher#handlers))
4. Return an `IReadOnlyCollection<IProject>`

Entry : The `IFileProvider rootPath` to analyze

Return : `IReadOnlyCollection<IProject>`

# Handlers

Namespace : **GoM.Core.FSAnalyzer**

Interface : `IProjectFolderHandler`

Implementation : `ProjectFolderHandler`

## Methods 

**Sniff**: This method analyze the root folder given in the constructor and determine the project's type, the Sniff method can call another Handler to dispatch the work.

**Read**: The Read method parses dependencies of the project and return a new `Project `object containing the discovered dependencies.

## List of handlers by languages
* [C#](https://github.com/intechinfo/GoM/wiki/Handler-C%23)
* [JavaScript](https://github.com/intechinfo/GoM/wiki/Handler-JavaScript)
* [Python](https://github.com/intechinfo/GoM/wiki/Handler-Python)
* [PHP](https://github.com/intechinfo/GoM/wiki/Handler-PHP)

