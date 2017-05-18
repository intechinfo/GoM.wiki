# Dispatcher

Namespace : **GoM.Core.FSAnalyzer**

Dispatcher is represented by interface `IProjectFolderController`

Implémentation : `ProjectFolderController`

These is only one function : `IReadOnlyCollection<IProject> Analyze(string path)`

**Feature of Analyze** : 

1. Check if folder .git exist
2. Then we `Sniff()` (cf. [Handlers](https://github.com/intechinfo/GoM/wiki/Handlers-and-dispatcher#handlers)) each folder to find the appropriate Handler to dispatch
3. The Handler will `Read()` (cf. [Handlers](https://github.com/intechinfo/GoM/wiki/Handlers-and-dispatcher#handlers))
4. Return an `IReadOnlyCollection<IProject>`

Entry : The `path` of folder to analyze

Return : `IReadOnlyCollection<IProject>`

# Handlers

## List of handlers by languages
* [C#](https://github.com/intechinfo/GoM/wiki/Handler-C%23)
* [JavaScript](https://github.com/intechinfo/GoM/wiki/Handler-JavaScript)
* [Python](https://github.com/intechinfo/GoM/wiki/Handler-Python)
* [PHP](https://github.com/intechinfo/GoM/wiki/Handler-PHP)

