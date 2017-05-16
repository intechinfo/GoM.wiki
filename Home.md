# GoM
GoM is a project developed in C# .NET Standard, made for highlighting changes on packages dependencies in a cluster of repositories like a company space, or a large personal space. It can be used for a watch on the updates of a project dependencies or to qualify impact of a package change. 

## Goal
GoM has been started to offer an open-source solution for a specific need of code management. 

## Initial stats 
The project has been built by 29 students in a week. 

## Technologies involved
* Git connector
* Packages manager explorer
* Save engine
* Content sniffing
* Command line interpretor

## Projects
* **GoM.Core.Abstractions** : Project containing interface used to define muatable and immutable objects
* **GoM.Core.Mutable** : Project containing implemented objects as Mutable
* **GoM.Core.Immutable** : Project containing implemented objects as Immutable 
* **GoM.Core.Persistence** : Project implementing the management of folder .gom, which persists 

### On Build